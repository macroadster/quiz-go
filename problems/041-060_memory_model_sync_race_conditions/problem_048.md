# Problem 048: Atomic Load/Store vs Mutex for Single Values

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `atomic`, `data-race`, `memory-model`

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
	var x int64
	var y int64
	var wg sync.WaitGroup

	wg.Add(2)
	go func() {
		defer wg.Done()
		atomic.StoreInt64(&x, 1)
		atomic.StoreInt64(&y, 1)
	}()

	go func() {
		defer wg.Done()
		if atomic.LoadInt64(&y) == 1 {
			fmt.Println("x =", atomic.LoadInt64(&x))
		}
	}()

	wg.Wait()
}
```

## Question

If the second goroutine observes `y == 1`, what value of `x` will it print?

## Options

- A) Always `x = 1` — atomic operations in Go are sequentially consistent, so if `y == 1` is observed, the store to `x` must also be visible
- B) Either `x = 0` or `x = 1` — atomic operations prevent data races but do not guarantee ordering between different variables
- C) Always `x = 0` — stores to different variables can be reordered by the CPU
- D) Undefined behavior — you cannot use atomics on two separate variables to establish ordering
