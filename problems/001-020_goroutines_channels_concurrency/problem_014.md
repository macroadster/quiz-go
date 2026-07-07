# Problem 014: The Cancelled Worker

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `context`, `cancellation`, `goroutine-cleanup`

## Problem Statement

Consider this code:

```go
package main

import (
	"context"
	"fmt"
	"time"
)

func worker(ctx context.Context, results chan<- int) {
	for i := 1; ; i++ {
		select {
		case <-ctx.Done():
			fmt.Println("worker: cancelled")
			return
		case results <- i:
			time.Sleep(10 * time.Millisecond)
		}
	}
}

func main() {
	ctx, cancel := context.WithCancel(context.Background())
	results := make(chan int)

	go worker(ctx, results)

	for i := 0; i < 3; i++ {
		fmt.Println(<-results)
	}
	cancel()
	time.Sleep(50 * time.Millisecond)
}
```

## Question

What is the output of this program?

## Options

- A) 1 2 3 followed by "worker: cancelled"
- B) 1 2 3 and the program hangs forever
- C) 1 2 3 only (worker goroutine leaks)
- D) Deadlocks immediately
