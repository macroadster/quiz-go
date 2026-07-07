# Problem 027: Error Interface Custom Implementation — Solution

## Answer

**Correct: A) name: required followed by name**

The built-in `error` interface in Go is simply defined as `type error interface { Error() string }`. The `ValidationError` struct has a value-receiver method `Error() string`, which means both `ValidationError` and `*ValidationError` satisfy the `error` interface. When `validate("")` is called, it returns a `ValidationError` value (not a pointer) wrapped in the `error` interface. The `err != nil` check passes because the interface holds a concrete type and value (it is not a nil interface). `fmt.Println(err)` invokes the `Error()` method via the `fmt.Stringer`-like mechanism (actually the `error` interface check in the `fmt` package), printing "name: required". The subsequent type assertion `err.(ValidationError)` succeeds because the dynamic type stored in the interface is indeed `ValidationError` (not `*ValidationError`), so `ok` is `true` and `ve.Field` prints "name".

## Common LLM Mistakes

1. **Thinking error requires pointer receiver:** LLMs sometimes assume that `error` implementations must use pointer receivers, predicting a compilation error. Both value and pointer receivers work; the choice affects only which types satisfy the interface.
2. **Confusing value vs pointer in type assertion:** LLMs may predict the type assertion fails because they expect `*ValidationError` in the interface. Since `validate` returns `ValidationError{}` (a value, not `&ValidationError{}`), the dynamic type is `ValidationError`, and the assertion to `ValidationError` (not `*ValidationError`) succeeds.
3. **Predicting panic from type assertion:** LLMs that focus on the panic behavior of type assertions may forget that the comma-ok form is used here, which never panics — it simply returns `false` for `ok` on mismatch.

## Key Concepts

- `error` is an ordinary interface: `type error interface { Error() string }`
- Value-receiver methods are in the method set of both `T` and `*T`
- The comma-ok type assertion form never panics
