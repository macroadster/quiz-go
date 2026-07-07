# Problem 003: Writing to a Closed Door

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `channels`, `close`, `panic`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	ch := make(chan int, 1)
	ch <- 1
	close(ch)

	v, ok := <-ch
	fmt.Println(v, ok)

	ch <- 2
	fmt.Println("done")
}
```

## Question

What is the output of this program?

## Options

- A) Prints "1 true" then "done"
- B) Prints "1 true" then panics: send on closed channel
- C) Prints "0 false" then panics
- D) Does not compile
