# Problem 049: Race Condition on Interface Value Assignment — Solution

## Answer

**Correct: B)**

This program has a data race that can lead to a crash. An interface value in Go is internally represented as two machine words: one for the type pointer (itable pointer) and one for the data pointer. When two goroutines concurrently assign different concrete types (`Dog` vs `Cat`) to the same interface variable, the two words of the interface can be updated non-atomically. This means a reader (or even the concurrent writer) could observe an interface value where the type pointer belongs to `Dog` but the data pointer belongs to `Cat` (or vice versa). Such a corrupted interface is a "type/data mismatch" and calling a method on it can crash the program with a segmentation fault, as the method dispatch uses the type pointer's method table but dereferences the data pointer for field access. Per the Go memory model, this is a data race (concurrent unsynchronized writes to the same variable) and constitutes undefined behavior. The race detector (`-race`) will flag this immediately.

## Common LLM Mistakes

1. **Treating interface assignment as atomic:** LLMs often assume that assigning to an interface variable is a single atomic operation since "it's just a pointer." Interface values are two words, not one, and no architecture provides atomic two-word writes without special instructions. Concurrent writes can produce torn (half-updated) interface values.
2. **Claiming only the last writer's value will be observed:** LLMs may say the result is simply whichever goroutine wrote last, predicting either "Rex barks" or "Whiskers meows." This ignores the possibility of a type/data mismatch that can cause a crash, not merely a race for which value wins.
3. **Suggesting compile error for different types:** LLMs sometimes confuse Go's type system rules — assigning different concrete types to an interface variable is perfectly valid at compile time as long as all types implement the interface.

## Key Concepts

- Interface values are two-word structures (type pointer + data pointer) — not atomic
- Concurrent assignment of different concrete types can create type/data mismatches
- Method dispatch on a corrupted interface can crash with a segfault
