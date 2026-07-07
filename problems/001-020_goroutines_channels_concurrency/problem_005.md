# Problem 005: The Invisible Case

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `channels`, `nil-channel`, `select`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	var ch1 chan int
	ch2 := make(chan int, 1)
	ch2 <- 42

	select {
	case v := <-ch1:
		fmt.Println("ch1:", v)
	case v := <-ch2:
		fmt.Println("ch2:", v)
	}
}
```

## Question

What is the output of this program?

## Options

- A) ch1: 0
- B) Deadlock: all goroutines are asleep
- C) Panics: receive on nil channel
- D) ch2: 42
