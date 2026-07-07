# Problem 018: Close as Broadcast

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `channels`, `close`, `broadcast-pattern`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	quit := make(chan struct{})
	var wg sync.WaitGroup

	for i := 0; i < 5; i++ {
		wg.Add(1)
		go func(id int) {
			defer wg.Done()
			<-quit
			fmt.Print(id, " ")
		}(i)
	}

	close(quit)
	wg.Wait()
	fmt.Println("all done")
}
```

## Question

What is the output of this program?

## Options

- A) Deadlock: closing a channel doesn't unblock receivers
- B) Only one goroutine is unblocked (the one that "wins" the receive)
- C) All five IDs (0–4) printed in some order, then "all done"
- D) Panics: close on channel with blocked receivers
