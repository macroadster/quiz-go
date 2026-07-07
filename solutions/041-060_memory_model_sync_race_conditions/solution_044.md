# Problem 044: Concurrent Map Read/Write Fatal Error — Solution

## Answer

**Correct: C)**

The program will crash with `fatal error: concurrent map read and map write`. Go's runtime concurrent map access detector operates at the map level, not the key level. Internally, a map write sets a `hashWriting` flag on the map header. Any concurrent map operation — whether a read or write, and regardless of which key is involved — checks this flag and fatally crashes if it is set. This means that even though the reader goroutine only reads key `1` and the writer goroutine writes key `4`, the runtime still detects the concurrent access because both operations touch the same map data structure. The `hashWriting` flag is per-map, not per-bucket or per-key. With 100,000 iterations each, the probability of temporal overlap is extremely high, making the fatal error virtually guaranteed.

## Common LLM Mistakes

1. **Believing different keys avoid conflict:** LLMs frequently reason that since the reader and writer access different keys (1 vs 4), there is no "real" conflict. This misunderstands Go's map implementation — the runtime's concurrent access detection is at the map granularity, not per-key. Internal operations like bucket resizing, hash computation, and overflow chain traversal all operate on shared map state.
2. **Claiming it only fails with `-race`:** LLMs confuse the data race detector with the concurrent map access detector. The map detector is built into the Go runtime itself and is always active. The `-race` flag enables a separate, more general tool based on ThreadSanitizer.
3. **Suggesting reads are safe without locking:** LLMs may claim that only concurrent writes cause problems. In Go, concurrent map read + map write is also detected and crashes the program — the fatal error message explicitly says "concurrent map read and map write."

## Key Concepts

- Go's concurrent map detector operates at map granularity, not per-key
- Concurrent read + write on the same map is a fatal error, same as write + write
- The `hashWriting` flag is checked on every map operation including reads
