# Problem 002: The Unbuffered Send

**Difficulty:** ⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `channels`, `unbuffered`, `deadlock`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	ch := make(chan int)
	ch <- 42
	fmt.Println(<-ch)
}
```

## Question

What is the output of this program?

## Options

- A) 42
- B) Fatal error: all goroutines are asleep — deadlock!
- C) 0
- D) Does not compile
