# Problem 042: Mutex Lock/Unlock Ordering with Defer

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `mutex`, `defer`, `critical-section`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"sync"
)

var (
	mu    sync.Mutex
	count int
)

func incrementAndGet() int {
	mu.Lock()
	defer mu.Unlock()
	count++
	return count
}

func incrementExplicit() int {
	mu.Lock()
	count++
	result := count
	mu.Unlock()
	return result
}

func main() {
	var wg sync.WaitGroup
	for i := 0; i < 100; i++ {
		wg.Add(2)
		go func() {
			defer wg.Done()
			incrementAndGet()
		}()
		go func() {
			defer wg.Done()
			incrementExplicit()
		}()
	}
	wg.Wait()
	fmt.Println(count)
}
```

## Question

What does this program print?

## Options

- A) `200` — both functions are correctly synchronized and every increment is counted
- B) A value less than `200` — `defer mu.Unlock()` releases the lock before the return value is captured, causing lost updates
- C) The program deadlocks because `defer mu.Unlock()` runs after the function returns, conflicting with explicit unlock
- D) The program panics because mixing deferred and explicit unlock on the same mutex is invalid
