---
title: "How to Build a Job Queue in Postgres with SKIP LOCKED"
subtitle: "A small, boring work queue on the database you already run, and the three ways it quietly goes wrong if you copy the first snippet you find."
tags: [databases, postgres, backend, queues]
---

Every few months someone on a team says "we need a queue" and the next ten minutes are spent deciding between Kafka, RabbitMQ, SQS and a vague feeling of dread. Meanwhile you already have a database sitting right there, doing nothing on a Tuesday afternoon. If your volume is modest, a Postgres job queue built on `FOR UPDATE SKIP LOCKED` is lowkey one of the nicest tools you can reach for.

I'm not saying replace Kafka. I've worked with Kafka and Bull and Redis in event-driven pipelines, and they earn their keep. But for "send this invoice email after the transaction commits" or "retry this third-party call later", a table is often enough. And it comes with a superpower: the job row can be inserted in the same transaction as the business data. No dual-write problem, no "the order saved but the message vanished" at 3am.

## The table

Keep it dull.

```sql
CREATE TABLE jobs (
  id            BIGSERIAL PRIMARY KEY,
  queue         TEXT        NOT NULL DEFAULT 'default',
  payload       JSONB       NOT NULL,
  status        TEXT        NOT NULL DEFAULT 'pending',
  attempts      INT         NOT NULL DEFAULT 0,
  max_attempts  INT         NOT NULL DEFAULT 5,
  run_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  locked_at     TIMESTAMPTZ,
  last_error    TEXT,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX jobs_pending_idx
  ON jobs (queue, run_at)
  WHERE status = 'pending';
```

The partial index matters more than it looks. Finished jobs pile up forever (nobody deletes them, it's giving "the cron job nobody owns"), and you don't want the worker's polling query wading through millions of `done` rows. The index only covers pending work, so it stays small.

## The claim query

Here's the part everyone fumbles. Two workers poll at the same moment. Without care, they both grab job 42 and the customer gets two invoices. With plain `FOR UPDATE`, the second worker blocks until the first finishes, which is correct but turns your worker pool into a polite single-file line.

`SKIP LOCKED` fixes that. Rows that another transaction has locked are just skipped, as if they weren't there.

```sql
WITH next AS (
  SELECT id
  FROM jobs
  WHERE status = 'pending'
    AND queue = $1
    AND run_at <= now()
  ORDER BY run_at, id
  LIMIT 10
  FOR UPDATE SKIP LOCKED
)
UPDATE jobs
SET status = 'running',
    locked_at = now(),
    attempts = attempts + 1
FROM next
WHERE jobs.id = next.id
RETURNING jobs.*;
```

One statement, so the lock and the status change happen atomically. Each worker gets a different batch. No coordination service, no Redis lock, no prayer.

Worth knowing: the Postgres docs are upfront that `SKIP LOCKED` gives you an "inconsistent" view of the table. That's fine for a queue (you want exactly that), and a bad idea for basically anything else.

## The worker loop in Node

Here's a minimal version with `pg`. I'd keep the handler logic separate from the claiming logic, because the second one is where the bugs live.

```typescript
import { Pool } from "pg";

const pool = new Pool();

const CLAIM_SQL = `
  WITH next AS (
    SELECT id FROM jobs
    WHERE status = 'pending' AND queue = $1 AND run_at <= now()
    ORDER BY run_at, id
    LIMIT $2
    FOR UPDATE SKIP LOCKED
  )
  UPDATE jobs
  SET status = 'running', locked_at = now(), attempts = attempts + 1
  FROM next
  WHERE jobs.id = next.id
  RETURNING jobs.*`;

type Job = { id: string; payload: unknown; attempts: number; max_attempts: number };

async function tick(queue: string, handler: (j: Job) => Promise<void>) {
  const { rows } = await pool.query<Job>(CLAIM_SQL, [queue, 10]);

  for (const job of rows) {
    try {
      await handler(job);
      await pool.query("UPDATE jobs SET status = 'done' WHERE id = $1", [job.id]);
    } catch (err) {
      const dead = job.attempts >= job.max_attempts;
      await pool.query(
        `UPDATE jobs
         SET status = $2,
             last_error = $3,
             run_at = now() + (power(2, attempts) * interval '10 seconds')
         WHERE id = $1`,
        [job.id, dead ? "dead" : "pending", String(err)]
      );
    }
  }

  return rows.length;
}
```

Backoff is done in SQL (`power(2, attempts) * 10 seconds`), so the retry delay doesn't depend on which worker happened to fail. Jobs that blow through `max_attempts` land in `dead`, where a human can look at them. Please look at them. A dead letter pile nobody reads is just a very expensive landfill.

## Failure mode one: the worker that dies mid-job

The claim query commits before the handler runs, so a row can sit in `running` forever if the process gets OOM-killed. That's why there's a `locked_at` column. A janitor query puts stuck jobs back:

```sql
UPDATE jobs
SET status = 'pending'
WHERE status = 'running'
  AND locked_at < now() - interval '10 minutes';
```

Pick the timeout longer than your slowest legitimate job, or you'll requeue work that's still running and now two workers are processing it. Which brings us to the uncomfortable bit.

## Failure mode two: you get at-least-once, not exactly-once

This is true of nearly every queue, and Postgres doesn't get a special pass. A job can run twice: the janitor requeued it, or the handler succeeded but the `done` update failed. So handlers must be idempotent. Pass an idempotency key to the payment provider, use `INSERT ... ON CONFLICT DO NOTHING`, check state before acting. I've seen this bite in billing flows where "just retry it" sounded harmless right up until it wasn't.

## Failure mode three: bloat and polling

A queue table is a high-churn table: every job gets inserted, updated twice, and eventually deleted. Postgres handles that, but dead tuples add up. Delete or archive finished jobs on a schedule, and make sure autovacuum is keeping up. Honestly, this is the one that surprises people the most, because the table looks tiny and the performance still gets weird.

For latency, you can poll every second or two, or add `LISTEN/NOTIFY` so workers wake up when a job is inserted. I'd start with polling and a short sleep when the queue is empty. Add `NOTIFY` only if the latency actually bothers someone. Notifications are not durable, so you still need the polling as a safety net anyway.

## Where I'd stop using this

A table queue gets uncomfortable when you need replay of old events, many independent consumer groups reading the same stream, or throughput in the tens of thousands per second. At that point the database is doing a job it wasn't built for and Kafka is no longer overkill, it's just the right tool. I don't have a clean number for where that line sits. It depends on your hardware, your payload sizes, and how much your DBA enjoys you.

Takeaway: if you need background jobs and already run Postgres, start with one table, `FOR UPDATE SKIP LOCKED`, a partial index, a janitor query, and idempotent handlers. You can always migrate later, and by then you'll actually know what you need.
