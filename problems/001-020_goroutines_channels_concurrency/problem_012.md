# Problem 012: The Shared Counter

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `goroutines`, `closures`, `race-condition`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	counter := 0
	var wg sync.WaitGroup

	for i := 0; i < 1000; i++ {
		wg.Add(1)
		go func() {
			counter++
			wg.Done()
		}()
	}
	wg.Wait()
	fmt.Println(counter)
}
```

## Question

What happens when you run this program?

## Options

- A) Always prints 1000
- B) Prints a number less than or equal to 1000; the exact value varies due to a data race
- C) Panics with a concurrent map write error
- D) Does not compile because counter is accessed from multiple goroutines
