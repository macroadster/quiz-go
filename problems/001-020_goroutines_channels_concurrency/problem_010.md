# Problem 010: FIFO Channels and Capacity Tricks

**Difficulty:** ⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `buffered-channels`, `capacity`, `FIFO`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	ch := make(chan int, 3)
	ch <- 10
	ch <- 20
	ch <- 30

	fmt.Println(len(ch), cap(ch))
	fmt.Println(<-ch)
	fmt.Println(len(ch), cap(ch))
}
```

## Question

What is the output of this program?

## Options

- A) 3 3 / 10 / 2 3
- B) 3 3 / 30 / 2 3
- C) 0 3 / 10 / 0 3
- D) 3 3 / 10 / 3 3
