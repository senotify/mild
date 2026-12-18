---
title: "Why Redis Distributed Locks Need Fencing Tokens"
subtitle: "A lock with a TTL can expire while you're still holding it. Here's how fencing tokens in Postgres make the stale writer lose."
tags: [distributed-systems, redis, postgres, nodejs]
---

Here's a fun way to ruin a Tuesday: you take a Redis lock, start a billing job, your process hits a long GC pause (or the VM gets paused, or the network hiccups), the lock's TTL expires, a second worker takes the lock and starts the same job, and then your first worker wakes up and keeps going like nothing happened. Two workers, both convinced they own the lock. Both writing.

That's the core problem with distributed locks built on TTLs, and it's why "just use Redis `SET NX PX`" is only half an answer. The other half is something called a fencing token. It's small, it's boring, and it's the thing that actually makes the lock safe.

## The lock is a lease, not a lock

A lock in a single process is simple. You hold it until you release it, and nobody else gets in. A distributed lock can't promise that, because the holder can die or stall, and the system needs to eventually take the lock back. So we add a TTL. Now it's not a lock, it's a lease: "you own this for 30 seconds, probably."

The "probably" is the whole story. The lock service has no way to stop a paused process from continuing to run. The process doesn't know it was paused, either. From inside, no time passed. It checks `if (haveLock)`, sees true from before the pause, and happily writes.

You can shrink the window with a longer TTL or lease renewal. You can't close it. Clocks drift, processes stall, packets arrive late. Martin Kleppmann wrote the well-known critique of Redlock on exactly this point, and I think he's right: if correctness depends on the lock never being held by two parties at once, a TTL alone can't give you that.

## What a fencing token does

The fix is to make the resource itself reject stale writers. Every time the lock is granted, it comes with a number that only goes up. Worker A gets token 41. A stalls, the lease expires, worker B gets token 42. When either worker writes to the protected resource, it sends its token. The resource remembers the highest token it has seen and refuses anything lower.

So when A wakes up and tries to write with 41, the database says "I've already seen 42, go away." A's write fails, A notices, A stops. No corruption. The lock is still "wrong" in the sense that two workers believed they held it, but it doesn't matter, because the thing that matters (the write) is protected.

Ngl, this is the part most tutorials skip, and it's the part that makes the difference between a lock that works in a demo and one that works at 3am.

## Getting a monotonic token out of Redis

Redis can hand out increasing numbers with `INCR`. Pair it with the lock acquisition:

```ts
import { randomUUID } from "node:crypto";
import Redis from "ioredis";

const redis = new Redis();

const ACQUIRE = `
if redis.call("set", KEYS[1], ARGV[1], "NX", "PX", ARGV[2]) then
  return redis.call("incr", KEYS[2])
end
return nil
`;

export async function acquire(name: string, ttlMs: number) {
  const owner = randomUUID();
  const token = await redis.eval(
    ACQUIRE,
    2,
    `lock:${name}`,
    `lock:${name}:token`,
    owner,
    ttlMs,
  );
  if (token === null) return null;
  return { owner, token: Number(token) };
}
```

The Lua script makes "take the lock" and "bump the counter" a single atomic step, so you can't get a token without the lock or a lock without a token. The counter key never expires, so the numbers keep climbing across leases.

One caveat I should be upfront about: this is a single Redis node. If it fails over to a replica that hadn't replicated the last `INCR`, the counter can go backwards. If you need hard guarantees, the token should come from something with real consensus or from the database you're already protecting. Which brings us to the next part.

## Enforcing the token in Postgres

The enforcement lives where the data lives. Say you have a table of invoices and a job that closes billing periods. Add a column for the last token that touched the row:

```sql
ALTER TABLE billing_periods
  ADD COLUMN last_fence bigint NOT NULL DEFAULT 0;
```

Then every write from the locked job includes the token in the `WHERE` clause:

```ts
import type { Pool } from "pg";

export async function closePeriod(
  pool: Pool,
  periodId: string,
  token: number,
) {
  const res = await pool.query(
    `UPDATE billing_periods
        SET status = 'closed', last_fence = $2
      WHERE id = $1 AND last_fence <= $2`,
    [periodId, token],
  );

  if (res.rowCount === 0) {
    throw new Error("stale lock holder: fencing token rejected");
  }
}
```

That `last_fence <= $2` is the entire trick. If a newer holder already wrote with token 42, the stale holder's update with 41 matches zero rows. We turn "zero rows updated" into an error, and the stale worker aborts.

Use `<=` rather than `<` if the same holder writes to the same row more than once during one lease. Otherwise your own second write gets rejected, which is a very annoying way to learn about off-by-one errors.

## When the resource can't check tokens

Sometimes the thing you're protecting isn't yours. A payment provider's API doesn't know about your fencing tokens. An S3 object write doesn't either. What now?

Honestly, there's no clean answer, and I don't think anyone pretends there is. The usual options:

- Make the operation idempotent, with an idempotency key derived from the work (invoice ID plus period), so a duplicate call is a no-op on the other side. This is usually the real fix.
- Write to your own database first with the fencing check, and have a separate, single-consumer process call the external system from that record (the outbox pattern, if you've read my earlier post on it).
- Accept the risk and make sure a duplicate is detectable and reversible. Not great, but sometimes it's the honest answer.

If none of those work, you're back to hoping the lease is long enough, and that's a vibes-based architecture. I've been there. It's fine until it isn't.

## Do you even need a lock?

Worth asking before building any of this. A lot of "distributed locks" in the wild are guarding something that a database can already guard. A unique constraint, `SELECT ... FOR UPDATE`, an advisory lock, or an optimistic version column does the job with one less moving part, and the database is the single source of truth about its own rows.

My rough rule: if the protected resource is in Postgres, use Postgres to protect it. Reach for a Redis lock when you're coordinating work that isn't a single row, like "only one pod runs this nightly job," and even then, put the fencing check on whatever the job writes.

Also, and I say this with love for Redis, an efficiency lock (avoid duplicate work, nobody gets hurt if it happens twice) and a correctness lock (duplicate work corrupts money) are different things. Plain `SET NX PX` is fine for the first kind. For the second kind you want the token.

## The takeaway

A TTL lock tells you who probably owns something right now. A fencing token makes sure that being wrong about it doesn't hurt. If a stale holder writing to your data would be a problem, add a monotonically increasing token to the lock and have the write itself reject anything older than what it's already seen.

It's maybe twenty lines of code. Your future on-call self will not know why nothing broke, which is the best possible outcome.
