# Problem 047: sync.Pool GC Behavior

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `sync.Pool`, `garbage-collection`, `caching`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
)

func main() {
	pool := &sync.Pool{
		New: func() any {
			return "new"
		},
	}

	pool.Put("cached")
	v1 := pool.Get()
	fmt.Println("before GC:", v1)

	pool.Put("cached2")
	runtime.GC()
	v2 := pool.Get()
	fmt.Println("after GC:", v2)
}
```

## Question

What is the output of this program?

## Options

- A) `before GC: cached` then `after GC: cached2` — `Put` values persist across GC
- B) `before GC: cached` then `after GC: new` — GC is allowed to clear all pool entries, so `Get` invokes `New`
- C) `before GC: new` then `after GC: new` — `Put` does not actually store the value
- D) `before GC: cached` then `after GC: cached2` is guaranteed because `runtime.GC()` only collects unreachable objects
