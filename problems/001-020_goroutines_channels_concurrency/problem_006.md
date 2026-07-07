# Problem 006: The Coin Flip Select

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `select`, `non-determinism`, `channels`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	ch1 := make(chan string, 1)
	ch2 := make(chan string, 1)
	ch1 <- "one"
	ch2 <- "two"

	select {
	case v := <-ch1:
		fmt.Println(v)
	case v := <-ch2:
		fmt.Println(v)
	}
}
```

## Question

What is the output of this program?

## Options

- A) Always prints "one" (first case has priority)
- B) Always prints "two" (second case has priority)
- C) Prints either "one" or "two" — selected uniformly at random
- D) Does not compile because select cases are ambiguous
