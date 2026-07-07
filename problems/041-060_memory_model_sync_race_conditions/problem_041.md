# Problem 041: Data Race on Shared Counter

**Difficulty:** ⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `data-race`, `goroutines`, `undefined-behavior`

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
			defer wg.Done()
			counter++
		}()
	}

	wg.Wait()
	fmt.Println(counter)
}
```

## Question

What is the output of this program?

## Options

- A) Always prints `1000`
- B) Prints some value between 1 and 1000, but always the same value across runs
- C) The output is unpredictable — it may print any value from 1 to 1000, varying across runs, and the program contains a data race (undefined behavior per the Go memory model)
- D) The program panics at runtime due to concurrent writes to an integer variable
