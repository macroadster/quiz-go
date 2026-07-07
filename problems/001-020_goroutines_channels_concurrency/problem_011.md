# Problem 011: The Late Add

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `sync.WaitGroup`, `goroutine-ordering`, `race-condition`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var wg sync.WaitGroup
	for i := 0; i < 3; i++ {
		go func(n int) {
			wg.Add(1)
			fmt.Print(n, " ")
			wg.Done()
		}(i)
	}
	wg.Wait()
	fmt.Println("done")
}
```

## Question

What is the output of this program?

## Options

- A) 0 1 2 done (always, in some order)
- B) done (immediately, no numbers printed)
- C) The behavior is a race: Wait may return before all goroutines call Add, causing missing output or early termination
- D) Panics: sync: WaitGroup is reused before previous Wait has returned
