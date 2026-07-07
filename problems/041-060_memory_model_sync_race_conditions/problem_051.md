# Problem 051: sync.Cond Signal vs Broadcast

**Difficulty:** ⭐⭐⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `sync.Cond`, `Signal`, `Broadcast`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

func main() {
	var mu sync.Mutex
	cond := sync.NewCond(&mu)
	ready := false

	for i := 0; i < 3; i++ {
		go func(id int) {
			mu.Lock()
			for !ready {
				cond.Wait()
			}
			fmt.Println("worker", id, "proceeding")
			mu.Unlock()
		}(i)
	}

	time.Sleep(100 * time.Millisecond)
	mu.Lock()
	ready = true
	mu.Unlock()
	cond.Signal()

	time.Sleep(500 * time.Millisecond)
}
```

## Question

How many workers will print "proceeding"?

## Options

- A) All 3 — `Signal` eventually wakes all waiting goroutines over time
- B) Exactly 1 — `Signal` wakes only one waiting goroutine; the other two remain blocked in `Wait` forever since `Signal` is not called again and `ready` stays `true` but they never recheck it
- C) Exactly 1 — `Signal` wakes one goroutine, and when it unlocks the mutex, the remaining goroutines acquire the lock, see `ready == true`, and exit the `for` loop, so eventually all 3 proceed
- D) 0 — `Signal` called without holding the lock has no effect
