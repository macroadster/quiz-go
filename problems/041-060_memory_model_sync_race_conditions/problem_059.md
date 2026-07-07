# Problem 059: Channel Happens-Before: Buffered vs Unbuffered

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `channels`, `happens-before`, `close`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

var message string

func main() {
	done := make(chan struct{}, 1) // buffered channel, capacity 1

	go func() {
		message = "hello"
		done <- struct{}{}
	}()

	<-done
	fmt.Println(message)
}
```

## Question

Is this program free of data races, and what does it print?

## Options

- A) Data race — with a buffered channel, the send does not block, so the happens-before guarantee does not apply
- B) Prints `hello` with no data race — for buffered channels, the *completion of a send* (placing the value in the buffer) happens-before the *corresponding receive* (removing it from the buffer), so the write to `message` is properly synchronized
- C) Prints `hello` but only because the channel capacity is 1; a buffered channel with capacity > 1 would introduce a race
- D) Prints an empty string — the send on the buffered channel completes before `message` is assigned
