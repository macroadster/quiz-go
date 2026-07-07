# Problem 054: Mutex is Not Reentrant

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `mutex`, `deadlock`, `reentrant`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"sync"
)

var mu sync.Mutex

func a() {
	mu.Lock()
	defer mu.Unlock()
	fmt.Println("in a")
	b()
}

func b() {
	mu.Lock()
	defer mu.Unlock()
	fmt.Println("in b")
}

func main() {
	a()
	fmt.Println("done")
}
```

## Question

What is the output of this program?

## Options

- A) Prints `in a`, `in b`, `done` — Go mutexes are reentrant, so the same goroutine can lock them multiple times
- B) Prints `in a` then deadlocks — `sync.Mutex` is not reentrant; the goroutine tries to lock an already-locked mutex it holds, blocking itself forever
- C) Panics with `sync: mutex already locked` — Go detects the double-lock at runtime
- D) Prints `in a`, `in b`, `done` — `defer mu.Unlock()` in `a()` runs before `b()` is called
