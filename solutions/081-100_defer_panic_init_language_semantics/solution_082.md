# Problem 082: Defer LIFO Order — Solution

## Answer

**Correct: B)**

The output is `!3210`. The `fmt.Print("!")` in `main` executes first since it is not deferred. Then, as the function returns, the deferred calls execute in last-in-first-out (LIFO) order. The loop `for i := 0; i < 4; i++` registers four deferred calls: `fmt.Print(0)`, `fmt.Print(1)`, `fmt.Print(2)`, `fmt.Print(3)`. Since defer arguments are evaluated at the time of the defer statement, each call captures the value of `i` at that iteration. In LIFO order, `fmt.Print(3)` runs first, then `fmt.Print(2)`, then `fmt.Print(1)`, then `fmt.Print(0)`, producing `3210` after the `!`.

## Common LLM Mistakes

1. **Reversing the main-vs-defer order:** Some models print deferred output before the non-deferred `!`, producing `3210!` or `0123!`. Non-deferred statements always execute before deferred ones run at function exit.
2. **Assuming FIFO order for defers:** LLMs sometimes produce `!0123`, treating deferred calls as a queue instead of a stack. The Go spec explicitly states LIFO order.
3. **Confusing argument evaluation with closure capture:** Some models think the loop variable `i` will be `4` (its final value) for all deferred calls. Since `i` is passed as an argument to `fmt.Print`, it is evaluated at each defer statement, capturing `0`, `1`, `2`, `3` respectively.

## Key Concepts

- Deferred function calls execute in LIFO (stack) order
- Non-deferred statements execute before any deferred calls
- Defer arguments are evaluated when the defer statement executes
