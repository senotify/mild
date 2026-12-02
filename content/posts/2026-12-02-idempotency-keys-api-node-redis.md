---
title: "How to Implement Idempotency Keys in a Node.js API with Redis"
subtitle: "Make POST requests safe to retry so a flaky network doesn't charge your customer twice, with a working Redis pattern and the edge cases that bite."
tags: [backend, nodejs, redis, apis, distributed-systems]
---

Networks drop packets, clients time out, and mobile apps retry on their own whenever they feel like it. If your `POST /invoices` endpoint creates a new invoice every time it's called, congratulations: you've built a duplicate machine. Idempotency keys are the boring, well-known fix, and I still see them skipped constantly.

This post walks through implementing idempotency keys in a Node.js API with Redis. Not the theory (you've read the Stripe docs), but the parts that actually go wrong.

## The problem in one scenario

A client sends `POST /payments`. Your server processes it, writes to the database, and then the response gets lost on the way back. The client sees a timeout. A well-behaved client retries. Your server, having no memory of the first attempt, does it all again.

In billing systems I've worked around, this is the classic "why did the customer get two charges" ticket. And the answer is never "the client is dumb." The client did the only sensible thing available to it.

The fix is a contract: the client generates a unique key per logical operation and sends it in a header (`Idempotency-Key` is the common name). If the server sees the same key again, it returns the original result instead of doing the work twice.

## What the server has to remember

Naively you'd store "I've seen this key." That's not enough. Think about what the retry might look like:

1. The first request finished. Return the saved response.
2. The first request is still running. The retry arrived while it's mid-flight. Don't run it twice, and don't pretend it finished.
3. The key was reused with a different body. That's a client bug, and you should say so loudly.

So each key needs a state (in progress or done), a fingerprint of the request, and the stored response. Redis is a decent home for this because of `SET NX` and TTLs. (A Postgres table with a unique constraint also works well, and honestly if your data is already in Postgres I'd lean that way so the key insert can share a transaction with the real write. More on that at the end.)

## The middleware

Here's a version using `ioredis` and Express. It's trimmed, but it runs.

```typescript
import { createHash } from "node:crypto";
import type { Request, Response, NextFunction } from "express";
import Redis from "ioredis";

const redis = new Redis();
const LOCK_TTL_SECONDS = 60;
const RESULT_TTL_SECONDS = 24 * 60 * 60;

function fingerprint(req: Request): string {
  return createHash("sha256")
    .update(req.method)
    .update(req.path)
    .update(JSON.stringify(req.body ?? {}))
    .digest("hex");
}

export async function idempotency(
  req: Request,
  res: Response,
  next: NextFunction,
) {
  const key = req.header("Idempotency-Key");
  if (!key) {
    return res.status(400).json({ error: "Idempotency-Key header required" });
  }

  const redisKey = `idem:${req.user.id}:${key}`;
  const fp = fingerprint(req);

  const claimed = await redis.set(
    redisKey,
    JSON.stringify({ state: "in_progress", fp }),
    "EX",
    LOCK_TTL_SECONDS,
    "NX",
  );

  if (!claimed) {
    const raw = await redis.get(redisKey);
    if (!raw) {
      return res.status(409).json({ error: "Retry the request" });
    }
    const entry = JSON.parse(raw);

    if (entry.fp !== fp) {
      return res
        .status(422)
        .json({ error: "Idempotency-Key reused with a different request" });
    }
    if (entry.state === "in_progress") {
      return res.status(409).json({ error: "Request still in progress" });
    }
    return res.status(entry.status).json(entry.body);
  }

  const originalJson = res.json.bind(res);
  res.json = (body: unknown) => {
    const entry = { state: "done", fp, status: res.statusCode, body };
    redis
      .set(redisKey, JSON.stringify(entry), "EX", RESULT_TTL_SECONDS)
      .catch((err) => console.error("failed to store idempotent result", err));
    return originalJson(body);
  };

  next();
}
```

A few choices in there are deliberate.

The key is scoped by user id. If you use the raw key globally, one tenant can collide with another, or worse, read someone else's cached response. Always namespace.

The fingerprint covers method, path and body. Same key with a different payload returns 422, because silently returning the old response for a different request is how you get very confusing bugs.

The `SET ... NX` is the whole trick. It's atomic, so two concurrent retries can't both claim the key. Whoever loses the race gets a 409.

## The in-progress state is where it gets ugly

Say the first request crashes halfway. The process dies, the lock sits there for 60 seconds, and then expires. The retry after that runs the operation from scratch. Is that safe?

Only if the operation itself is safe to re-run from scratch, and that depends on where it died. If it charged the card and then crashed before saving the result, you've now lost the only record that it happened. Redis can't save you here, which is the uncomfortable truth about this pattern: the idempotency record and the business write live in different systems, so they can disagree.

I've seen people pick the lock TTL by vibes (60 seconds felt right, lowkey). Pick it based on your actual p99 latency for the endpoint, plus margin. Too short and a slow-but-alive request gets run twice. Too long and a crashed one blocks retries for ages.

## Don't cache every response

Should a 500 be stored as the final answer? Probably not. If your handler blew up from a transient error, the client's retry should get a real second attempt. In the middleware above, I'd tweak the `res.json` wrapper so that status codes of 500 and above delete the key instead of saving it:

```typescript
if (res.statusCode >= 500) {
  redis.del(redisKey).catch(() => {});
} else {
  // store the result as before
}
```

Client errors like 400 and 422 are fine to cache, since the same request will fail the same way. Though some teams prefer not caching those either so a fixed request with the same key can go through. Your mileage may vary. Stripe's behavior here, if I remember right, is to replay even errors, but I'd check their current docs before copying it.

## Passing the key downstream

If your endpoint calls a third-party API (a payment gateway, a telco provider), pass an idempotency key along to them too, derived from yours. Otherwise your retry-safe endpoint turns around and double-charges through the partner. Integration work taught me that one the slow way: every hop in the chain needs its own protection, or the whole thing is only as safe as the weakest link.

A simple approach is to hash your key with a stable suffix per outbound call, so the same inbound retry always produces the same outbound key.

## When Redis is the wrong place

Redis keys can vanish: eviction, failover with a lagging replica, someone running `FLUSHALL` on the wrong terminal (we all know someone). If your idempotency guarantee has to be airtight, like money movement, store keys in the same database as the business data and insert the key inside the same transaction:

```sql
CREATE TABLE idempotency_keys (
  user_id     bigint NOT NULL,
  key         text   NOT NULL,
  fingerprint text   NOT NULL,
  status      int,
  body        jsonb,
  created_at  timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (user_id, key)
);
```

Then the key and the invoice either both exist or neither does. That closes the crash window I complained about earlier. Redis is fine for "nice to have" dedupe, like not sending two welcome emails. For the invoice, I'd use the table.

## Practical takeaways

Require the header on every non-idempotent endpoint, scope keys per user, fingerprint the request, and treat "in progress" as its own state. Decide your TTLs from real numbers. And if duplicates would cost real money, put the key in the same transaction as the write.

I still haven't found a tidy answer for long-running operations that outlive any sensible lock TTL. Right now I'd just return 202 with a job id and make the job itself idempotent, but that's a whole other post.
