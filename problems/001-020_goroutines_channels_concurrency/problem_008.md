# Problem 008: The Never-Ending Range

**Difficulty:** ⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `channels`, `range`, `close`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	ch := make(chan int, 3)
	ch <- 1
	ch <- 2
	ch <- 3

	go func() {
		for v := range ch {
			fmt.Print(v, " ")
		}
		fmt.Println("done")
	}()

	select {}
}
```

## Question

What is the output of this program?

## Options

- A) 1 2 3 done
- B) 1 2 3 then deadlock
- C) Immediate deadlock with no output
- D) 1 2 3 then the goroutine blocks forever, then the main goroutine detects deadlock
