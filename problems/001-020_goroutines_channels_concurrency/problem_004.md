# Problem 004: The Closed Channel's Gift

**Difficulty:** ⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `channels`, `close`, `comma-ok`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	ch := make(chan int, 3)
	ch <- 10
	ch <- 20
	close(ch)

	for i := 0; i < 4; i++ {
		v, ok := <-ch
		fmt.Printf("%d:%v ", v, ok)
	}
}
```

## Question

What is the output of this program?

## Options

- A) 10:true 20:true 0:false 0:false
- B) 10:true 20:true then panics
- C) 10:true 20:true 0:true 0:true
- D) 10:true 20:true then deadlocks
