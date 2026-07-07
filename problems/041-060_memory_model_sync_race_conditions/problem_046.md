# Problem 046: WaitGroup Reuse After Wait Returns

**Difficulty:** ⭐⭐⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `WaitGroup`, `reuse`, `panic`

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

	// First batch
	for i := 0; i < 3; i++ {
		wg.Add(1)
		go func(n int) {
			defer wg.Done()
			fmt.Println("batch1:", n)
		}(i)
	}
	wg.Wait()

	// Second batch — reuse same WaitGroup
	for i := 0; i < 3; i++ {
		wg.Add(1)
		go func(n int) {
			defer wg.Done()
			fmt.Println("batch2:", n)
		}(i)
	}
	wg.Wait()

	fmt.Println("all done")
}
```

## Question

What happens when this program is run?

## Options

- A) Panics with `sync: WaitGroup is reused before previous Wait has returned` — WaitGroups cannot be reused
- B) Prints all batch1 items, then all batch2 items, then `all done` — WaitGroup can be reused after `Wait` returns and the counter is zero
- C) Data race — reusing the WaitGroup causes undefined behavior
- D) Only batch1 items print; the second `Wait` returns immediately because the WaitGroup remembers the previous zero state
