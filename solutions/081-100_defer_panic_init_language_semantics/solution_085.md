# Problem 085: Recover Does Not Stop Other Deferred Functions — Solution

## Answer

**Correct: A)**

The output is `third defer` then `recovered` then `first defer` then `returned`. When `panic("bang")` is called, Go runs all deferred functions in LIFO order. The last registered defer is `fmt.Println("third defer")`, so it runs first, printing `third defer`. Next, the anonymous function containing `recover()` runs—it recovers the panic and prints `recovered`. Then `fmt.Println("first defer")` runs, printing `first defer`. A critical point: even though the panic was recovered in the second deferred function, the remaining deferred functions (those registered before the recovering defer) still execute. After all deferred functions complete, since the panic was recovered, `f()` returns normally and `main` continues, printing `returned`.

## Common LLM Mistakes

1. **Thinking recover stops remaining defers:** LLMs commonly believe that once `recover()` is called, no further deferred functions execute. In Go, all deferred functions run regardless of whether a panic has been recovered. The LIFO unwind continues through the entire defer stack.
2. **Omitting "returned":** Some models think the function crashes after deferred functions run, forgetting that a successful recover causes the function to return normally, allowing `main` to continue.
3. **Getting LIFO order wrong:** Models may output defers in registration order (FIFO) instead of LIFO. The third defer was registered last (LIFO = runs first), then the recover defer, then the first defer.

## Key Concepts

- All deferred functions execute during panic unwinding, even after a recover
- Deferred functions execute in LIFO order, regardless of panics
- After recover, the panicking function returns normally to its caller
