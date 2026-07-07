# Problem 056: sync.Once Blocks Until Completion

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `sync.Once`, `blocking`, `happens-before`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

var (
	once  sync.Once
	value string
)

func setup() {
	time.Sleep(200 * time.Millisecond)
	value = "ready"
}

func main() {
	var wg sync.WaitGroup

	for i := 0; i < 5; i++ {
		wg.Add(1)
		go func(id int) {
			defer wg.Done()
			once.Do(setup)
			fmt.Println(id, value)
		}(i)
	}

	wg.Wait()
}
```

## Question

What values of `value` will the goroutines print?

## Options

- A) The first goroutine prints `ready`; other goroutines may print an empty string because `once.Do` returns immediately for subsequent callers
- B) All goroutines print `ready` — `once.Do` blocks all callers until the first call's function completes, and the completion of `f` in `once.Do(f)` happens-before any `once.Do` returns
- C) Only one goroutine prints anything; the others skip `once.Do` entirely
- D) Possible data race on `value` — `sync.Once` only serializes the execution of `setup`, not access to variables modified within it
