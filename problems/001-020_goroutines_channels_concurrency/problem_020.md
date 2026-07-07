# Problem 020: The Mixed Select Menagerie

**Difficulty:** ⭐⭐⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `select`, `nil-channel`, `closed-channel`, `advanced`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	var nilCh chan int
	closedCh := make(chan int)
	close(closedCh)
	bufferedCh := make(chan int, 1)
	bufferedCh <- 7

	select {
	case v := <-nilCh:
		fmt.Println("nil:", v)
	case v, ok := <-closedCh:
		fmt.Println("closed:", v, ok)
	case v := <-bufferedCh:
		fmt.Println("buffered:", v)
	}
}
```

## Question

What is the output of this program?

## Options

- A) Always "closed: 0 false"
- B) Always "buffered: 7"
- C) Either "closed: 0 false" or "buffered: 7" — both cases are ready, selection is random
- D) Panics: cannot select on a closed channel
