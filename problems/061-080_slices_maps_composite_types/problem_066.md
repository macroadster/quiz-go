# Problem 066: Map Iteration Order is Random

**Difficulty:** ⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `map`, `iteration-order`, `range`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	m := map[int]string{
		1: "one",
		2: "two",
		3: "three",
	}

	results := make([]string, 0, 3)
	for _, v := range m {
		results = append(results, v)
	}

	same := true
	for i := 0; i < 100; i++ {
		trial := make([]string, 0, 3)
		for _, v := range m {
			trial = append(trial, v)
		}
		for j := range results {
			if results[j] != trial[j] {
				same = false
				break
			}
		}
		if !same {
			break
		}
	}

	fmt.Println(same)
}
```

## Question

Does this code compile? If so, what is the most likely output?

## Options

- A) `true` — map iteration order is stable within the same process
- B) `false` — Go intentionally randomizes map iteration order
- C) Compilation error: cannot range over map
- D) `true` — maps with integer keys iterate in sorted order
