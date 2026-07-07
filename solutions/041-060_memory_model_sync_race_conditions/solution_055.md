# Problem 055: Race on Slice Header — Solution

## Answer

**Correct: B)**

The program contains a data race on the slice variable `s`, and the output is unpredictable. A slice value in Go is a three-word struct (a header) consisting of a pointer to the underlying array, a length, and a capacity. The expression `s = append(s, val)` reads the current slice header, potentially allocates a new backing array, and writes back the updated header. When multiple goroutines execute this concurrently without synchronization, they race on reading and writing the slice header. Multiple goroutines may read the same header simultaneously, each append to what they think is the current slice, and then write back their results — overwriting each other's updates. This leads to lost appends: some elements will be silently dropped. Additionally, if two goroutines read the same header and the slice has remaining capacity, both may write to the same index in the backing array, causing further corruption. The final length will typically be much less than 10, and the value varies across runs. Per the Go memory model, this is undefined behavior.

## Common LLM Mistakes

1. **Claiming `append` returns a new slice so there's no sharing:** LLMs often note that `append` returns a new slice and reason there's no data race. While `append` returns a new slice header, the goroutines are all writing back to the SAME variable `s`. The race is on the assignment `s = append(s, val)`, where reading the old `s` and writing the new `s` happen without synchronization.
2. **Claiming closures capture a copy of the slice:** LLMs may reason that each goroutine gets its own copy of `s` via the closure. Closures capture variables by reference, not by value. All goroutines share the same `s` variable — they each have a reference to the same memory location holding the slice header.
3. **Expecting a panic or crash:** LLMs may predict a runtime error like index out of range. While corruption of the slice header can theoretically cause such errors, the most common outcome is silent data loss — a final length less than 10 with no error message. Unlike maps, slices have no concurrent access detector in the runtime.

## Key Concepts

- Slice headers are three-word structs — concurrent read/write is a data race
- `append` reads the old header and writes a new one — both operations race concurrently
- Closures capture variables by reference, so all goroutines share the same slice variable
