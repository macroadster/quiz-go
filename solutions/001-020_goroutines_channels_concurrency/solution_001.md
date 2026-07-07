# Problem 001: The Loop Variable Trap — Solution

## Answer

**Correct: C)**

In Go 1.21 and earlier, the loop variable `v` in a `for...range` loop is a single variable that is reused across all iterations. Each goroutine's closure captures a reference to that same variable, not a copy of its value at the time of iteration. By the time the goroutines actually execute (after the loop completes), `v` holds the last value assigned to it, which is `3`. Therefore, all three goroutines print `3`. The fix (pre-Go 1.22) is to either pass `v` as a parameter to the goroutine function or shadow `v` with `v := v` inside the loop body. Starting in Go 1.22, the language specification was changed so that each iteration creates a new variable, making option B correct for 1.22+, but the question explicitly states Go 1.21 or earlier.

## Common LLM Mistakes

1. **Assuming per-iteration scoping:** LLMs trained on Go 1.22+ behavior often assume each loop iteration creates a fresh variable, leading them to predict each value is printed once. The question explicitly specifies pre-1.22 behavior.
2. **Predicting ordered output:** Even if the closure bug didn't exist, goroutines run concurrently and there is no guarantee of ordering, making option A wrong regardless.
3. **Confusing value parameters with closures:** LLMs sometimes fail to distinguish between capturing a variable by reference (closure) and passing a copy by value (function parameter), incorrectly predicting that the variable is copied.

## Key Concepts

- In Go <1.22, `for` loop variables have function scope, not per-iteration scope
- Goroutine closures capture variables by reference, not by value
- `go func(v int) { ... }(v)` copies the current value; `go func() { ...v... }()` captures the variable
