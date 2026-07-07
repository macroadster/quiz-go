# Problem 001: The Loop Variable Trap

**Difficulty:** ⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `goroutines`, `closures`, `loop-variables`

## Problem Statement

Consider this code, compiled with **Go 1.21 or earlier** (before the loopvar change):

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var wg sync.WaitGroup
	values := []int{1, 2, 3}
	for _, v := range values {
		wg.Add(1)
		go func() {
			fmt.Print(v, " ")
			wg.Done()
		}()
	}
	wg.Wait()
}
```

## Question

What is the output of this program?

## Options

- A) 1 2 3 (each value printed once, in order)
- B) 1 2 3 (each value printed once, in any order)
- C) 3 3 3 (in any order)
- D) Does not compile
