# Problem 050: Happens-Before with Channel Operations

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `happens-before`, `channels`, `memory-model`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

var a string

func f() {
	a = "hello, world"
	// (1)
}

func main() {
	ch := make(chan struct{})
	go func() {
		f()
		ch <- struct{}{} // (2) send
	}()
	<-ch // (3) receive
	fmt.Println(a) // (4)
}
```

## Question

Is the print of `a` guaranteed to observe `"hello, world"`?

## Options

- A) Yes — the send on the channel (2) happens-before the receive (3), and the assignment to `a` in `f()` happens-before the send, so by transitivity `a = "hello, world"` happens-before the print at (4)
- B) No — channel operations only synchronize the channel value itself, not other memory writes
- C) No — the goroutine might not have started yet when the receive executes
- D) Yes, but only because `ch` is unbuffered; with a buffered channel, the guarantee would not hold
