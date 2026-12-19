---
title: "How to Stream LLM Responses with SSE in Node.js"
subtitle: "Server-sent events, client disconnects and backpressure: what to handle so a streaming chat endpoint doesn't keep burning tokens for nobody."
tags: [llm, nodejs, backend, typescript, streaming]
---

The first time I wired an LLM into an API, I did the obvious thing: await the full completion, send JSON. It worked great in dev. Then someone asked a question that produced a long answer, and the user stared at a spinner for what felt like a geological era. Streaming fixes the feel of it. But a streaming endpoint has a few failure modes that a plain request/response handler just doesn't have, and most tutorials skip them.

This is how I'd build a streaming endpoint with server-sent events (SSE) in Node.js and Express, and the three things I'd check before calling it done.

## Why SSE and not WebSockets

For "server pushes tokens to one client, client sends one request", SSE is plenty. It's plain HTTP, it works through most proxies, and browsers have `EventSource` built in (though, spoiler, you'll probably use `fetch` instead, more on that below). WebSockets make sense when the client talks back constantly. A chat completion isn't that. It's one question, one long answer.

Lowkey, the best argument for SSE is that your existing auth, logging and rate limiting middleware just keep working. Nobody wants to rebuild those for a socket server.

## The minimal endpoint

SSE is a text format over a long-lived response. Each message is `data: ...` followed by a blank line. You set a few headers, flush them, and write.

Here I'm assuming you have some function `streamCompletion(prompt, signal)` that returns an async iterable of text chunks. Every major LLM SDK can give you something shaped like this, and if yours doesn't, wrapping it takes ten lines.

```typescript
import express from "express";

const app = express();
app.use(express.json());

app.post("/chat", async (req, res) => {
  const { prompt } = req.body as { prompt: string };

  res.status(200).set({
    "Content-Type": "text/event-stream",
    "Cache-Control": "no-cache, no-transform",
    Connection: "keep-alive",
    "X-Accel-Buffering": "no",
  });
  res.flushHeaders();

  const controller = new AbortController();
  res.on("close", () => controller.abort());

  try {
    for await (const chunk of streamCompletion(prompt, controller.signal)) {
      res.write(`data: ${JSON.stringify({ text: chunk })}\n\n`);
    }
    res.write("event: done\ndata: {}\n\n");
  } catch (err) {
    if (!controller.signal.aborted) {
      res.write(`event: error\ndata: ${JSON.stringify({ message: "stream failed" })}\n\n`);
    }
  } finally {
    res.end();
  }
});
```

A few details in there are doing real work.

`X-Accel-Buffering: no` tells nginx not to buffer the response. If you skip it, your beautiful token-by-token stream arrives as one big lump after the model finishes, and you'll spend an afternoon blaming the frontend. (Ask me how I know. Actually, don't.) If you're behind a different proxy or a CDN, check its buffering settings too, because the same thing happens there with different header names.

`JSON.stringify` on every chunk matters because LLM output contains newlines, and a raw newline inside a `data:` line breaks the SSE framing. Wrapping in JSON sidesteps the whole issue.

`no-transform` stops intermediaries from compressing or rewriting the body, which can also introduce buffering.

## Thing one: stop paying when the user leaves

This is the one that actually costs money. A user closes the tab halfway through an answer. Your server doesn't know, keeps pulling tokens from the provider, writes them into a dead socket, and bills you for the privilege of a response nobody will read.

That's the `res.on("close", ...)` line above. When the client disconnects, `close` fires on the response, we abort the controller, and the signal propagates to the upstream request. You need to actually pass `signal` into the SDK call or `fetch`, otherwise the abort is theater and the provider keeps generating.

```typescript
async function* streamCompletion(prompt: string, signal: AbortSignal) {
  const upstream = await fetch(process.env.LLM_URL!, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ prompt, stream: true }),
    signal,
  });
  if (!upstream.ok || !upstream.body) {
    throw new Error(`upstream ${upstream.status}`);
  }

  const decoder = new TextDecoder();
  for await (const bytes of upstream.body) {
    yield decoder.decode(bytes, { stream: true });
  }
}
```

That's a stand-in, since every provider has its own wire format and you'd parse their events here. The part to copy is the `signal` going into `fetch`, and the `{ stream: true }` on the decoder so a multi-byte character split across two network chunks doesn't turn into garbage.

One more thing on this: `close` also fires after a normal `res.end()`. Aborting an already finished controller is harmless, so I don't bother guarding it.

## Thing two: backpressure

`res.write()` returns `false` when the socket's buffer is full, meaning the client is reading slower than you're writing. Ignore that and Node queues the data in memory. With one slow client, who cares. With a few hundred on bad mobile connections, your memory graph starts looking like a ski slope in the wrong direction.

The fix is to wait for `drain`:

```typescript
import { once } from "node:events";

async function send(res: express.Response, data: unknown) {
  const ok = res.write(`data: ${JSON.stringify(data)}\n\n`);
  if (!ok) await once(res, "drain");
}
```

Then `await send(res, { text: chunk })` inside the loop. Because we're consuming an async iterable, pausing the loop also pauses reading from upstream, so the pressure propagates all the way back. Honestly this is the nicest part of using `for await`.

One catch: if the client disconnects while you're waiting on `drain`, that event may never fire. In `send`, race it against `close`, or the handler hangs forever and holds onto the upstream connection. I'd write it as `await Promise.race([once(res, "drain"), once(res, "close")])`. Not pretty, but it works. (`once` also rejects if the emitter emits `error`, which is what you want here.)

## Thing three: keep the connection alive

Idle connections get killed by proxies and load balancers, often after 30 to 60 seconds of silence. Reasoning models can sit quietly for a while before the first token shows up. If your stream is silent for that long, something in the middle will cut it.

SSE has a comment syntax for exactly this. Lines starting with a colon are ignored by clients:

```typescript
const heartbeat = setInterval(() => res.write(": ping\n\n"), 15_000);
res.on("close", () => clearInterval(heartbeat));
```

Put that right after `flushHeaders()`. Fifteen seconds is a number I picked because it's comfortably under common timeouts, not because I benchmarked it. Tune it for your infra.

## The client side, and why not EventSource

Browser `EventSource` only does GET and can't set headers. A chat endpoint wants a POST body and an `Authorization` header, so in practice you read the stream with `fetch`:

```typescript
const res = await fetch("/chat", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ prompt }),
  signal: abortController.signal,
});

const reader = res.body!.pipeThrough(new TextDecoderStream()).getReader();
let buffer = "";
while (true) {
  const { value, done } = await reader.read();
  if (done) break;
  buffer += value;
  const events = buffer.split("\n\n");
  buffer = events.pop()!;
  for (const e of events) handleEvent(e);
}
```

The `buffer` and `pop()` dance is the bit people forget. A network read can end in the middle of an event, so you only process complete ones and carry the remainder forward. Skip it and you'll get a JSON parse error roughly once every few hundred requests, which is the worst possible frequency for debugging.

And wire a "Stop" button to `abortController.abort()`. That closes the connection, which triggers the server's `close` handler, which aborts the upstream call. Nice chain, and it's the same one that handles tab closes.

## What I still don't love

Errors mid-stream are awkward. By the time something fails, you've already sent a 200. All you can do is emit an `error` event and let the client deal with it, which means your frontend needs a real error state for "answer cut off halfway", not just for failed requests. I haven't found a tidy pattern for retrying a half-delivered answer either. Resuming from where it died means tracking event IDs and keeping partial output somewhere, and for most chat UIs I'd just let the user hit regenerate.

If you only do one thing from this post, wire the abort signal through to the provider call. It's the cheapest fix with the most direct effect on your bill.
