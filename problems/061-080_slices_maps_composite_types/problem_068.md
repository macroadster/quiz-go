# Problem 068: Map Insert During Iteration

**Difficulty:** ⭐⭐⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `map`, `insert`, `range`, `spec-behavior`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	m := map[int]bool{1: true}

	count := 0
	for k := range m {
		if k < 100 {
			m[k*2] = true
		}
		count++
	}

	fmt.Println(count >= 1 && count <= len(m))
}
```

## Question

Does this code compile? If so, what is the output?

## Options

- A) `true` — newly inserted keys may or may not be visited per the Go spec
- B) `false` — count always equals 1 because only the original key is visited
- C) Panic: concurrent map iteration and modification
- D) Infinite loop — newly inserted keys are always visited, growing the map forever
