---
title: "How to Time Out and Cancel fetch in Node.js with AbortSignal"
subtitle: "fetch has no timeout by default. Here's how AbortSignal.timeout, AbortSignal.any and a client disconnect keep slow upstreams from eating your service."
tags: [nodejs, typescript, backend, reliability]
---
Native `fetch` in Node.js will wait for a response approximately forever. Well, not literally forever, but long enough that you'll be the one who gives up first, at 3am, staring at a dashboard where every request is "in flight" and nothing is finishing.

I've seen this movie with third-party integrations more than once. The partner API gets slow, not down, just slow. Your service keeps accepting requests, each one opens a call that never comes back, and eventually you're out of sockets, memory, or patience. Slow is worse than dead, because dead fails fast.

So let's fix it properly with `AbortSignal`.

## The one-liner you want

Modern Node has `AbortSignal.timeout(ms)`. It gives you a signal that aborts itself after the delay:

```ts
const res = await fetch("https://partner.example.com/invoices/42", {
  signal: AbortSignal.timeout(3000),
});
const invoice = await res.json();
```

That's it. If the whole thing takes longer than three seconds, the promise rejects. No `setTimeout`, no `clearTimeout`, no leaked timer keeping your process alive (a classic bug with the hand-rolled version, where you forget to clear it on success and your script just sits there like it's waiting for a bus).

One detail worth knowing: the timeout covers reading the body too, not just the headers arriving. If the server sends headers fast and then trickles the body one byte per second, `res.json()` will still get aborted. I like that. A lot of homemade timeouts only cover the first part and then wave through the slow drip.

## Telling a timeout from a cancel

When the signal fires, `fetch` rejects with a `DOMException`. The name tells you why:

```ts
async function getInvoice(id: string, signal?: AbortSignal) {
  try {
    const res = await fetch(`https://partner.example.com/invoices/${id}`, {
      signal: AbortSignal.timeout(3000),
    });
    if (!res.ok) throw new Error(`Upstream returned ${res.status}`);
    return await res.json();
  } catch (err) {
    if (err instanceof DOMException && err.name === "TimeoutError") {
      throw new UpstreamTimeoutError("partner API took longer than 3s");
    }
    throw err;
  }
}
```

A timeout from `AbortSignal.timeout` has the name `TimeoutError`. A manual `controller.abort()` gives you `AbortError` by default. This matters because they deserve different handling. A timeout is usually a retry-or-fail-with-504 situation. A manual abort usually means someone walked away and you shouldn't log it as an incident.

Also, and I keep forgetting to mention this to people: `fetch` doesn't reject on a 404 or 500. It only rejects on network failures and aborts. That `res.ok` check is doing real work.

## Combining a timeout with a cancel button

Here's where it gets interesting. Say a user triggers an export, and you want a 10 second cap, but you also want to stop immediately if they cancel or close the tab. Two reasons to abort, one `fetch`.

`AbortSignal.any` takes a list of signals and aborts when the first one does (Node 20.3 and up, so check your runtime before you copy this):

```ts
function fetchWithCancel(url: string, userSignal: AbortSignal) {
  const signal = AbortSignal.any([userSignal, AbortSignal.timeout(10_000)]);
  return fetch(url, { signal });
}
```

If your Node version is older, you can wire it up by hand with a controller and a couple of event listeners. It's about ten lines, it's annoying, and it's a good reason to upgrade.

## Stop working for people who left

This is the part that I think is most underused. In an HTTP handler, the client can disconnect at any moment. Impatient user, mobile network, a load balancer with opinions. If you don't notice, your service happily finishes a three-step upstream dance and then writes the result to a closed socket. Lowkey the most wasteful thing a backend can do.

In Express you can turn the disconnect into an abort:

```ts
import express from "express";

const app = express();

app.get("/reports/:id", async (req, res) => {
  const controller = new AbortController();

  res.on("close", () => {
    if (!res.writableFinished) controller.abort();
  });

  try {
    const data = await loadReport(req.params.id, controller.signal);
    res.json(data);
  } catch (err) {
    if (controller.signal.aborted) return; // client is gone, nobody to tell
    res.status(502).json({ error: "upstream failed" });
  }
});

async function loadReport(id: string, signal: AbortSignal) {
  const res = await fetch(`https://partner.example.com/reports/${id}`, {
    signal: AbortSignal.any([signal, AbortSignal.timeout(5000)]),
  });
  if (!res.ok) throw new Error(`Upstream returned ${res.status}`);
  return res.json();
}
```

The `res.writableFinished` check is there because `close` also fires on a normal, successful response. Without it you'd abort every request right after you finished it, which is harmless but makes for confusing logs. (Ask me how I know. Actually don't.)

The pattern is the same one Go people get from `context.Context`: pass the signal down, and let each layer decide what to do with it. In Node it's less pervasive, which means you have to be deliberate. Any function that does I/O and might take a while should accept an optional `signal` as its last parameter. Boring convention, huge payoff.

## What abort does and doesn't do

Aborting a `fetch` stops *your side* of the conversation: the connection gets torn down and the promise rejects. It does not undo anything on the server. If you sent a `POST /payments` and aborted at the 3 second mark, the payment may well have gone through. You just didn't hear about it.

For reads, who cares. For writes, this is where idempotency keys earn their salary. A timeout on a mutating call means "I don't know what happened," and the honest next step is to retry with the same idempotency key or look the state up, not to assume it failed. I've thought about this a lot in billing contexts, and "assume it failed" is how you charge someone twice and then explain it to finance.

## Picking the number

Three seconds, five seconds, ten: where do these come from? Honestly, mostly vibes unless you measure. What I'd probably do is look at the p99 latency of the upstream under normal conditions, add some headroom, and set the timeout there. Too tight and you'll cut off requests that were about to succeed. Too loose and you've rebuilt "wait forever" with extra steps.

And remember timeouts stack. If your handler calls the partner twice in sequence with a 5 second timeout each, your user may wait ten. Either give the whole handler one deadline and pass its signal down, or do the math on purpose. I haven't found a perfectly clean way to budget this across deeply nested calls without passing a deadline around everywhere, so if you have one, I'd like to hear it.

## Where to start

Grep your codebase for `fetch(` and `axios` calls with no timeout. Add `signal: AbortSignal.timeout(...)` to the ones that hit third parties first. That alone will probably remove your next slow-upstream incident before it starts.
