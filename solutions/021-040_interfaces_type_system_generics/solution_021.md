# Problem 021: Nil Interface vs Nil Concrete Value — Solution

## Answer

**Correct: B) not nil**

When `getError()` returns the nil `*MyError` pointer, it is implicitly wrapped into an `error` interface value. An interface value in Go is internally represented as a pair of `(type, value)`. In this case, the returned interface holds `(*MyError, nil)` — the type descriptor is non-nil (it points to `*MyError`), even though the concrete value is nil. When Go compares an interface value to `nil`, it checks whether *both* the type and value fields are nil. Since the type field is `*MyError` (not nil), the comparison `err == nil` evaluates to `false`, and the program prints "not nil". This is one of the most infamous Go gotchas and is explicitly addressed in the Go FAQ. The correct pattern is to return `nil` directly (as a bare `error` return) rather than returning a typed nil pointer.

## Common LLM Mistakes

1. **Conflating nil pointer with nil interface:** LLMs frequently reason that since `p` is nil, returning `p` as an `error` must produce a nil interface. They fail to account for the fact that interface boxing preserves type information, creating a non-nil interface with a nil underlying value.
2. **Assuming Go does implicit nil-unwrapping:** Some LLMs assume that Go automatically "sees through" the interface wrapper and detects that the underlying pointer is nil, similar to how some languages handle optional/nullable types. Go does not do this.
3. **Predicting a nil pointer dereference panic:** LLMs sometimes reason that because the underlying `*MyError` is nil, accessing it through the interface will cause a panic. However, the code never calls any method on `err` — it only compares it to `nil`, which is a safe operation on any interface value.

## Key Concepts

- Interface values are `(type, value)` pairs; both must be nil for `== nil` to be true
- Returning a typed nil pointer as an interface creates a non-nil interface
- The Go FAQ explicitly warns about this nil interface pitfall
