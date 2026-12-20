---
title: "How to Design a Webhook Delivery System with Retries"
subtitle: "Sending webhooks sounds like one HTTP POST. Here's the outbox, retry schedule and dead-letter handling that keep it from becoming your next on-call story."
tags: [system-design, webhooks, backend, postgres, nodejs]
---

Every B2B product eventually gets the request: "can you just POST to our server when something happens?" Sure. One HTTP call. Ten lines of code. Ship it before lunch.

Then a customer's endpoint goes down for six hours, your process restarts mid-send, and someone asks why they got the same "invoice paid" event four times. Designing a webhook delivery system is a small problem with a very large number of ways to be quietly wrong. I've seen the billing-integration flavor of this a lot, and the shape of the fix is pretty consistent.

(I wrote about verifying incoming webhook signatures a while back. This is the other side of the wire: you're the one sending, and the receiver's server is somebody else's computer that you don't control.)

## Don't send from the request handler

The first instinct is to fire the webhook right after the database commit, inside the same code path. Don't. If the POST is slow, your API is slow. If the process dies between the commit and the POST, the event is gone and nobody knows.

Write the event to a table in the same transaction as the business change, and let a separate worker deliver it. That's the outbox idea, and it's boring in the best way. Either the invoice is paid and the event exists, or neither happened.

```sql
CREATE TABLE webhook_deliveries (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  endpoint_id  uuid NOT NULL REFERENCES webhook_endpoints(id),
  event_id     uuid NOT NULL,
  payload      jsonb NOT NULL,
  status       text NOT NULL DEFAULT 'pending',
  attempts     int NOT NULL DEFAULT 0,
  next_attempt_at timestamptz NOT NULL DEFAULT now(),
  last_error   text,
  created_at   timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX webhook_deliveries_due
  ON webhook_deliveries (next_attempt_at)
  WHERE status = 'pending';
```

One row per (event, endpoint) pair. If a customer has three endpoints subscribed, that's three rows, and each one succeeds or fails on its own. Don't share a single "delivered" flag across endpoints, ngl, that bug lives rent free in a lot of codebases.

The partial index matters more than it looks. The worker only ever asks "what's due?", and a table that's 99% delivered rows shouldn't make that question slow.

## The worker loop

Claim a batch with `FOR UPDATE SKIP LOCKED` so multiple workers don't fight over the same rows. I covered that pattern in the Postgres job queue post, so I won't repeat the details here. The part specific to webhooks is what happens after the claim.

```ts
async function deliver(row: Delivery, endpoint: Endpoint) {
  const body = JSON.stringify(row.payload);
  const res = await fetch(endpoint.url, {
    method: "POST",
    headers: {
      "content-type": "application/json",
      "x-webhook-id": row.event_id,
      "x-webhook-attempt": String(row.attempts + 1),
      "x-webhook-signature": sign(endpoint.secret, body),
    },
    body,
    signal: AbortSignal.timeout(10_000),
    redirect: "manual",
  });
  return res.status;
}
```

Three details in there are doing real work. The timeout is mandatory: a receiver that accepts the connection and then sits there will otherwise hold a worker slot forever. `redirect: "manual"` stops a redirect from bouncing your signed payload somewhere you didn't intend. And the `x-webhook-id` header is the event id, not the delivery id, which brings us to the part everyone gets wrong.

## You are giving at-least-once, so say so

You cannot give exactly-once delivery over HTTP. If the receiver processes your request and the response gets lost, you'll retry, and they'll see it twice. No amount of cleverness on your side fixes that.

So don't pretend. Document that delivery is at-least-once, send a stable event id on every attempt, and tell receivers to dedupe on it. Honestly, the best thing you can do for your customers' sanity is put that sentence in the first paragraph of your webhook docs, in bold.

Also: ordering isn't guaranteed either. If `invoice.created` fails once and `invoice.paid` goes through, the receiver sees them backwards. Including a timestamp or a monotonically increasing sequence in the payload lets them cope. I'd also lean toward thin payloads for anything where order matters, so the receiver can fetch current state instead of trusting a stale snapshot.

## Which responses should you retry?

Not all failures are equal. My rough rule:

- 2xx: done, mark delivered.
- 5xx, timeouts, connection errors, 429: retry with backoff.
- 410 Gone: the endpoint is deliberately dead, stop and disable it.
- Other 4xx: the receiver is rejecting you. Retry a handful of times (people deploy bad validation constantly), then give up.

Treat 3xx as a failure and surface it in the error message. Following redirects blindly is how you end up POSTing customer data to a login page.

## Backoff, with jitter, and a ceiling

A fixed retry every 30 seconds is how you turn a customer's brief outage into a self-inflicted DDoS the moment they come back. You want exponential backoff plus jitter, so the thundering herd spreads out.

```ts
const SCHEDULE_SECONDS = [30, 120, 600, 3600, 6 * 3600, 24 * 3600];

function nextAttemptDelay(attempts: number): number | null {
  const base = SCHEDULE_SECONDS[attempts];
  if (base === undefined) return null; // out of retries
  const jitter = base * 0.2 * (Math.random() * 2 - 1);
  return Math.round(base + jitter);
}
```

A schedule that stretches over a day or two is friendlier than hammering for ten minutes. Most real outages are "someone's deploy broke the endpoint" and last somewhere between ten minutes and a few hours. I picked those numbers by vibes, to be fair, so tune them against what your customers actually experience.

When `nextAttemptDelay` returns null, mark the row `failed`. Don't delete it. Which brings us to...

## Dead letters are a feature

A failed delivery that vanishes is the worst possible outcome, because the customer's data is now out of sync and neither of you knows. Keep the row, keep `last_error`, and give people a way to replay it from a dashboard or an API call. Replaying should just reset `status` to `pending` and `next_attempt_at` to now. That's it.

Keep a log of response status and a truncated response body (a few KB, not the whole thing) per attempt. When a customer says "we never got it", the first thing you want is proof of what their server actually answered. It settles arguments quickly.

## Protect the healthy endpoints from the sick ones

One slow endpoint can eat every worker if you let it. A customer whose server takes the full 10 seconds on every request, multiplied by a few thousand queued events, will starve everybody else.

Two cheap defenses. First, cap concurrency per endpoint, even something small like 5 in-flight at once. Second, if an endpoint fails consistently (say 50 consecutive failures, or failing for 3 days straight), auto-disable it and email the owner instead of retrying forever. Re-enabling should be a deliberate click. A circuit breaker, basically, except the breaker is a boolean column and an apologetic email.

I haven't found a clean answer for per-endpoint concurrency across multiple worker processes without adding Redis or advisory locks. Postgres advisory locks keyed on the endpoint id work okay for small numbers. For larger fan-out, I'd probably move deliveries onto a real queue and keep Postgres as the source of truth. Your mileage may vary.

## Cleanup

Delivered rows pile up fast. Partition by month or run a nightly job that deletes anything delivered more than, say, 30 days ago. Otherwise the table that was supposed to be "just a little outbox" becomes the biggest thing in your database, and you'll discover this at the worst moment.

## What I'd ship first

Outbox table in the same transaction, a worker with a hard timeout, event ids on every request, exponential backoff with jitter, and a failed state you can replay. That's the version I'd put in front of customers. Everything else (per-endpoint concurrency, auto-disable, delivery logs) can come in the second sprint, as long as the first version never loses an event.
