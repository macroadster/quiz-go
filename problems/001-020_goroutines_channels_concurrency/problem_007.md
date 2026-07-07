# Problem 007: The Impatient Select

**Difficulty:** ⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `select`, `default`, `goroutine-timing`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	ch := make(chan string)

	go func() {
		time.Sleep(100 * time.Millisecond)
		ch <- "hello"
	}()

	select {
	case msg := <-ch:
		fmt.Println(msg)
	default:
		fmt.Println("no message")
	}
}
```

## Question

What is the output of this program?

## Options

- A) hello
- B) no message
- C) Deadlock
- D) Either "hello" or "no message" depending on scheduling
