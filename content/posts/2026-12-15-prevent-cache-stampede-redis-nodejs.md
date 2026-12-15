---
title: "How to Prevent a Cache Stampede with Redis in Node.js"
subtitle: "Why one expired key can melt your database, and three small fixes: single-flight, TTL jitter and a Redis lock."
tags: [redis, nodejs, caching, backend, distributed-systems]
---

Picture a cache key that thousands of requests read every second. It expires at 12:00:00. At 12:00:01, every one of those requests misses, every one of them goes to the database, and every one of them runs the same expensive query. The database, which was having a lovely quiet day, now has opinions. That's a cache stampede (some people say "thundering herd" or "dogpile", same thing).

I've seen a milder version of this in billing systems: a summary endpoint that backs a dashboard, cached for five minutes, queried by every open browser tab. Nothing breaks until the cache expires at the wrong moment and the query takes two seconds instead of two milliseconds. Then the next two seconds of traffic all pile in behind it. Skill issue? Sort of. But it's a skill issue baked into the most common caching pattern there is, so let's fix it properly.

## The naive version that causes it

This is the cache-aside code most of us write the first time:

```typescript
import Redis from "ioredis";

const redis = new Redis();

async function getSummary(accountId: string): Promise<Summary> {
  const key = `summary:${accountId}`;
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);

  const fresh = await loadSummaryFromDb(accountId); // slow, expensive
  await redis.set(key, JSON.stringify(fresh), "EX", 300);
  return fresh;
}
```

Nothing wrong with it at low traffic. The problem is the gap between "cache miss" and "cache filled". If the query takes 2 seconds and you get 500 requests a second for that key, you just ran roughly a thousand copies of the same query. And the slower the database gets under that load, the longer the gap, the more copies you run. It feeds itself. Lowkey one of the nastier feedback loops in backend work.

## Fix 1: single-flight inside the process

The cheapest fix: if a load for this key is already running in this Node.js process, don't start another one. Share the promise.

```typescript
const inflight = new Map<string, Promise<unknown>>();

function singleFlight<T>(key: string, load: () => Promise<T>): Promise<T> {
  const existing = inflight.get(key);
  if (existing) return existing as Promise<T>;

  const p = load().finally(() => inflight.delete(key));
  inflight.set(key, p);
  return p;
}

async function getSummary(accountId: string): Promise<Summary> {
  const key = `summary:${accountId}`;
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);

  return singleFlight(key, async () => {
    const fresh = await loadSummaryFromDb(accountId);
    await redis.set(key, JSON.stringify(fresh), "EX", 300);
    return fresh;
  });
}
```

Now 500 concurrent requests in one process become one query. That alone is a huge win and it's about ten lines. Go people will recognize this as `singleflight`, and yes, it's the same idea.

The catch: it's per process. Run 20 pods and you get 20 queries instead of 1000. Honestly, for many systems that's already fine. 20 identical queries won't hurt anyone. If it does hurt, keep reading.

## Fix 2: don't let everything expire at the same time

This one is embarrassingly simple and people forget it. If you warm a thousand keys at deploy time with a 300 second TTL, they all die together at the 300 second mark. You've built a stampede with a timer on it.

Add jitter:

```typescript
function ttlWithJitter(baseSeconds: number, spread = 0.1): number {
  const delta = baseSeconds * spread;
  return Math.round(baseSeconds + (Math.random() * 2 - 1) * delta);
}

await redis.set(key, JSON.stringify(fresh), "EX", ttlWithJitter(300));
```

A 10 percent spread turns one big cliff into a gentle slope. It does nothing for a single hot key, but it saves you from the "everything expires at once" case, which is the one that pages you at 3am.

## Fix 3: a distributed lock so only one pod rebuilds

When you really do need exactly one rebuild across the whole fleet, use a short lock in Redis. `SET key value NX PX ttl` is atomic, so only one caller wins.

```typescript
import { randomUUID } from "node:crypto";

const RELEASE = `
if redis.call("get", KEYS[1]) == ARGV[1] then
  return redis.call("del", KEYS[1])
end
return 0`;

async function getSummary(accountId: string): Promise<Summary> {
  const key = `summary:${accountId}`;
  const lockKey = `lock:${key}`;

  for (let attempt = 0; attempt < 20; attempt++) {
    const cached = await redis.get(key);
    if (cached) return JSON.parse(cached);

    const token = randomUUID();
    const won = await redis.set(lockKey, token, "PX", 10_000, "NX");

    if (won) {
      try {
        const fresh = await loadSummaryFromDb(accountId);
        await redis.set(key, JSON.stringify(fresh), "EX", ttlWithJitter(300));
        return fresh;
      } finally {
        await redis.eval(RELEASE, 1, lockKey, token);
      }
    }

    // someone else is rebuilding: wait a bit, then check the cache again
    await new Promise((r) => setTimeout(r, 50 + Math.random() * 50));
  }

  // gave up waiting; fall back to hitting the database directly
  return loadSummaryFromDb(accountId);
}
```

A few details that matter more than they look:

The lock has its own TTL (10 seconds here). If the pod holding it gets killed mid-query, the lock expires on its own instead of blocking that key forever. A lock without an expiry is a bug waiting for a bad day.

The release uses a Lua script that checks the token first. Otherwise a slow rebuild that outlives its lock could delete the lock a different pod now holds. That's the classic way to make a lock quietly not work.

And the losers poll the cache with a bit of random sleep. They don't all retry in the same millisecond, because that would just be a smaller stampede at the lock.

I'd note that this is not Redlock and I'm not claiming it's safe for correctness-critical locking. It's an optimization lock. If two pods occasionally both rebuild, you lose a little efficiency and nothing else, because the work is idempotent and the result is the same. That's the right bar here.

## The better trick: serve stale, refresh in the background

Fix 3 still makes some requests wait for the rebuild. If slightly old data is acceptable (and for dashboards it usually is), you can avoid waiting at all. Store the value with a soft expiry inside the payload, and keep the Redis TTL much longer:

```typescript
type Entry<T> = { value: T; softExpiresAt: number };
```

On read, if `Date.now()` is past `softExpiresAt`, return the stale value immediately and kick off a refresh in the background (guarded by the same lock so only one pod does it). Users never see the slow query. It's called stale-while-revalidate, and it's what your CDN has been doing for years.

The trade-off is real: someone will see data that's a few minutes old, and you need to decide whether that's okay for this specific endpoint. For an account balance, probably not. For a "top products this week" tile, absolutely.

## What I'd actually do

Start with single-flight plus TTL jitter. Together they're about twenty lines, need no new infrastructure, and cover most real stampedes. Add the Redis lock only when you can point at a load graph showing many pods rebuilding the same hot key. And reach for stale-while-revalidate when the rebuild is slow enough that even one waiting request is too many.

One thing I still don't have a clean answer for: cold start after a full Redis flush. Everything is a miss at once, jitter can't help, and you're relying on the database surviving the first minute. Pre-warming the hottest keys before shifting traffic is the best I've found, but it's more art than science.
