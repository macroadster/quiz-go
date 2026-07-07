# Problem 019: The Gosched Puzzle

**Difficulty:** ⭐⭐⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `runtime.Gosched`, `scheduling`, `goroutines`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"runtime"
)

func main() {
	runtime.GOMAXPROCS(1)

	go func() {
		fmt.Print("A")
	}()

	runtime.Gosched()
	fmt.Print("B")
}
```

## Question

What is the output of this program?

## Options

- A) Always "AB"
- B) Always "BA"
- C) Always "A" only (main exits before printing B)
- D) Either "AB" or "B" — Gosched yields but doesn't guarantee the goroutine runs to completion before main resumes
