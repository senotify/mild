---
title: "How to Limit Concurrency in Go with errgroup"
subtitle: "Fan out work across goroutines without melting your database, and still get the first error back."
tags: [go, concurrency, backend, reliability]
---

Every Go developer eventually writes `for _, item := range items { go process(item) }` and feels like a genius. Then the list has 40,000 items, the database connection pool gives up, and your pager starts a new career as an alarm clock. This post is about how to limit concurrency in Go with `errgroup`, which is the tool I reach for most of the time now.

## The naive fan-out and why it hurts

Goroutines are cheap. That's the whole trap. Spawning 40,000 of them is totally fine for the Go runtime, ngl. The problem is whatever those goroutines talk to. Postgres has a connection limit. The third-party API has a rate limit. Your own service has a memory limit, and 40,000 in-flight HTTP response bodies add up faster than you'd think.

I've seen this shape in billing-style batch jobs a lot: "for each account, call the downstream service". It works fine in staging with 50 accounts. Production has other plans.

So the real question isn't "how do I run things in parallel", it's "how do I run things in parallel, but only N at a time, and stop politely if one fails".

## errgroup in thirty seconds

`golang.org/x/sync/errgroup` gives you a `Group` that waits for a set of goroutines and remembers the first non-nil error. The version with a context is the one you want:

```go
package main

import (
	"context"
	"fmt"

	"golang.org/x/sync/errgroup"
)

func main() {
	g, ctx := errgroup.WithContext(context.Background())

	for i := 0; i < 5; i++ {
		g.Go(func() error {
			select {
			case <-ctx.Done():
				return ctx.Err()
			default:
			}
			fmt.Println("working on", i)
			return nil
		})
	}

	if err := g.Wait(); err != nil {
		fmt.Println("failed:", err)
	}
}
```

When any function returns an error, the derived `ctx` is cancelled. Everyone else can notice and bail out. `Wait` blocks until all goroutines return, then hands you the first error.

(Quick note: the loop variable `i` is per-iteration since Go 1.22, so the closure above is safe. On older versions you'd need `i := i` first, and yes, that bug has lived rent free in many heads.)

## SetLimit is the part people miss

Here's the bit that surprised me when I first found it. `errgroup` has `SetLimit`, and it does exactly what the name says:

```go
func processAll(ctx context.Context, ids []string) error {
	g, ctx := errgroup.WithContext(ctx)
	g.SetLimit(8)

	for _, id := range ids {
		g.Go(func() error {
			return processOne(ctx, id)
		})
	}
	return g.Wait()
}
```

With the limit set, `g.Go` blocks when 8 goroutines are already running, until one finishes. That's it. No semaphore channel, no worker pool struct, no `sync.WaitGroup` you forgot to `Done()`.

Two things to know. First, `g.Go` blocking means your loop is the thing being throttled, which is usually what you want, because it also stops you from queuing up work faster than you can do it. Second, call `SetLimit` before you start any goroutines. Changing it while goroutines are active panics.

## Picking the number

Honestly, I don't have a formula. Some rough thinking.

If the work is CPU-bound, `runtime.NumCPU()` is a sane start. If it's I/O-bound against your own Postgres, stay comfortably under your pool size, and remember other requests are sharing that pool. If it's a third-party API, use whatever their rate limit says, then go lower, because their documented limit and their actual limit are sometimes distant cousins.

I'd start low, like 4 or 8, measure, and go up only when something tells me to. Raising it is a one-character change. Explaining an outage is a longer meeting.

## What happens when one task fails

This is where `WithContext` earns its keep. Say item 3 returns an error. The group's context is cancelled, and any `processOne` that respects `ctx` (an HTTP call with `http.NewRequestWithContext`, a `db.QueryContext`) aborts early. Your loop still keeps calling `g.Go` for the remaining items though, so you probably want to check the context in the loop too:

```go
for _, id := range ids {
	if ctx.Err() != nil {
		break
	}
	g.Go(func() error {
		return processOne(ctx, id)
	})
}
return g.Wait()
```

Without that check, the loop keeps scheduling tasks that immediately fail with `context canceled`. Harmless, but noisy, and it's the kind of log spam that makes people stop reading logs.

Also: you only get the first error. If you need every failure (say, a report of which accounts failed), `errgroup` alone isn't the right shape. Collect results yourself.

## Collecting results without a data race

You'll want output eventually. The simplest safe pattern is to write into a pre-sized slice by index, since each goroutine touches its own slot:

```go
func fetchAll(ctx context.Context, ids []string) ([]Result, error) {
	results := make([]Result, len(ids))
	g, ctx := errgroup.WithContext(ctx)
	g.SetLimit(8)

	for i, id := range ids {
		g.Go(func() error {
			r, err := fetchOne(ctx, id)
			if err != nil {
				return fmt.Errorf("fetch %s: %w", id, err)
			}
			results[i] = r
			return nil
		})
	}

	if err := g.Wait(); err != nil {
		return nil, err
	}
	return results, nil
}
```

No mutex needed, and the output order matches the input order, which makes downstream code way less annoying. If you'd rather push into a map or append to a slice, guard it with a `sync.Mutex`. Appending from multiple goroutines without one is a skill issue that the race detector will happily point out. Run your tests with `-race`. Seriously.

## When one bad item shouldn't kill the batch

Sometimes you want to keep going. In a billing run, one malformed account shouldn't stop the other 39,999. In that case, don't return the error from the goroutine. Record it and return `nil`:

```go
var mu sync.Mutex
var failed []string

g.Go(func() error {
	if err := processOne(ctx, id); err != nil {
		mu.Lock()
		failed = append(failed, id)
		mu.Unlock()
	}
	return nil
})
```

Then decide after `Wait` what to do with `failed`. Retry queue, alert, whatever. Returning an error from an errgroup goroutine means "abort the whole thing", so only do it when you mean it.

## Panics are not handled for you

One more gotcha. If a goroutine started with `g.Go` panics, `errgroup` does not recover it. The whole process goes down. If the work you're calling can panic (parsing weird input, a library with opinions), wrap it:

```go
g.Go(func() (err error) {
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("panic processing %s: %v", id, r)
		}
	}()
	return processOne(ctx, id)
})
```

I wouldn't add this everywhere by default. It can hide real bugs. But for a batch job where one weird record shouldn't take down the worker, it's reasonable.

## When errgroup isn't enough

If you need a long-lived pool consuming from a queue, with backpressure and retries, that's a different shape, and you're probably better off with a channel-fed worker pool or an actual job queue. `errgroup` is for "I have a finite chunk of work, do it N at a time, tell me if it broke".

I still go back and forth on whether the limit should be a function argument everywhere instead of a magic number in the body. Probably yes. In practice it ends up as a constant at the top of the file with a comment nobody updates.

The takeaway: if you see `go` inside a `for` loop over user-controlled data, replace it with `errgroup.WithContext`, call `SetLimit`, and check `ctx.Err()` in the loop. A few lines, and your database will thank you.
