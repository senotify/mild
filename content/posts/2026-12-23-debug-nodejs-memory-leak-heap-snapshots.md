---
title: "How to Debug a Node.js Memory Leak with Heap Snapshots"
subtitle: "A practical walkthrough for finding what your Node.js process is hoarding, using the three-snapshot technique and Chrome DevTools."
tags: [nodejs, debugging, performance, backend]
---

Your Node.js service restarts every few days, and nobody remembers why. Someone added a restart policy in Docker once, the graph of memory usage now looks like a staircase to heaven, and everyone has silently agreed not to talk about it. Let's talk about it.

A memory leak in Node.js almost never means the garbage collector is broken. It means something still holds a reference to an object you're done with, so the GC politely leaves it alone. Your job is to find who's holding it. Heap snapshots are how you do that.

## First, make sure it's actually a leak

Memory going up isn't automatically a leak. V8 grows the heap lazily and collects when it feels like it, so a process can sit at 400 MB for hours and be perfectly fine. What you want to see is memory that keeps climbing *after* garbage collection has had its chance, under steady load.

A quick way to watch this without any tooling:

```js
setInterval(() => {
  const { heapUsed, rss } = process.memoryUsage();
  console.log(
    `heapUsed=${(heapUsed / 1024 / 1024).toFixed(1)}MB rss=${(rss / 1024 / 1024).toFixed(1)}MB`
  );
}, 10_000).unref();
```

If `heapUsed` keeps trending up across many GC cycles, that's your leak. If `rss` grows but `heapUsed` is flat, the leak is probably outside the JS heap: Buffers, native addons, that sort of thing. Different hunt, and honestly a more annoying one. This post is about the first case.

## Get a snapshot out of a running process

You have a few options. The one I reach for first is the `--heapsnapshot-signal` flag, because it needs zero code changes:

```bash
node --heapsnapshot-signal=SIGUSR2 server.js
# later, from another terminal
kill -USR2 <pid>
```

Each signal writes a `.heapsnapshot` file into the working directory. If you'd rather trigger it from code (say, behind an admin-only endpoint), the `v8` module does it:

```js
import v8 from 'node:v8';

const file = v8.writeHeapSnapshot();
console.log(`wrote ${file}`);
```

Two warnings before you do this in production. Taking a snapshot pauses the process while V8 walks the whole heap, and it can need a lot of extra memory to do it. On a 1.5 GB heap, that's a bad time to discover your container limit is 2 GB. I'd take snapshots from one instance that's been pulled out of the load balancer, or reproduce the leak in staging with a load script. And snapshots contain your actual data in memory, so tokens, user records, all of it. Don't attach them to a public ticket. Ask me how I know to say that, and I'll say "no comment."

## The three-snapshot technique

One snapshot tells you what's in memory. It doesn't tell you what's *growing*. For that you need to compare, and the classic way is three snapshots:

1. Start the app, warm it up with some traffic so caches, connection pools and lazy-loaded modules are in place. Take snapshot A.
2. Run a chunk of load, the thing you suspect leaks. Take snapshot B.
3. Run the same load again. Take snapshot C.

Why three and not two? Because between A and B, lots of legit stuff gets allocated: first-time initialization, JIT artifacts, caches filling up. Between B and C, only things that *keep* growing show up. Anything that appears in the B to C diff is a suspect, not a coincidence.

Open Chrome (or any Chromium browser), go to `chrome://inspect`, open DevTools, switch to the Memory tab and load the snapshots. Select snapshot C and change the view dropdown from "Summary" to "Objects allocated between Snapshot B and Snapshot C". Or just use the Comparison view against B.

## Reading the snapshot without crying

The Memory tab is dense and a bit hostile at first. Four things to know.

**Shallow size** is the memory the object itself uses. **Retained size** is how much memory would be freed if that object were deleted, meaning it counts everything only that object keeps alive. For leak hunting, sort by retained size. A tiny object can be holding a giant tree.

**Constructor names** group the objects. You'll see `(string)`, `(array)`, `(closure)`, `Object`, and then your own classes. If a class of yours shows thousands of new instances between B and C and you only expected a handful, bingo.

**The Retainers panel** at the bottom is the real prize. Click an object and it shows the chain of references keeping it alive, from the GC root down to it. Read it bottom to top. Somewhere in that chain is a thing that shouldn't be holding on, and it's usually obvious once you see it: a `Map` on a module, an array called `listeners`, a closure in a `setInterval`.

**Detached DOM nodes** will show up if you're doing SSR with something like jsdom. If you see them, someone forgot to clean up a window. Moving on.

## The usual suspects

After a few of these hunts, the culprits start to repeat. In my experience (backend services, queues, API clients), it's one of these.

An unbounded cache. Somebody wrote `const cache = new Map()` at module level, added entries on every request, and never evicted anything. It's a leak with a cute name. Fix: use an LRU with a max size, or a TTL, or both.

```ts
import { LRUCache } from 'lru-cache';

const userCache = new LRUCache<string, User>({
  max: 5_000,
  ttl: 1000 * 60 * 5,
});
```

Event listeners that never get removed. Every call to `emitter.on(...)` inside a request handler adds a listener that lives as long as the emitter does. Node even warns you about it ("MaxListenersExceededWarning: Possible EventEmitter memory leak detected"), and the standard reaction is to bump the limit, which is the engineering equivalent of putting tape over the check engine light. Use `once`, or call `off` in cleanup.

Closures capturing more than you meant. A callback that references one field of a huge request object can keep the entire object alive, because V8 may keep the whole scope around. When the retainer path shows a `(closure)` holding something large, look at what the function actually closes over and copy out only the bits you need.

Timers and intervals nobody cleared. A `setInterval` inside something that gets created per request is a tiny leak factory. Always keep the handle and clear it, or call `.unref()` at minimum so it doesn't also block shutdown.

Per-request state stored somewhere global. Request IDs in a `Map` that gets set on start and deleted on finish, except the finish path doesn't run when the client disconnects. Put the delete in a `finally`, and also think about what happens on aborted requests.

## Prove the fix

Don't just ship it and hope. Re-run the same three-snapshot experiment after your change. The B to C diff for the suspect constructor should be basically empty. Then let the thing run under load for a few hours and look at the `heapUsed` trend from the first snippet. A flat line with a little sawtooth from GC is what you want.

I also like adding a cheap guard: log a warning when `heapUsed` crosses some threshold, so the next leak announces itself before the pager does. Not a replacement for finding it, just a smoke detector.

## What I still don't have a clean answer for

Leaks in native memory. When `rss` climbs and the heap is flat, snapshots won't save you, and you're into `--trace-gc`, `heapdump` alternatives, maybe `jemalloc` profiling. I've never found a workflow there that I'd call pleasant. If you have one, I'd genuinely like to hear it.

For the JS-heap kind though, the habit is simple: warm up, snapshot, load, snapshot, load, snapshot, and read the retainers. It's lowkey one of the more satisfying debugging sessions, right up until you find the `Map` that's been there since 2021 with a comment that says `// TODO: clean this up`.
