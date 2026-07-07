# Problem 053: Double-Checked Locking Patterns in Go — Solution

## Answer

**Correct: B)**

The code contains a data race. The first check `if config != nil` reads the `config` pointer without holding the mutex, while another goroutine may be concurrently writing to `config` inside the locked section (`config = &Config{Value: "initialized"}`). Per the Go memory model, when two goroutines access the same variable concurrently and at least one access is a write, and there is no happens-before relationship between them, a data race exists and the behavior is undefined. The unsynchronized read could observe a partially constructed pointer — or more precisely, in Go's memory model, any outcome is possible including seeing a non-nil pointer that points to an incompletely initialized `Config` struct (where `Value` might still be the zero value `""`). The correct Go idiom for this pattern is `sync.Once`, which provides both the "exactly once" guarantee and proper happens-before ordering. Alternatively, `atomic.Pointer[Config]` could be used for the lock-free read, since atomic operations establish happens-before relationships.

## Common LLM Mistakes

1. **Claiming pointer reads are atomic:** LLMs often argue that pointer-sized reads are atomic on modern hardware, so the unsynchronized read is safe. Even if the hardware performs the read atomically, Go's memory model does not guarantee that an unsynchronized read will observe the latest write. Without a happens-before relationship, the compiler and runtime are free to reorder operations or cache values.
2. **Accepting DCL as valid in Go:** LLMs trained on Java (post-Java 5 with `volatile`) or C++ (with `std::atomic`) may accept double-checked locking as a valid pattern. In Go, there is no `volatile` keyword, and plain pointer access has no ordering guarantees. DCL is broken in Go without `sync/atomic`.
3. **Missing the partial initialization problem:** Even LLMs that recognize the data race may not articulate the full danger: the reading goroutine could see a non-nil `config` pointer but read zero-valued fields, because the pointer write could be visible before the struct field writes.

## Key Concepts

- Unsynchronized reads concurrent with writes are data races regardless of variable type
- Double-checked locking is broken in Go without atomic operations
- `sync.Once` is the idiomatic and correct replacement for DCL in Go
