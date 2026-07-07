# Problem 048: Atomic Load/Store vs Mutex for Single Values — Solution

## Answer

**Correct: A)**

If the second goroutine observes `y == 1`, it is guaranteed to print `x = 1`. Since Go 1.19, the Go memory model formally specifies that all `sync/atomic` operations behave as though they are sequentially consistent. This means atomic operations establish happens-before relationships: if an `atomic.Store` to variable A occurs before an `atomic.Store` to variable B in program order within the same goroutine, and another goroutine's `atomic.Load` of B observes the stored value, then that goroutine is also guaranteed to observe the value stored to A. Specifically, the sequentially consistent ordering means: `atomic.StoreInt64(&x, 1)` happens-before `atomic.StoreInt64(&y, 1)` (program order), and the `atomic.Load` of `y` that reads `1` is synchronized-after the `Store` that wrote `1`. By transitivity, the `Store` to `x` happens-before the `Load` of `x`, guaranteeing it reads `1`.

## Common LLM Mistakes

1. **Claiming atomics don't order across variables:** LLMs often state that atomic operations only protect the specific variable being accessed and provide no ordering between operations on different variables. This was arguably ambiguous before Go 1.19, but the updated memory model explicitly specifies sequential consistency for all `sync/atomic` operations, providing full cross-variable ordering.
2. **Confusing Go atomics with C++ relaxed atomics:** LLMs trained on C/C++ concepts may apply the relaxed memory ordering model, where atomics can have various ordering constraints (relaxed, acquire, release, seq_cst). Go's `sync/atomic` package only provides sequentially consistent operations — there are no relaxed atomics in Go.
3. **Suggesting both 0 and 1 are possible:** LLMs may hedge and say both values are possible "depending on CPU architecture." Go's memory model is architecture-independent — the guarantees hold on all platforms Go supports.

## Key Concepts

- Go 1.19+ specifies that `sync/atomic` operations are sequentially consistent
- Atomic operations establish happens-before relationships across all variables
- Go does not expose relaxed atomic orderings — all atomics are fully ordered
