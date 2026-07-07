# Problem 045: RWMutex Reader/Writer Semantics

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `RWMutex`, `deadlock`, `reader-writer`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"sync"
)

var (
	mu   sync.RWMutex
	data int
)

func readData() int {
	mu.RLock()
	defer mu.RUnlock()
	return data
}

func writeData(val int) {
	mu.Lock()
	defer mu.Unlock()
	data = val
	fmt.Println("wrote:", readData())
}

func main() {
	writeData(42)
	fmt.Println("final:", readData())
}
```

## Question

What is the output of this program?

## Options

- A) Prints `wrote: 42` then `final: 42`
- B) Prints `wrote: 0` then `final: 42` because `readData` sees the old value while the write lock is held
- C) The program deadlocks — calling `RLock` while the same goroutine holds a write `Lock` on a `sync.RWMutex` causes a deadlock
- D) Panics with `sync: RUnlock of unlocked RWMutex`
