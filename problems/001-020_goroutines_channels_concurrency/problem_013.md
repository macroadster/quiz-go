# Problem 013: The Channel Relay

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `channel-of-channels`, `patterns`, `goroutines`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	req := make(chan chan int)

	go func() {
		reply := make(chan int, 1)
		req <- reply
		fmt.Println("sent reply channel")
	}()

	replyCh := <-req
	replyCh <- 99

	v := <-replyCh
	fmt.Println("got:", v)
}
```

## Question

What is the output of this program?

## Options

- A) Deadlocks immediately
- B) Prints "sent reply channel" then "got: 99"
- C) Prints "got: 99" then "sent reply channel"
- D) Panics: cannot send a channel through a channel
