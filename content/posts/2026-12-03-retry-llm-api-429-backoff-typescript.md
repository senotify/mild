---
title: "How to Retry LLM API Rate Limits (429) in TypeScript"
subtitle: "Exponential backoff with jitter, Retry-After, and a retry budget, so your LLM calls survive a bad afternoon without making it worse."
tags: [ai, llm, typescript, nodejs, reliability]
---

Every LLM provider will eventually answer your request with a 429 or a 5xx. Not might. Will. And the way most of us first handle it is a `for` loop with `await sleep(1000)` in it, which works great right up until fifty workers do the same thing at the same second.

This post is about retrying LLM API calls properly in TypeScript: what to retry, how long to wait, and when to just give up and let the error bubble. I'm using plain `fetch` so the idea carries over to whatever SDK you've got.

## First, what's actually worth retrying

Not every error deserves a second try. Retrying a 400 because your prompt is too long is like pressing the elevator button harder. The answer won't change.

Roughly, I'd retry these:

- 429 (rate limited)
- 500, 502, 503, 504 (provider is having a moment)
- Network errors and timeouts (connection reset, DNS hiccup, your own abort signal firing)

And I'd never retry 400, 401, 403, or 404. If your API key is wrong, the hundredth attempt will be just as wrong as the first, except now it's in your logs a hundred times.

One more that people miss: some providers return an overloaded error as a 529 or inside a streamed response after a 200. Check your provider's docs, because "the status was 200" doesn't always mean "it worked." I'm not going to guess at provider-specific codes here.

## Backoff with jitter (the part everyone skips)

Exponential backoff means you wait 1s, then 2s, then 4s, and so on. Good. But if a hundred requests all fail at the same moment, they all wait exactly 1s and all retry at the same moment. You've built a very polite stampede.

Jitter fixes this by randomizing the wait. The version I reach for is "full jitter": pick a random number between 0 and the exponential cap.

```ts
function backoffMs(attempt: number, baseMs = 500, capMs = 30_000): number {
  const exp = Math.min(capMs, baseMs * 2 ** attempt);
  return Math.random() * exp;
}
```

Yes, that means sometimes you wait 12 milliseconds on attempt 4. That's fine. The average spread is the point, not any single wait. Ngl, this surprised me the first time I saw it, because a retry that fires almost immediately feels wrong. It isn't.

## Respect Retry-After

Many providers send a `Retry-After` header with a 429, telling you how long they want you to wait. It's either a number of seconds or an HTTP date. If the server tells you, listen to it. It knows more about its own load than your guess does.

```ts
function retryAfterMs(res: Response): number | null {
  const h = res.headers.get("retry-after");
  if (!h) return null;
  const secs = Number(h);
  if (Number.isFinite(secs)) return secs * 1000;
  const date = Date.parse(h);
  return Number.isNaN(date) ? null : Math.max(0, date - Date.now());
}
```

When the header is there, I use whichever is larger: the header value or my own backoff. When it's missing, I fall back to the jittered number.

## Putting it together

Here's the wrapper. It takes a function that returns a `Response`, so you can wrap any `fetch` call.

```ts
const RETRYABLE = new Set([429, 500, 502, 503, 504]);

const sleep = (ms: number, signal?: AbortSignal) =>
  new Promise<void>((resolve, reject) => {
    const t = setTimeout(resolve, ms);
    signal?.addEventListener(
      "abort",
      () => {
        clearTimeout(t);
        reject(signal.reason);
      },
      { once: true }
    );
  });

export async function fetchWithRetry(
  doFetch: () => Promise<Response>,
  opts: { maxAttempts?: number; signal?: AbortSignal } = {}
): Promise<Response> {
  const maxAttempts = opts.maxAttempts ?? 5;

  for (let attempt = 0; ; attempt++) {
    let res: Response | null = null;
    try {
      res = await doFetch();
      if (!RETRYABLE.has(res.status)) return res;
    } catch (err) {
      if (opts.signal?.aborted) throw err;
      if (attempt + 1 >= maxAttempts) throw err;
    }

    if (res && attempt + 1 >= maxAttempts) return res;

    const wait = Math.max(
      backoffMs(attempt),
      res ? retryAfterMs(res) ?? 0 : 0
    );
    await res?.body?.cancel();
    await sleep(wait, opts.signal);
  }
}
```

A few details in there that are easy to forget. We cancel the body of the failed response so the connection can be reused instead of dangling. We pass the abort signal into the sleep, so cancelling a request actually cancels the retry loop (otherwise your user closes the tab and your server keeps politely waiting 20 seconds for nobody). And on the last attempt we return the failed response instead of throwing, so the caller can read the error body and log something useful.

## The retry budget: don't let retries become the outage

Here's the failure mode that bit me conceptually even when it didn't bite me in production. Say your provider is struggling and 50% of calls fail. With 5 attempts per call, you're now sending up to 5x the traffic at a provider that's already struggling. You've turned a partial outage into a full one, and it's your fault. Skill issue, honestly, and a very common one.

The fix is a budget. Something simple: allow retries only up to some fraction of your recent request volume, say 10 to 20 percent. When the budget is spent, fail fast.

```ts
class RetryBudget {
  private requests = 0;
  private retries = 0;
  constructor(private ratio = 0.1, private minRetries = 10) {}

  onRequest() {
    this.requests++;
    if (this.requests > 1000) {
      this.requests = Math.floor(this.requests / 2);
      this.retries = Math.floor(this.retries / 2);
    }
  }

  tryAcquire(): boolean {
    if (this.retries < this.minRetries + this.requests * this.ratio) {
      this.retries++;
      return true;
    }
    return false;
  }
}
```

The halving is a crude way to make old traffic fade out so the budget reflects "recently" and not "since boot." You'd call `onRequest()` once per logical call and `tryAcquire()` before each retry. There are fancier sliding-window versions, and I'd probably just use a library if I needed precision. For most apps this crude one is plenty.

## LLM-specific stuff worth a thought

Retries on LLM calls cost real money and real time. A few things I'd keep in mind:

Timeouts matter more than usual. A completion can legitimately take a long time, but a request that hangs for 5 minutes isn't "thinking," it's stuck. Set a per-attempt timeout with `AbortSignal.timeout()` so a hung connection counts as a retryable failure.

Streaming changes the story. If you've already streamed half a response to the user and the connection drops, a blind retry means they see the answer start over. Either buffer and retry the whole thing, or accept that mid-stream failures need a different UX (a "regenerate" button is lowkey the honest answer).

And retries aren't idempotent in the billing sense. If a request times out on your side but succeeded on theirs, you might pay twice. For most chat-style calls that's a rounding error. For a batch job doing a million calls, it's worth knowing.

## What I'd actually do

Wrap every LLM call in one shared function, not scattered per-call loops. Retry on 429, 5xx and network errors only. Use full jitter, honor `Retry-After`, cap at around 5 attempts, and add a retry budget the moment you have more than one worker. If your SDK already does most of this, and many do, check its defaults before layering your own on top, because retries stacked inside retries multiply fast (3 attempts times 3 attempts is 9, and nobody planned for 9).

I still haven't found a clean answer for retrying when the request has side effects through tool calls. If the model already triggered something before the failure, a retry might do it twice. For now I make the tools idempotent and move on.
