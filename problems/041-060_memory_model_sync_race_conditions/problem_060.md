# Problem 060: Atomic Operations and the Memory Model

**Difficulty:** ⭐⭐⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `atomic`, `memory-model`, `happens-before`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
)

func main() {
	var flag atomic.Bool
	data := make([]int, 0)
	var wg sync.WaitGroup

	wg.Add(1)
	go func() {
		defer wg.Done()
		data = append(data, 1, 2, 3)
		flag.Store(true) // (W)
	}()

	wg.Add(1)
	go func() {
		defer wg.Done()
		for !flag.Load() { // (R) spin until flag is true
			// busy wait
		}
		fmt.Println(data)
	}()

	wg.Wait()
}
```

## Question

When the second goroutine observes `flag == true`, is it guaranteed to see `data` as `[1 2 3]`?

## Options

- A) No — atomic operations only protect the atomic variable itself, not surrounding memory accesses; `data` may still be stale
- B) Yes — since Go 1.19, the Go memory model specifies that `sync/atomic` operations behave as sequentially consistent: the `atomic.Store` at (W) is *synchronized before* the `atomic.Load` at (R) that observes the stored value, establishing a happens-before edge that covers the write to `data`
- C) Yes, but only because `data` is a slice (reference type); for primitive types it would be a race
- D) No — the busy-wait loop may never terminate because the compiler can cache `flag.Load()` in a register
