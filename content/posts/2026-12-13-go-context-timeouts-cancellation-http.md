---
title: "How to Use context.Context for Timeouts in Go HTTP Services"
subtitle: "Where to set deadlines, how cancellation actually propagates, and the three spots where people quietly throw their context away."
tags: [go, backend, concurrency, reliability]
---

Every Go service I've looked at has a `context.Context` threaded through it like a game of telephone. Somewhere around the third function, someone passes `context.Background()` "just for now", and that "now" is still in production two years later. This post is about using `context.Context` for timeouts in Go HTTP services so that a slow dependency doesn't quietly eat every goroutine you own.

Short version: a context is a deadline plus a cancel button that travels down your call stack. If you drop it, the deadline and the button both vanish, and your handler keeps working for a client that left ten seconds ago. Rude, honestly.

## What a context actually does

It does three things. It carries a deadline, it carries a cancellation signal, and it carries a few request-scoped values (please don't abuse that one). The first two are the interesting part.

```go
ctx, cancel := context.WithTimeout(parent, 2*time.Second)
defer cancel()

select {
case <-ctx.Done():
    return ctx.Err() // context.DeadlineExceeded or context.Canceled
case res := <-work:
    return res
}
```

Two things to notice. `cancel` must always be called, even if the timeout fires on its own, because it releases the timer and the child bookkeeping. `go vet` will yell at you if you forget, and it's right. And `ctx.Err()` tells you *why* you stopped: `context.DeadlineExceeded` means the clock ran out, `context.Canceled` means someone pulled the plug (usually the client disconnecting).

## Start from the request, not from Background

In an `net/http` handler, `r.Context()` is already cancelled when the client goes away or the server shuts the connection. So that's your parent. Always.

```go
func (s *Server) getInvoice(w http.ResponseWriter, r *http.Request) {
    ctx, cancel := context.WithTimeout(r.Context(), 3*time.Second)
    defer cancel()

    inv, err := s.store.FindInvoice(ctx, r.PathValue("id"))
    if err != nil {
        switch {
        case errors.Is(err, context.DeadlineExceeded):
            http.Error(w, "upstream too slow", http.StatusGatewayTimeout)
        case errors.Is(err, context.Canceled):
            return // client is gone, nobody to talk to
        default:
            http.Error(w, "internal error", http.StatusInternalServerError)
        }
        return
    }
    json.NewEncoder(w).Encode(inv)
}
```

That `Canceled` branch matters more than it looks. If the client hung up, writing a 500 into the void just pollutes your error rate. I've watched dashboards light up red because a mobile client went into a tunnel. Skill issue on our side, not theirs.

(`r.PathValue` needs Go 1.22 or newer, in case you're on something older and wondering why it doesn't compile.)

## The timeout budget idea

Here's where it gets fun. Say your handler has a 3 second budget and calls the database, then an external billing API. If you give each call its own fresh 3 second timeout, your worst case is 6 seconds, and the client gave up at 3. Deadlines nest on purpose: a child context can only be *shorter* than its parent, never longer.

```go
ctx, cancel := context.WithTimeout(r.Context(), 3*time.Second)
defer cancel()

inv, err := s.store.FindInvoice(ctx, id) // uses whatever time is left

billCtx, billCancel := context.WithTimeout(ctx, 1*time.Second)
defer billCancel()
rate, err := s.billing.GetRate(billCtx, inv.CustomerID)
```

The billing call gets at most one second, but if the database ate 2.5 seconds, it only gets 0.5. The parent's deadline wins. I'd probably set one overall deadline per request and then a tighter one only for the flaky dependency, instead of sprinkling timeouts everywhere and hoping the math works out. Your mileage may vary, but "one budget, a few tighter sub-budgets" has held up for me.

## The three places contexts get dropped

**1. The HTTP client call.** `http.Get(url)` has no context and, by default, no timeout. It will wait. Forever, in theory. Use the request form:

```go
req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
if err != nil {
    return err
}
resp, err := s.client.Do(req)
```

And set a sane `Timeout` on the `http.Client` itself as a backstop, for the code paths where somebody forgets.

**2. The database call.** `db.Query` and friends have `...Context` variants: `QueryContext`, `ExecContext`, `QueryRowContext`. The non-context ones ignore your deadline entirely. With `database/sql` and most drivers, cancelling the context also tells the driver to abort the query, which is the whole point. I grep for `db.Query(` and `db.Exec(` in review now, the way some people grep for `TODO`.

**3. The goroutine you spawned.** This one bites hardest.

```go
go func() {
    s.audit.Record(r.Context(), evt) // request ctx dies when the handler returns
}()
```

The handler returns, the request context is cancelled, and your audit write gets cancelled mid-flight. Fire and forget with a request context is basically forget. If the work really must outlive the request, detach it on purpose. Go 1.21 added `context.WithoutCancel`, which keeps the values but drops the cancellation:

```go
detached := context.WithoutCancel(r.Context())
go func() {
    ctx, cancel := context.WithTimeout(detached, 5*time.Second)
    defer cancel()
    s.audit.Record(ctx, evt)
}()
```

Notice it still gets its own timeout. A detached goroutine with no deadline is how you get a leak with extra steps.

## Cancellation only works if code listens

This is the part people get wrong in their first week. Cancelling a context doesn't kill anything. It flips a channel. Your code has to look at it.

```go
func process(ctx context.Context, items []Item) error {
    for _, it := range items {
        if err := ctx.Err(); err != nil {
            return err
        }
        if err := handle(ctx, it); err != nil {
            return err
        }
    }
    return nil
}
```

A tight CPU loop that never checks `ctx.Err()` and never selects on `ctx.Done()` will happily run to the end after the deadline passed. Anything that blocks (channel send, channel receive, `time.Sleep`) should be a `select` against `ctx.Done()` instead. `time.Sleep(5 * time.Second)` inside a retry loop is a classic: swap it for

```go
select {
case <-time.After(5 * time.Second):
case <-ctx.Done():
    return ctx.Err()
}
```

and your shutdown goes from "wait for the longest sleep" to instant.

## Don't put context in a struct

The Go docs say to pass it as the first parameter, named `ctx`, and not to store it in a struct. I used to think that was style-police stuff. Then I debugged a struct that captured a request context at construction time and reused it across requests, so every call after the first was born already cancelled. The vibes were very off. A context belongs to one operation. If the thing you're building outlives an operation, take the context per method call.

## What I'd do on Monday

Grep your handlers for `context.Background()`, `context.TODO()`, `http.Get(`, `db.Query(` and `db.Exec(`. Each hit is either a legitimate root (a `main` function, a background worker) or a context you dropped on the floor. Fix the second kind, give each request one deadline, and let it flow down.

I still don't have a clean answer for how to pick the budget number itself. I usually start with the p99 of the slowest dependency, add some headroom, and adjust after seeing real traffic. It's a guess that gets less wrong with data.
