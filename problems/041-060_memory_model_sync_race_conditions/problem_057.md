# Problem 057: Memory Ordering and Goroutine Visibility

**Difficulty:** ⭐⭐⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `memory-model`, `visibility`, `happens-before`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"time"
)

var a, b int

func main() {
	go func() {
		a = 1
		b = 2
	}()

	time.Sleep(100 * time.Millisecond)
	fmt.Println(a, b)
}
```

## Question

After sleeping 100ms (which should be more than enough time for the goroutine to complete), what will `fmt.Println(a, b)` print?

## Options

- A) `1 2` — the goroutine has clearly finished by then, and the writes are visible
- B) `0 0` is guaranteed — without synchronization, writes from another goroutine are never visible
- C) Any of `0 0`, `1 0`, `0 2`, or `1 2` — per the Go memory model, without synchronization there is no happens-before relationship, so the main goroutine may observe any combination of stale and updated values; this is a data race with undefined behavior
- D) Either `0 0` or `1 2` — the writes are ordered (a before b) so partial visibility is impossible
