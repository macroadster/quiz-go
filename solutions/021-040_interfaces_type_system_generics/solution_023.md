# Problem 023: Type Assertion Panic vs Comma-Ok — Solution

## Answer

**Correct: C) Runtime panic: interface conversion: interface {} is string, not int**

Per the Go specification, a type assertion `x.(T)` used in a single-value assignment context will panic at runtime if the dynamic type of the interface value `x` is not identical to `T`. Here, `i` holds a `string` value `"hello"`, and the assertion `i.(int)` attempts to extract an `int`. Since the dynamic type is `string`, not `int`, the runtime panics with the message "interface conversion: interface {} is string, not int". To avoid this panic, Go provides the comma-ok form: `n, ok := i.(int)`, which sets `ok` to `false` and `n` to the zero value of `int` (0) without panicking. The single-value form is designed for cases where the programmer is certain of the dynamic type and wants a hard failure on mismatch.

## Common LLM Mistakes

1. **Predicting a compilation error:** LLMs sometimes believe that the compiler can statically detect the type mismatch between the stored `string` and the asserted `int`. However, type assertions are inherently a runtime mechanism — the compiler only checks that `T` is a valid type and that `x` is an interface, not whether the assertion will succeed.
2. **Assuming the zero value is returned:** LLMs familiar with the comma-ok pattern sometimes assume the single-value form also gracefully returns a zero value. They fail to distinguish between `n := i.(int)` (panics) and `n, ok := i.(int)` (returns zero + false).
3. **Confusing type assertion with type conversion:** LLMs may confuse `i.(int)` with `int(i)`, thinking a conversion is attempted. Type assertions and type conversions are fundamentally different operations in Go.

## Key Concepts

- Single-value type assertions panic on failure
- Comma-ok type assertions return zero value and false on failure
- Type assertions are runtime checks, not compile-time checks
