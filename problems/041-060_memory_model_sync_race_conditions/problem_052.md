# Problem 052: atomic.Value Type Consistency Requirement

**Difficulty:** ⭐⭐⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `atomic.Value`, `type-safety`, `panic`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"sync/atomic"
)

func main() {
	var v atomic.Value

	v.Store("hello")
	fmt.Println(v.Load())

	v.Store(42)
	fmt.Println(v.Load())
}
```

## Question

What happens when this program is run?

## Options

- A) Prints `hello` then `42` — `atomic.Value` stores `any` so any type can be stored
- B) Compile error — `atomic.Value.Store` requires a specific type parameter
- C) Panics on the second `Store` — `atomic.Value` requires all stored values to be the same concrete type after the first `Store`
- D) Prints `hello` then `42` but with a data race warning because the type changes
