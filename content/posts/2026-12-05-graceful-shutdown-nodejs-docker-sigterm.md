---
title: "How to Do Graceful Shutdown in Node.js on Docker (SIGTERM)"
subtitle: "Why your container gets killed mid-request on every deploy, and the small amount of code that makes shutdowns boring again."
tags: [nodejs, docker, devops, reliability, backend]
---

Every deploy, a handful of requests die with a connection reset. Nobody complains loudly, because it's "only" a few, and the client retries, probably. Then one day the dropped request is a payment callback and suddenly it's a very interesting Tuesday.

Graceful shutdown in Node.js on Docker is one of those things that feels optional until it isn't. The good news is the fix is maybe 40 lines. The bad news is there are about four separate ways to get it wrong, and I've personally enjoyed (ok, not enjoyed) most of them.

## What actually happens when Docker stops your container

`docker stop` (and Kubernetes, and most orchestrators, with small variations) sends SIGTERM to the main process in the container. Then it waits. Docker's default grace period is 10 seconds. If the process is still alive after that, it gets SIGKILL, which cannot be caught, handled, or negotiated with.

So the contract is: you get a polite knock, a short window, and then the door comes off the hinges. Your job is to use the window to finish in-flight work and close your connections properly.

By default a Node process with no signal handler exits on SIGTERM, which sounds fine. But "exits immediately" means every request in flight is dropped, every half-written batch stays half-written, and any message you pulled from a queue and hadn't acked goes back to the queue (or doesn't, depending on how brave your broker config is).

## Gotcha one: your app might never see the signal

This is the sneaky one. If your Dockerfile says:

```dockerfile
CMD ["npm", "start"]
```

then npm is PID 1, and your app is its child. npm does not reliably forward SIGTERM to the child. So Docker sends the signal, npm shrugs, ten seconds pass, SIGKILL. Your carefully written shutdown handler never ran, and you'll spend an hour wondering why. (This bug lives rent free in my head.)

Run node directly:

```dockerfile
CMD ["node", "dist/server.js"]
```

There's a second wrinkle. Whatever is PID 1 in a Linux container gets special treatment: the kernel doesn't apply default signal actions to it. For a Node process that means if you have no SIGTERM handler at all, the signal can just be ignored, which is the opposite of what you'd expect. So either install a handler (we're about to) or run with an init process. `docker run --init` adds a tiny one (tini), and it also reaps zombie processes, which is nice if you spawn children.

Shell-form `CMD node server.js` has the same forwarding problem as npm, since it wraps your command in `/bin/sh -c`. Use the exec (JSON array) form.

## The basic shape

Here's the skeleton I'd start from with a plain `http` server:

```typescript
import http from "node:http";

const server = http.createServer(handler);
server.listen(3000);

let shuttingDown = false;

async function shutdown(signal: string) {
  if (shuttingDown) return;
  shuttingDown = true;
  console.log(`received ${signal}, shutting down`);

  const forceExit = setTimeout(() => {
    console.error("shutdown timed out, exiting anyway");
    process.exit(1);
  }, 8000);
  forceExit.unref();

  try {
    await new Promise<void>((resolve, reject) => {
      server.close((err) => (err ? reject(err) : resolve()));
      server.closeIdleConnections();
    });
    await closeDependencies();
    process.exit(0);
  } catch (err) {
    console.error("error during shutdown", err);
    process.exit(1);
  }
}

process.on("SIGTERM", () => void shutdown("SIGTERM"));
process.on("SIGINT", () => void shutdown("SIGINT"));
```

A few things in there are doing real work.

The `shuttingDown` flag makes it idempotent. Orchestrators and impatient humans both send signals twice sometimes.

The force-exit timer is your own mini SIGKILL, set a bit below Docker's grace period, so you decide how ugly the exit is instead of Docker deciding for you. The `unref()` means the timer itself won't keep the process alive if everything finishes early.

And the order matters: stop taking new work first, drain what you have, then close the stuff that work depends on.

## Gotcha two: server.close() waits for keep-alive connections

`server.close()` stops accepting new connections and calls back once existing ones end. The catch: HTTP keep-alive connections sit idle but open, and they count. Behind a load balancer holding persistent connections to you, `close()` can just... hang until the force-exit timer fires.

That's why I call `server.closeIdleConnections()` right after `close()` (it exists since Node 18.2). It drops connections that aren't currently serving a request, while letting active ones finish. There's also `closeAllConnections()`, which is the hammer: it kills everything including in-flight requests. I'd keep that for the very last step of a timeout path, if at all.

Newer Node versions also changed `close()` to close idle connections itself, but I wouldn't rely on that without checking the version you actually run. Calling `closeIdleConnections()` explicitly is harmless and makes the intent obvious.

## Gotcha three: the load balancer doesn't know you're leaving

Here's a race that nobody warns you about. Your process gets SIGTERM and stops accepting connections. But the load balancer (or Kubernetes endpoints, or your reverse proxy) may keep sending traffic to you for a few more seconds, because removing you from rotation is happening in parallel, not before the signal. Those requests get connection refused.

The common fix is a short delay between "I got the signal" and "I stop listening". And if you have a readiness endpoint (see my post on liveness vs readiness), flip it to failing the moment shutdown starts:

```typescript
app.get("/ready", (_req, res) => {
  if (shuttingDown) return res.status(503).send("shutting down");
  res.send("ok");
});
```

Then wait a few seconds before calling `server.close()`, so the proxy has time to notice and stop routing to you. How many seconds? Honestly it depends on your health check interval and I don't have a universal number. Measure it. On Kubernetes people often use a `preStop` sleep for the same purpose.

## Gotcha four: the grace period is too short for your work

If a request can legitimately take 30 seconds, a 10 second Docker grace period is a trap. Bump it:

```yaml
services:
  api:
    image: my-api
    stop_grace_period: 30s
```

And keep your internal force-exit timer a bit under that number. Otherwise your own timeout is decorative.

Same thinking applies to background work. If you run Bull workers or Kafka consumers in the same process, shutdown also means: stop pulling new jobs, let the current one finish (or pause the consumer), then disconnect. Closing the Redis connection while a job is mid-flight is how you get the classic "job completed but never marked completed" ghost. For Bull that's `await queue.close()`, which waits for active jobs by default, and for a Kafka consumer it's calling `disconnect()` after your current batch commits its offsets.

## Test it, because it will lie to you

You can test all of this on your laptop in a minute. Start the container, fire a slow request, then stop it:

```bash
docker run -d --name api -p 3000:3000 my-api
curl localhost:3000/slow &
docker stop api
```

If `curl` gets its full response, you're good. Then check how long `docker stop` took. If it took exactly 10 seconds, your handler never ran (hello, npm start) and SIGKILL did the job. If it was instant and curl failed, you've got no handler or you're calling `process.exit` too early.

That last check, the stopwatch on `docker stop`, is the single most useful diagnostic I know for this whole topic.

## Where I'd leave it

I'm still not fully happy with how I handle workers that run very long jobs, where "finish the current one" might take longer than any sane grace period. Re-queueing with a checkpoint is the cleaner answer, but it's more design than a shutdown handler. For HTTP services though, the recipe is short: exec-form CMD, a SIGTERM handler, fail readiness first, drain with `closeIdleConnections()`, and a force-exit timer under your grace period. Do that, then time `docker stop`. If it's under a couple of seconds and nothing got dropped, go touch grass.
