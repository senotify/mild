---
title: "How to Build a Token Bucket Rate Limiter in Node.js with Redis"
subtitle: "Why fixed-window counters let bursts through, and a small atomic Lua script that fixes it for an Express API."
tags: [backend, nodejs, redis, system-design, apis]
---

Every API eventually gets a client that discovers `while (true)`. Sometimes it's a partner integration with a retry bug, sometimes it's your own frontend with a `useEffect` that forgot its dependency array. Either way, you need a rate limiter, and you need it before the 3am page, not after.

This post is about building a token bucket rate limiter in Node.js with Redis. I'll show the naive version first, because it's what most of us write on the first try, and then the version I'd actually ship.

## The fixed window counter (a.k.a. the first draft)

The classic starter: key per client per minute, `INCR`, set an expiry, reject if the count is over the limit.

```ts
async function allow(redis: Redis, clientId: string, limit = 100): Promise<boolean> {
  const window = Math.floor(Date.now() / 60_000);
  const key = `rl:${clientId}:${window}`;
  const count = await redis.incr(key);
  if (count === 1) await redis.expire(key, 60);
  return count <= limit;
}
```

It's simple and it works. It also has two problems that I think are worth knowing about before you copy it.

First, the boundary burst. A client can send 100 requests at 12:00:59 and another 100 at 12:01:00. Your limit says 100 per minute, but your backend just ate 200 in two seconds. For a billing integration that fans out into downstream calls, that's the difference between "fine" and "why is the database sweating".

Second, there's a subtle race between `INCR` and `EXPIRE`. If the process dies after the increment but before the expire, you've got a key that never expires, and a client who's banned forever. Rare, yes. But rare things happen at scale, and then they happen on a Friday.

## What a token bucket actually does

Picture a bucket that holds up to N tokens. Every request takes one token. Tokens drip back in at a steady rate. If the bucket is empty, you wait.

That gives you two knobs that mean different things. Capacity is how big a burst you tolerate. Refill rate is the sustained throughput. A bucket with capacity 20 and a refill of 5 tokens per second lets a client burst 20 requests instantly, then settles at 5 per second. That matches how real clients behave: a page load fires a handful of calls at once, then goes quiet.

You also don't need a background job to refill anything. You store two numbers, the token count and the last update time, and compute the refill lazily on each request: `tokens = min(capacity, tokens + elapsed * rate)`.

## Why it has to be atomic

The obvious implementation is read the state, compute in Node, write it back. Don't. Two requests arriving together both read "1 token left", both decide they're allowed, both write back. Congrats, you've built a rate limiter with a race condition, which is a bit like a lock that's sometimes open.

Redis runs a Lua script as a single atomic unit, so no other command can sneak in between the read and the write. That's the whole trick.

```lua
-- KEYS[1] = bucket key
-- ARGV[1] = capacity, ARGV[2] = refill tokens per second, ARGV[3] = cost
local capacity = tonumber(ARGV[1])
local rate = tonumber(ARGV[2])
local cost = tonumber(ARGV[3])

local t = redis.call('TIME')
local now = tonumber(t[1]) * 1000 + math.floor(tonumber(t[2]) / 1000)

local data = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(data[1])
local ts = tonumber(data[2])

if tokens == nil then
  tokens = capacity
  ts = now
end

local elapsed = math.max(0, now - ts)
tokens = math.min(capacity, tokens + (elapsed / 1000) * rate)

local allowed = 0
local retry_ms = 0
if tokens >= cost then
  tokens = tokens - cost
  allowed = 1
else
  retry_ms = math.ceil(((cost - tokens) / rate) * 1000)
end

redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', now)
redis.call('PEXPIRE', KEYS[1], math.ceil((capacity / rate) * 1000) * 2)

return { allowed, tostring(tokens), retry_ms }
```

A few details I want to point out. The time comes from Redis itself (`TIME`), not from your app servers. If you run five Node instances, their clocks will disagree by a few milliseconds at best, and a limiter that trusts the caller's clock is a limiter that can be argued with. (Scripts that call `TIME` and then write are fine on modern Redis. On very old versions you'd have to pass the timestamp in. I'd just upgrade.)

The tokens go back as a string on purpose. Redis converts Lua numbers to integers when replying, so a float like `4.7` would silently become `4`.

And the `PEXPIRE` is there so idle clients don't leave keys behind forever. Once a bucket would have fully refilled anyway, the key is just wasted memory, so twice the refill time is a safe TTL.

## Wiring it into Express with ioredis

ioredis has `defineCommand`, which loads the script once and then calls it with `EVALSHA` after that.

```ts
import Redis from "ioredis";
import { readFileSync } from "node:fs";
import type { Request, Response, NextFunction } from "express";

const redis = new Redis(process.env.REDIS_URL!);

redis.defineCommand("takeToken", {
  numberOfKeys: 1,
  lua: readFileSync("./token-bucket.lua", "utf8"),
});

type Limiter = Redis & {
  takeToken(key: string, capacity: number, rate: number, cost: number): Promise<[number, string, number]>;
};

export function rateLimit(opts: { capacity: number; ratePerSec: number }) {
  return async (req: Request, res: Response, next: NextFunction) => {
    const clientId = req.header("x-api-key") ?? req.ip;
    const [allowed, remaining, retryMs] = await (redis as Limiter).takeToken(
      `rl:${clientId}`,
      opts.capacity,
      opts.ratePerSec,
      1,
    );

    res.setHeader("X-RateLimit-Limit", opts.capacity);
    res.setHeader("X-RateLimit-Remaining", Math.floor(Number(remaining)));

    if (allowed === 1) return next();

    res.setHeader("Retry-After", Math.ceil(retryMs / 1000));
    res.status(429).json({ error: "rate_limited", retryAfterMs: retryMs });
  };
}
```

Use it per route: `app.post("/invoices", rateLimit({ capacity: 20, ratePerSec: 5 }), handler)`. Expensive endpoints get a smaller bucket or a higher `cost`. I like having `cost` as an argument because "export all invoices" probably shouldn't count the same as "get one invoice".

Send `Retry-After`. Well-behaved clients will honor it, and it saves you from the retry storm where everybody hammers the API again at exactly the same second. (If you're the client side of this, I wrote about backing off on 429s separately.)

## Decisions you still have to make

What happens when Redis is down? This one is genuinely a judgment call. Fail open (let traffic through) and your limiter is gone exactly when things are already bad. Fail closed and a Redis blip takes your whole API down. For most of what I've worked on, I'd lean towards failing open with a loud alert, plus a coarse in-process limit as a backstop. Your mileage may vary, especially for anything that costs real money per call.

What do you key on? IP is lousy behind corporate NAT, where a thousand people look like one very enthusiastic user. API key or account ID is better once someone's authenticated. For unauthenticated routes you're stuck with IP, and I don't have a perfect answer for that.

And Redis Cluster: all the keys a script touches must live in the same slot. One key per bucket is fine here, but keep it in mind if you extend the script to check a per-user and a global bucket at once.

## The short version

Fixed windows are fine for a weekend project, but they let double the limit through at the boundary. A token bucket gives you burst and sustained rate as separate knobs, costs two fields per client in Redis, and the Lua script keeps it atomic. Start there, add `Retry-After`, and decide your Redis-down behavior on purpose instead of finding out during an incident.
