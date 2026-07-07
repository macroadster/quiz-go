# Problem 015: The Forgotten Receiver

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `goroutine-leak`, `channels`, `memory-leak`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"runtime"
	"time"
)

func leakyQuery(query string) int {
	ch := make(chan int)
	go func() { ch <- len(query) * 1 }()
	go func() { ch <- len(query) * 2 }()
	go func() { ch <- len(query) * 3 }()
	return <-ch // take the first result only
}

func main() {
	result := leakyQuery("hello")
	fmt.Println("Result:", result)

	time.Sleep(100 * time.Millisecond)
	fmt.Println("Goroutines:", runtime.NumGoroutine())
}
```

## Question

What does this program print?

## Options

- A) Result: 5, then Goroutines: 1
- B) Result: one of 5, 10, or 15, then Goroutines: 3
- C) Result: one of 5, 10, or 15, then Goroutines: 1
- D) Deadlock because three goroutines send to an unbuffered channel
