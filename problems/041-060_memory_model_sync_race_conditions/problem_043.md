# Problem 043: sync.Map vs Regular Map Under Concurrency

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `sync.Map`, `concurrent-map`, `fatal-error`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	m := make(map[string]int)
	var wg sync.WaitGroup

	for i := 0; i < 10; i++ {
		wg.Add(1)
		go func(n int) {
			defer wg.Done()
			key := fmt.Sprintf("key%d", n%3)
			m[key] = n
		}(i)
	}

	wg.Wait()
	fmt.Println(len(m))
}
```

## Question

What happens when this program is run?

## Options

- A) Prints `3` — only three unique keys are written
- B) Prints some number between 1 and 3, depending on goroutine scheduling
- C) Fatal error: concurrent map writes — the Go runtime detects the concurrent map access and crashes the program
- D) The program has a data race but will usually work fine and print `3`; it only fails under `-race`
