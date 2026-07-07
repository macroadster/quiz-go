# Problem 017: The Blocking Once

**Difficulty:** ⭐⭐⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `sync.Once`, `blocking`, `concurrency`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

func main() {
	var once sync.Once
	done := make(chan bool)

	go func() {
		once.Do(func() {
			time.Sleep(200 * time.Millisecond)
			fmt.Println("first")
		})
		done <- true
	}()

	time.Sleep(50 * time.Millisecond)

	go func() {
		once.Do(func() {
			fmt.Println("second")
		})
		fmt.Println("after once")
		done <- true
	}()

	<-done
	<-done
}
```

## Question

What is the output of this program?

## Options

- A) "first" and "second" printed in any order, then "after once"
- B) "first" then "after once" (the second goroutine's Do executes its function but the second goroutine prints "after once")
- C) "second" then "after once" then "first" (second goroutine's function runs because the first hasn't finished yet)
- D) "first" then "after once" — the second goroutine blocks inside once.Do until the first call's function returns, then skips its function
