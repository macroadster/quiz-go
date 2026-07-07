# Problem 009: The One-Way Street

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `channels`, `directional-channels`, `type-system`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func produce(ch chan<- int) {
	ch <- 42
	close(ch)
}

func consume(ch <-chan int) {
	for v := range ch {
		fmt.Println(v)
	}
}

func main() {
	ch := make(chan int, 1)
	produce(ch)
	consume(ch)
}
```

## Question

Does this code compile and run? If so, what is the output?

## Options

- A) Does not compile: cannot convert chan int to chan<- int
- B) Does not compile: cannot close a send-only channel
- C) Prints 42
- D) Deadlocks because the channel direction prevents communication
