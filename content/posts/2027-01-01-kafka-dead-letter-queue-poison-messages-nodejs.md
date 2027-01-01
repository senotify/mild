---
title: "Kafka Dead Letter Queue in Node.js: Handling Poison Messages"
subtitle: "How one bad message can freeze a whole partition, and a small retry plus dead letter topic setup with KafkaJS that keeps the line moving."
tags: [kafka, nodejs, distributed-systems, backend]
---

Happy new year. Let's start it the way many of my years have started: with a consumer stuck on one message, throwing the same exception forever, while the lag graph climbs like it's training for something.

That message has a name. It's a poison message, and if you run Kafka consumers in Node.js for long enough, you'll meet one. This post is about what to do when it shows up, so your on-call person doesn't have to find out at 3am.

## Why one bad message hurts so much

Kafka keeps order within a partition. The consumer reads offset 100, processes it, commits, then reads 101. There's no "skip this one for now" built in. If your handler throws on offset 100 and you retry forever (which is what a lot of default setups do), offset 101 and everything behind it just waits.

So a single malformed JSON payload, or a record referencing a customer that doesn't exist yet, can stop an entire partition. Not slow it down. Stop it. Ngl, it's one of the more humbling failure modes in event-driven systems, because the system is technically "working" the whole time.

The fix isn't "catch everything and move on". Silently swallowing errors is how you lose billing events and find out at month end. The fix is to decide, per failure, whether it's worth retrying, and if not, park the message somewhere you can look at it later.

## Two kinds of failures

This is the part that matters most, and I think people skip it.

Transient failures: the database timed out, a downstream API returned 503, a lock wasn't available. Retrying makes sense. The same message will probably succeed in a few seconds.

Permanent failures: the payload doesn't match the schema, a required field is null, a foreign key will never resolve. Retrying these is just a very expensive way to produce the same stack trace. No amount of waiting helps.

If you can tell them apart in code, half the work is done. I usually do it with a tiny error class:

```ts
export class PermanentError extends Error {
  constructor(message: string, readonly cause?: unknown) {
    super(message);
    this.name = "PermanentError";
  }
}
```

Validation failures throw `PermanentError`. Everything else is assumed transient until proven otherwise. You won't classify everything perfectly (nobody does), but the bucket for "unknown" should lean toward retry and then, eventually, dead letter anyway.

## The shape of the solution

Three pieces: bounded retries in the consumer, a dead letter topic, and headers that explain why a message ended up there.

The dead letter topic is just another Kafka topic. I name it after the source: `invoices.events.dlq`. The record keeps its original key and value, and the context goes into headers so you never have to alter the payload.

```ts
import { Kafka, EachMessagePayload } from "kafkajs";

const kafka = new Kafka({ clientId: "invoice-worker", brokers: ["localhost:9092"] });
const consumer = kafka.consumer({ groupId: "invoice-worker" });
const producer = kafka.producer();

const MAX_ATTEMPTS = 4;

const sleep = (ms: number) => new Promise((r) => setTimeout(r, ms));

async function handleWithRetry(payload: EachMessagePayload) {
  const { topic, partition, message } = payload;
  let lastError: unknown;

  for (let attempt = 1; attempt <= MAX_ATTEMPTS; attempt++) {
    try {
      await processInvoiceEvent(message);
      return;
    } catch (err) {
      lastError = err;
      if (err instanceof PermanentError) break;
      await sleep(Math.min(1000 * 2 ** attempt, 15000));
    }
  }

  await producer.send({
    topic: `${topic}.dlq`,
    messages: [
      {
        key: message.key,
        value: message.value,
        headers: {
          "x-original-topic": topic,
          "x-original-partition": String(partition),
          "x-original-offset": message.offset,
          "x-error": String((lastError as Error)?.message ?? lastError).slice(0, 500),
          "x-failed-at": new Date().toISOString(),
        },
      },
    ],
  });
}

await consumer.connect();
await producer.connect();
await consumer.subscribe({ topic: "invoices.events" });
await consumer.run({ eachMessage: handleWithRetry });
```

If the function returns normally, KafkaJS commits the offset (by default it auto-resolves and commits periodically). If the DLQ send itself throws, the error bubbles up, the offset isn't resolved, and the message gets redelivered. That's what you want: never acknowledge a message you failed to park.

## Sleeping inside the handler is a trade-off

Look at that `sleep`. While it runs, the partition is blocked. For a few seconds of backoff that's fine, and honestly it's the simplest thing that works. I'd start here.

But if your retries need to span minutes, blocking the partition stops being cute. The usual alternative is retry topics: `invoices.events.retry-1m`, `invoices.events.retry-10m`, each with a consumer that waits until the message is old enough before processing. It unblocks the main flow, and it adds more topics, more consumers and more ways to get the wiring wrong. I've seen people build this before they had a single real poison message. Skill issue, and I say that with love, because I've done it too.

My rule of thumb: in-process retries for seconds, retry topics only when you've measured that blocking hurts.

## Ordering gets a bit weird

Here's the catch nobody mentions in the happy-path tutorials. Once you dead letter message 100 and move on to 101, you've broken ordering for that key. If 101 was "invoice updated" and 100 was "invoice created", the update now runs against nothing.

There are a few ways to live with this. Make handlers idempotent and tolerant of missing state (an update for an unknown invoice becomes a permanent failure too, which lands in the DLQ, which is at least consistent). Or, for the strict cases, stop the consumer on purpose for that key and page someone. Some data really is more important than throughput, and billing is often that kind of data.

I don't have a clean universal answer here. It depends on what "wrong order" costs you.

## Someone has to look at the DLQ

A dead letter topic nobody reads is just a trash can with extra steps. It's the TODO from 2019 of messaging.

At minimum: alert when the DLQ receives anything (or anything above a small rate), and give yourself a way to replay. Replay can be a tiny script that reads the DLQ, strips the `x-` headers and produces the records back to the original topic after you've fixed the bug or the data. Keep the original key so partitioning stays the same.

A couple of other notes:

- Log the offset and partition alongside the error. Future you will want to correlate with the broker.
- Don't put huge stack traces into headers. Truncate, like I did above.
- Retention on the DLQ should be long. You'll often fix the bug a week later.

## What I'd do on Monday

Add the `PermanentError` class, wrap your handler with bounded retries, and create one `.dlq` topic for your busiest consumer. Hook an alert to it. That's maybe an hour of work, and it turns "the consumer is stuck and nobody knows why" into "a message failed, here's the offset and the reason." Start there, and only build retry topics when the blocking actually bites.
