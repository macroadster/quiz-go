# Problem 044: Concurrent Map Read/Write Fatal Error

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `concurrent-map`, `runtime-detection`, `fatal-error`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	m := map[int]int{1: 10, 2: 20, 3: 30}
	var wg sync.WaitGroup

	// Reader goroutine
	wg.Add(1)
	go func() {
		defer wg.Done()
		for i := 0; i < 100000; i++ {
			_ = m[1]
		}
	}()

	// Writer goroutine
	wg.Add(1)
	go func() {
		defer wg.Done()
		for i := 0; i < 100000; i++ {
			m[4] = i
		}
	}()

	wg.Wait()
	fmt.Println("done")
}
```

## Question

What happens when this program is run?

## Options

- A) Prints `done` — reading and writing different keys concurrently is safe
- B) Prints `done` — the reader only reads key `1` which the writer never modifies, so there is no conflict
- C) Fatal error: concurrent map read and map write — the runtime detects concurrent access to the same map regardless of which keys are involved
- D) The program has a data race detectable by `-race` but will not crash without the race detector
