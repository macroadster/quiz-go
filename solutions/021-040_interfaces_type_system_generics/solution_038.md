# Problem 038: Stringer Interface and fmt.Println — Solution

## Answer

**Correct: B) {1 2} followed by (3, 4)**

The `fmt` package checks whether a value implements the `fmt.Stringer` interface (which requires a `String() string` method) when formatting values. The critical detail here is that `String()` is defined with a pointer receiver `*Point`, not a value receiver. This means only `*Point` satisfies `fmt.Stringer` — `Point` (the value type) does not. When `fmt.Println(p1)` is called with `p1` (a `Point` value), the `fmt` package wraps it in an `interface{}`. Since the value stored in the interface is `Point` (not `*Point`), and `Point` does not have a `String()` method in its method set, the `fmt` package falls back to its default struct formatting: `{1 2}`. When `fmt.Println(p2)` is called with `p2` (a `*Point`), the `*Point` type does satisfy `fmt.Stringer`, so the `fmt` package calls `p2.String()` which returns `"(3, 4)"`. This is a subtle real-world consequence of the pointer-vs-value receiver method set distinction.

## Common LLM Mistakes

1. **Predicting both use String():** LLMs often forget that the method set of `Point` does not include pointer-receiver methods. They predict `(1, 2)` for `p1`, incorrectly assuming `fmt` can take the address of the value inside the interface.
2. **Predicting neither uses String():** Some LLMs overcorrect and predict default formatting for both, printing `{1 2}` and `&{3 4}`. They miss that `*Point` does satisfy `fmt.Stringer`.
3. **Confusing direct method calls with interface method sets:** LLMs know that `p1.String()` works in normal code (Go auto-takes the address for direct calls on addressable variables). But inside `fmt.Println`, the value is boxed in an `interface{}` and is no longer addressable, so auto-addressing doesn't apply.

## Key Concepts

- `fmt.Println` checks for `fmt.Stringer` via interface type assertion on the boxed value
- Values inside interfaces are not addressable, so pointer-receiver methods cannot be called
- Method set of `T` excludes pointer-receiver methods; method set of `*T` includes both
