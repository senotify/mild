---
title: "Go Error Wrapping: errors.Is vs errors.As Explained"
subtitle: "How %w, errors.Is and errors.As actually work, and the habits that keep your error handling from turning into string matching."
tags: [go, error-handling, backend, debugging]
---

For my first few months writing Go I handled errors the way a raccoon handles a trash can: grab whatever's there and hope. `if err != nil { return err }` everywhere, and then at the top level a log line that says `failed` and nothing else. Go error wrapping with `%w`, `errors.Is` and `errors.As` fixes most of that, but only if you know what each piece is for. Let me walk through how I think about them.

## The problem: errors that lose their identity

Say you have a billing service that looks up an invoice. The repository layer returns `sql.ErrNoRows` when there's nothing. The service layer wants to turn that into "invoice not found" so the HTTP handler can return a 404.

The tempting version looks like this:

```go
func (s *Service) GetInvoice(ctx context.Context, id string) (*Invoice, error) {
	inv, err := s.repo.FindInvoice(ctx, id)
	if err != nil {
		return nil, fmt.Errorf("get invoice %s: %v", id, err)
	}
	return inv, nil
}
```

See the `%v`? That formats the error into a string and throws away the original. The caller gets a message that reads fine in logs, but there's no way to ask "was this a no-rows error?" except `strings.Contains(err.Error(), "no rows")`. And yes, I've seen that in production code. It lives rent free in my head. Don't do it.

## %w keeps the chain

Swap one character:

```go
return nil, fmt.Errorf("get invoice %s: %w", id, err)
```

Now the returned error *wraps* the original. The message looks identical, but the error value has an `Unwrap` method that hands back the inner error. That's the whole trick. Errors become a linked list, and the standard library gives you two tools to walk it.

(Since Go 1.20 you can also put multiple `%w` verbs in one `fmt.Errorf`, and `errors.Join` exists for combining errors. I rarely need either, but it's nice to know they're there.)

## errors.Is: "is this particular error somewhere in the chain?"

`errors.Is(err, target)` walks the chain and compares each link against `target`. It's for sentinel values, the package-level `var ErrSomething = errors.New(...)` kind.

```go
var ErrInvoiceNotFound = errors.New("invoice not found")

func (r *Repo) FindInvoice(ctx context.Context, id string) (*Invoice, error) {
	var inv Invoice
	err := r.db.QueryRowContext(ctx, query, id).Scan(&inv.ID, &inv.Amount)
	if errors.Is(err, sql.ErrNoRows) {
		return nil, fmt.Errorf("invoice %s: %w", id, ErrInvoiceNotFound)
	}
	if err != nil {
		return nil, fmt.Errorf("query invoice %s: %w", id, err)
	}
	return &inv, nil
}
```

And in the handler, however many layers up:

```go
inv, err := svc.GetInvoice(ctx, id)
switch {
case errors.Is(err, ErrInvoiceNotFound):
	http.Error(w, "not found", http.StatusNotFound)
case err != nil:
	http.Error(w, "internal error", http.StatusInternalServerError)
default:
	json.NewEncoder(w).Encode(inv)
}
```

Notice we translated `sql.ErrNoRows` into our own `ErrInvoiceNotFound` at the repository boundary. I'd do that most of the time. If the handler checks for `sql.ErrNoRows`, your HTTP layer now knows you use `database/sql`, and the day someone swaps in pgx you get to touch every handler. Skill issue, but a very common one.

Also, if `err` is nil, `errors.Is` just returns false, so you don't need a nil guard first.

## errors.As: "give me the error of this type"

Sentinels are fine when the only thing you need to know is *which* error happened. Sometimes the error carries data. A validation failure that says which field. An upstream API error with a status code. That's where you define a type:

```go
type UpstreamError struct {
	Service string
	Status  int
}

func (e *UpstreamError) Error() string {
	return fmt.Sprintf("%s returned status %d", e.Service, e.Status)
}
```

And `errors.As` pulls it out of the chain:

```go
var upErr *UpstreamError
if errors.As(err, &upErr) {
	if upErr.Status == http.StatusTooManyRequests {
		// back off and retry
	}
}
```

Two gotchas here, and I've tripped on both.

First, the second argument must be a *pointer to* the type you're looking for. Here the error type is `*UpstreamError`, so you pass `**UpstreamError`, i.e. `&upErr` where `upErr` is a `*UpstreamError`. Get it wrong and `go vet` complains, and at runtime it can panic. Run vet. It catches this.

Second, pointer receivers versus value receivers matters. If `Error()` is defined on `*UpstreamError` and you return `&UpstreamError{...}`, you must look for `*UpstreamError`. Mix them and `errors.As` quietly returns false, which is a fun afternoon.

## When to use which

My rough rule: if the caller only branches on "what happened", use a sentinel and `errors.Is`. If the caller needs details out of the error, use a custom type and `errors.As`. I'd say 80% of my errors are sentinels or just wrapped context with no special identity at all, and that's fine. Not every error needs to be a public API.

Which brings up the part people forget: **a sentinel you export is a promise.** Once other packages call `errors.Is(err, mypkg.ErrInvoiceNotFound)`, you can't casually rename it or stop returning it. Wrapping with `%w` has the same effect, by the way. When you wrap `sql.ErrNoRows` with `%w`, you're telling callers they may depend on it. If you don't want that, use `%v` on purpose. That's the one legit use of `%v` for errors: deliberately hiding an implementation detail.

## Add context, not noise

One more habit. Each layer should add what *it* knows, not repeat what the layer below said:

```go
// meh
fmt.Errorf("failed to get invoice: %w", err)

// better
fmt.Errorf("get invoice %s for tenant %s: %w", id, tenantID, err)
```

The first one produces messages like `failed to get invoice: failed to query invoice: failed to scan: sql: no rows in result set`. It reads like a stuttering robot. Lead with the operation name, include the identifiers you'd want at 3am, skip "failed to", and let the chain read left to right like a call stack.

## Custom Is and Unwrap, briefly

You can implement `Is(target error) bool` on your own error type if you want custom matching, say, treating any `UpstreamError` with status 404 as equal to `ErrInvoiceNotFound`. I've almost never needed it. Likewise, if your custom error type wraps another one, give it an `Unwrap() error` method or the chain breaks at your type and everything below becomes invisible to `errors.Is`.

```go
func (e *UpstreamError) Unwrap() error { return e.Cause }
```

(That assumes you added a `Cause error` field. Pretty common for upstream wrappers.)

## Where I land

Wrap with `%w` by default. Translate low-level sentinels into your own at package boundaries. Use `errors.Is` for "which one", `errors.As` for "give me the details". And grep your codebase for `err.Error()` inside a `strings.Contains`. If you find one, that's your next small PR.

I still don't have a settled opinion on how many sentinels is too many in a big service. At some point the error list starts looking like an enum nobody maintains. If you've got a clean convention for that, I'd honestly like to hear it.
