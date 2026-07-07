# Problem 055: Race on Slice Header

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `slice`, `data-race`, `append`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var s []int
	var wg sync.WaitGroup

	for i := 0; i < 10; i++ {
		wg.Add(1)
		go func(val int) {
			defer wg.Done()
			s = append(s, val)
		}(i)
	}

	wg.Wait()
	fmt.Println(len(s))
}
```

## Question

What does this program print?

## Options

- A) Always `10` — `append` returns a new slice so there is no sharing
- B) The output is unpredictable and the program contains a data race — concurrent `append` to a shared slice variable races on the slice header (pointer, length, capacity), leading to lost appends, possible corruption, and undefined behavior
- C) Panics with index out of range — concurrent appends corrupt the internal array
- D) Always `10` because each goroutine gets its own copy of the slice header via the closure
