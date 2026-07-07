# Problem 058: runtime.SetFinalizer Ordering

**Difficulty:** ⭐⭐⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `SetFinalizer`, `garbage-collection`, `ordering`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"runtime"
	"time"
)

type Resource struct {
	name string
}

func main() {
	order := make([]string, 0)

	a := &Resource{name: "A"}
	b := &Resource{name: "B"}

	runtime.SetFinalizer(a, func(r *Resource) {
		order = append(order, r.name)
	})
	runtime.SetFinalizer(b, func(r *Resource) {
		order = append(order, r.name)
	})

	a = nil
	b = nil
	runtime.GC()
	time.Sleep(100 * time.Millisecond)

	fmt.Println(order)
}
```

## Question

What does this program print?

## Options

- A) `[A B]` — finalizers run in the order they were registered
- B) `[B A]` — finalizers run in reverse order of registration (LIFO)
- C) The output is nondeterministic — finalizers run in a single goroutine but the order is unspecified; also, finalizers are not guaranteed to run immediately after GC or at all before the program exits
- D) `[]` is impossible — `runtime.GC()` always runs all pending finalizers synchronously before returning
