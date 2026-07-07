# Problem 077: Map Zero Value Access

**Difficulty:** ⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `map`, `zero-value`, `comma-ok`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	m := map[string]int{
		"alpha": 0,
	}

	v1 := m["alpha"]
	v2 := m["beta"]

	fmt.Println(v1, v2)
	fmt.Println(v1 == v2)

	_, ok1 := m["alpha"]
	_, ok2 := m["beta"]
	fmt.Println(ok1, ok2)
}
```

## Question

Does this code compile? If so, what is the output?

## Options

- A) `0 0` / `true` / `true true`
- B) `0 0` / `true` / `true false`
- C) `0 0` / `false` / `true false`
- D) Panic: key "beta" not found in map
