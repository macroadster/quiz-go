# Problem 081: Defer Argument Evaluation at Call Time — Solution

## Answer

**Correct: B)**

The output is `main: 42` then `defer2: 42` then `defer1: 0`. Per the Go specification, "each time a defer statement executes, the function value and parameters to the call are evaluated as usual and saved anew." For `defer fmt.Println("defer1:", x)`, the value of `x` is evaluated immediately at the point of the defer statement, when `x` is still `0`. This evaluated value `0` is captured and used when the deferred call finally executes. In contrast, `defer func() { fmt.Println("defer2:", x) }()` defers an anonymous closure that takes no arguments—`x` is not an argument but a captured variable accessed by reference through the closure. When this closure executes after `x` has been set to `42`, it reads the current value `42`. Deferred functions execute in LIFO order, so `defer2` runs before `defer1`.

## Common LLM Mistakes

1. **Treating closures and arguments identically:** LLMs often fail to distinguish that `defer f(x)` evaluates `x` immediately as an argument, while `defer func() { use(x) }()` captures `x` by reference through a closure. This is the single most important defer rule in Go.
2. **Ignoring LIFO order:** Some models output `defer1` before `defer2`, forgetting that deferred calls execute in last-in-first-out order, so the second defer runs first.
3. **Assuming all defers see final values:** LLMs may assume both deferred prints show `42`, failing to apply the specification rule that defer arguments are evaluated when the defer statement itself executes.

## Key Concepts

- Defer arguments are evaluated immediately at the defer statement
- Closures capture variables by reference, not by value
- Deferred functions execute in LIFO (last-in-first-out) order
