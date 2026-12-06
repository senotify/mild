---
title: "Transactional Outbox Pattern with Postgres and Kafka"
subtitle: "How to stop losing events when your database commit succeeds and your Kafka publish doesn't, with a working Node.js relay."
tags: [system-design, postgres, kafka, distributed-systems, nodejs]
---

Here's a bug I've seen in some form on basically every event-driven system: you save a row to the database, then you publish an event to Kafka, and one of those two things fails. Usually the second one. Now the invoice exists but nobody downstream knows about it. Or worse, the event went out and the transaction rolled back, so everyone is talking about an invoice that doesn't exist.

The transactional outbox pattern fixes this, and it's one of those ideas that sounds boring until you've been paged for the thing it prevents.

## The dual write problem

Here's the code that looks fine in review:

```typescript
async function createInvoice(input: InvoiceInput) {
  const invoice = await db.invoice.create({ data: input });
  await kafka.send({
    topic: "invoice.created",
    messages: [{ key: invoice.id, value: JSON.stringify(invoice) }],
  });
  return invoice;
}
```

Two systems, two writes, no shared transaction. There's no way to make these atomic with a try/catch. If you publish first and then insert, a failed insert leaves a phantom event. If you insert first and then publish, a crash between the two (deploy, OOM kill, the pod getting evicted at the worst possible second) leaves a silent gap. Wrapping it in a retry helps with flaky networks but does nothing for a process that just dies.

You could reach for two-phase commit. I wouldn't. Kafka doesn't participate in your Postgres transaction, and the distributed transaction machinery you'd need is a whole project of its own.

## The idea: write the event to your own database

The outbox pattern sidesteps the problem by only writing to one system in the request path. You add a table, and in the same transaction as your business change, you insert a row describing the event you want to publish. A separate process reads that table and ships rows to Kafka.

```sql
CREATE TABLE outbox (
  id           BIGSERIAL PRIMARY KEY,
  aggregate_id TEXT        NOT NULL,
  topic        TEXT        NOT NULL,
  payload      JSONB       NOT NULL,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  published_at TIMESTAMPTZ
);

CREATE INDEX outbox_unpublished_idx
  ON outbox (id)
  WHERE published_at IS NULL;
```

The partial index matters. Once the table has a few million published rows in it, you don't want the relay scanning past all of them to find the five that are pending. (Ask me how I know that scanning old rows is a bad time. Actually, don't, it's a boring story.)

And the write path becomes:

```typescript
async function createInvoice(input: InvoiceInput) {
  return db.$transaction(async (tx) => {
    const invoice = await tx.invoice.create({ data: input });
    await tx.outbox.create({
      data: {
        aggregateId: invoice.id,
        topic: "invoice.created",
        payload: invoice,
      },
    });
    return invoice;
  });
}
```

Now the invoice and its event commit together or not at all. The atomicity problem is gone, because it's just one database transaction, which Postgres has been good at since before some of us were born.

## The relay

Something has to move rows from the table to Kafka. The simplest version is a polling loop. It's not glamorous, but it works, and lowkey it's what I'd start with on most projects.

```typescript
async function relayOnce(batchSize = 100): Promise<number> {
  return db.$transaction(async (tx) => {
    const rows = await tx.$queryRaw<OutboxRow[]>`
      SELECT id, aggregate_id, topic, payload
      FROM outbox
      WHERE published_at IS NULL
      ORDER BY id
      LIMIT ${batchSize}
      FOR UPDATE SKIP LOCKED
    `;

    if (rows.length === 0) return 0;

    await producer.sendBatch({
      topicMessages: groupByTopic(rows),
    });

    await tx.$executeRaw`
      UPDATE outbox SET published_at = now()
      WHERE id = ANY(${rows.map((r) => r.id)})
    `;

    return rows.length;
  });
}

async function runRelay() {
  while (!shuttingDown) {
    const n = await relayOnce();
    if (n === 0) await sleep(500);
  }
}
```

`FOR UPDATE SKIP LOCKED` lets you run several relay instances without them fighting over the same rows. If you want the full story on that trick, I wrote about it in the Postgres job queue post. Same idea here: the outbox table is basically a job queue where the job is "tell Kafka about this."

One thing to notice: I'm holding a database transaction open while calling Kafka. That's a trade-off. If Kafka is slow, your relay holds locks on a batch of rows for a while, but those rows are only the ones this relay picked, and nothing in your request path touches them. I'm fine with that. If it bothers you, you can claim rows with a status column first and publish outside the transaction, but then you have to handle claim timeouts, and that's more moving parts.

## You will still get duplicates

This is the part people skip, and it's where the pattern gets misunderstood. The outbox gives you at-least-once delivery, not exactly-once.

Look at the relay again. It sends to Kafka, then marks the rows as published. If the process dies between those two steps, the rows stay unpublished, and the next relay run sends them again. Kafka got the event twice.

So consumers must be idempotent. Put a stable event ID in the message (the outbox row id works), and have consumers record the IDs they've processed, or make their writes naturally idempotent with upserts. I covered idempotency keys on the API side in an earlier post, and the same thinking applies here. Honestly, if your consumers can't handle a duplicate, they were already going to break the first time Kafka rebalanced, so the outbox isn't really the problem.

You can also enable the idempotent producer in your Kafka client. That dedupes retries within a single producer session, which is nice, but it doesn't save you from the crash-between-send-and-mark case, because a restarted relay is a new producer. Don't lean on it for this.

## Ordering

Kafka only guarantees order within a partition, so use the aggregate ID as the message key. All events for one invoice then land on the same partition, in the order the relay sent them.

The relay sends in `id` order, which is the order of insertion into the outbox. But, and this one bit me in a design review once, `BIGSERIAL` values are assigned at insert time, not commit time. Two transactions can grab ids 100 and 101, and 101 can commit first. If your relay runs in between, it can publish 101, then later find 100. For events about the same aggregate this is usually fine, since you typically lock the aggregate row anyway, which serializes those writes. For events across different aggregates, nobody should be relying on cross-key ordering with Kafka anyway.

If you do need strict ordering per aggregate, lock the parent row (`SELECT ... FOR UPDATE` on the invoice) before inserting the outbox row. Boring, effective.

## Cleaning up

An outbox table grows forever if you let it. I'd delete published rows older than a day or two in a small scheduled job, in batches:

```sql
DELETE FROM outbox
WHERE id IN (
  SELECT id FROM outbox
  WHERE published_at < now() - interval '2 days'
  LIMIT 5000
);
```

Keep a couple of days around so you can replay or debug. Delete in batches so you don't hold a giant lock or bloat the WAL in one go. And watch the table's dead tuples, because a table with constant insert-update-delete churn will make autovacuum earn its paycheck.

## Polling or CDC?

There's an alternative to the polling relay: change data capture, with something like Debezium reading the Postgres WAL and publishing outbox rows to Kafka directly. It's lower latency and doesn't hammer the database with polls.

I'd still start with polling. A 500ms poll interval is fine for most business events (billing, notifications, sync to other services), and you don't need to operate a Kafka Connect cluster and a replication slot. CDC is lovely, but a replication slot that nobody is consuming will happily fill your disk, and that's a fun way to learn about WAL retention at 3am. Move to CDC when polling latency or load actually hurts, not before. Your mileage may vary if you're pushing serious volume.

## What I'd actually do

Add the outbox table, write to it in the same transaction as your business change, and run a small relay with `SKIP LOCKED`. Make every consumer idempotent, key messages by aggregate ID, and delete old rows. That's it.

I still don't have a clean answer for the "event schema changes while rows are sitting in the outbox" problem. Versioning the payload helps, but it's one more thing to remember on deploy day.
