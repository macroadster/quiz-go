# Problem 084: Panic and Recover in Deferred Function — Solution

## Answer

**Correct: B)**

The output is `recovered: oops` then `after safe`. When `panic("oops")` is called inside `safe()`, normal execution stops and deferred functions begin running. The deferred anonymous function calls `recover()`, which returns the panic value `"oops"` and stops the panicking sequence. The function `safe()` then returns normally to its caller. Since the panic was recovered, execution in `main` continues normally after the call to `safe()`, so `fmt.Println("after safe")` executes. This is the fundamental pattern for error recovery in Go—`recover()` inside a deferred function halts the panic and allows the calling function to continue.

## Common LLM Mistakes

1. **Forgetting execution continues after recover:** LLMs frequently output only `recovered: oops`, missing that after a successful recover, the function returns normally and the caller continues executing. `main` proceeds to print `after safe`.
2. **Thinking the program crashes:** Some models incorrectly conclude the program panics and crashes, not recognizing that `recover()` in a deferred function is the standard Go mechanism for catching panics.
3. **Assuming recover stops all execution:** Models may think that once recover is called, the entire program stops gracefully. In reality, the panicking function returns normally to its caller, which continues executing subsequent statements.

## Key Concepts

- `recover()` only works when called directly inside a deferred function
- A successful recover stops the panic and the function returns normally
- The calling function continues execution after a recovered panic
