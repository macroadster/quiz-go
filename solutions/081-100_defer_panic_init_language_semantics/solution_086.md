# Problem 086: Panic with Runtime Error vs Explicit Panic — Solution

## Answer

**Correct: B)**

The output is `error panic`. When accessing `s[0]` on a nil slice, Go triggers a runtime panic with a value of type `runtime.Error`, which implements the `error` interface. Specifically, the panic value is a `runtime.boundsError` (an unexported type) that satisfies both the `runtime.Error` interface and the `error` interface. In the type switch, `case error` matches because `runtime.Error` embeds the `error` interface. The `case string` does not match—only explicit `panic("some string")` calls produce string-typed panic values. This distinction is important: runtime panics (index out of bounds, nil pointer dereference, division by zero) always produce values implementing `runtime.Error` (and therefore `error`), while `panic()` with a string literal produces a plain `string`.

## Common LLM Mistakes

1. **Choosing "string panic":** LLMs often conflate all panic values as strings because panic messages are frequently displayed as strings. Runtime panics produce structured error types, not raw strings.
2. **Choosing "other panic":** Some models don't know that `runtime.Error` satisfies the `error` interface, thinking runtime panics use some other type that wouldn't match any case.
3. **Thinking the program crashes:** Models may believe that because the panic occurs outside the deferred function, the defer/recover mechanism doesn't apply. Deferred functions always run during a panic, and `recover()` works for both runtime and explicit panics.

## Key Concepts

- Runtime panics (out of bounds, nil deref) produce values implementing `runtime.Error`, which extends `error`
- Explicit `panic("string")` produces a `string`-typed panic value
- Type switches on `recover()` can distinguish runtime errors from explicit panics
