---
title: "How to Use AsyncLocalStorage for Request Context in Node.js"
subtitle: "Stop threading a requestId through fifteen function signatures. AsyncLocalStorage gives every log line its request ID, and it's less magic than it sounds."
tags: [nodejs, backend, logging, typescript]
---
At some point every Node.js service grows a function that looks like `getInvoice(db, logger, requestId, userId, invoiceId)`. Then someone adds `tenantId`. Then a trace ID. By Friday you've got a function with seven parameters and four of them are just passing through like tourists.

AsyncLocalStorage (from `node:async_hooks`) is the fix. It lets you stash a little object at the start of a request and read it from anywhere downstream, no matter how many awaits, timers or promise chains sit in between. If you've used thread-local storage in Java or PHP, it's the same idea, adapted for a single-threaded event loop where "the current request" isn't tied to a thread at all.

## The problem it solves

A global variable like `currentRequestId` is a bug factory. Two requests are in flight at the same time, one awaits a database call, the other runs, overwrites the global, and now request A is logging with request B's ID. Fun at 3am, ngl. Not fun for the person grepping logs.

What you actually want is a value that follows the logical flow of one request across async boundaries. That's what AsyncLocalStorage does. Node tracks which async "context" each callback or promise continuation belongs to, and `als.getStore()` returns the store of whichever context you're currently in.

## The minimal version

Here's a small context module. I'd keep this in its own file so everything imports the same instance.

```typescript
// context.ts
import { AsyncLocalStorage } from "node:async_hooks";

export interface RequestContext {
  requestId: string;
  userId?: string;
}

export const requestContext = new AsyncLocalStorage<RequestContext>();

export function getContext(): RequestContext | undefined {
  return requestContext.getStore();
}
```

And a middleware that opens the context. With Express it looks like this:

```typescript
// middleware.ts
import { randomUUID } from "node:crypto";
import type { Request, Response, NextFunction } from "express";
import { requestContext } from "./context";

export function contextMiddleware(req: Request, res: Response, next: NextFunction) {
  const requestId = req.header("x-request-id") ?? randomUUID();
  res.setHeader("x-request-id", requestId);

  requestContext.run({ requestId }, () => next());
}
```

The key line is `requestContext.run(store, callback)`. Everything that happens inside that callback, including async work started from it, sees the same store. `next()` kicks off the rest of your handler chain, so the whole request lives inside.

## Making your logger use it

This is where it pays off. Wrap your logger so it reads the context on every call:

```typescript
// logger.ts
import pino from "pino";
import { getContext } from "./context";

export const logger = pino({
  mixin() {
    const ctx = getContext();
    return ctx ? { requestId: ctx.requestId, userId: ctx.userId } : {};
  },
});
```

Pino's `mixin` function runs on each log call and merges its return value into the line. Now any `logger.info("charging card")` anywhere in your codebase, even in a helper five layers deep that has never heard of an HTTP request, comes out with the right `requestId`. No parameter passing. The function signature goes back to `getInvoice(invoiceId)`, which is how it was before the tourists arrived.

If you use a different logger, the idea is the same: find the hook that runs per log call (a child logger factory, a formatter, whatever) and read `getStore()` there.

## Setting values later in the request

The store is just an object, and `run` hands you the same reference everywhere, so you can mutate it. Say you only know the user after auth runs:

```typescript
export function authMiddleware(req: Request, _res: Response, next: NextFunction) {
  const user = verifyToken(req.header("authorization"));
  const ctx = getContext();
  if (ctx) ctx.userId = user.id;
  next();
}
```

Mutating shared state sounds scary, but this object belongs to exactly one request, so it's fine. I'd still keep it small. It's a context bag, not a place to smuggle your database connection through (please don't).

## Background jobs and queues

HTTP is the easy case because the framework gives you one clear entry point. Queue workers need you to open the context yourself. With something like Bull or a Kafka consumer, wrap the job handler:

```typescript
async function handleJob(job: { id: string; data: unknown }) {
  await requestContext.run({ requestId: `job-${job.id}` }, async () => {
    await processJob(job.data);
  });
}
```

If a request enqueues a job, put the original `requestId` in the job payload and restore it on the worker side. Then you can follow one user action from the API log through the queue into the worker with a single grep. I've found this is the part that makes people actually trust the thing, because suddenly the logs tell a story.

## Where it breaks

AsyncLocalStorage is good, not magic. A few ways it'll bite you:

**Context gets lost with some callback-style libraries.** Code that queues a callback in its own internal pool and fires it later, outside the original async chain, can drop the context. Older database drivers and some event-emitter patterns are the usual suspects. The fix is `AsyncResource.bind()` or wrapping the callback with `AsyncLocalStorage.bind()` (available in recent Node versions, check yours). Promise-based, modern libraries mostly just work.

**Event emitters keep the context of whoever registered the listener, not whoever emitted.** Sometimes that's what you want and sometimes it's a very confusing afternoon. If a listener registered once at startup handles events from many requests, it will see the startup context (probably `undefined`), not the request that fired the event. Pass what you need in the event payload.

**Connection pools can leak weirdness.** If a pooled connection is created lazily during request A, callbacks tied to that connection might carry A's context for a while. Usually harmless for logging, but don't make business decisions based on it. Skill issue to rely on it, honestly.

**`getStore()` returns `undefined` outside a `run`.** Startup code, scripts, tests. Handle that. My logger above does with the ternary, and in tests I'd just wrap the code under test in `requestContext.run({ requestId: "test" }, ...)`.

## What about performance?

There's some overhead, since Node has to track async contexts. In recent Node versions this has gotten a lot cheaper, and for a typical API where you're waiting on Postgres and Redis most of the time, I wouldn't lose sleep over it. If you're running something extremely hot, benchmark it with your own workload rather than trusting a blog post (including this one). I haven't measured it on anything I'd call a hot path, so take my shrug accordingly.

## What I'd put in the context

Request ID, user ID, tenant ID if you're multi-tenant, maybe a trace ID if you do distributed tracing. That's about it. The moment it becomes a dumping ground for "stuff that's annoying to pass around", you've rebuilt global state with extra steps, and the next person debugging it will have strong feelings about you.

If you do one thing today: add the middleware and the logger mixin, deploy, and look at your logs tomorrow. Being able to filter by one request ID instead of squinting at timestamps is a small thing that feels like cheating.
