# Problem 067: Map Delete During Iteration

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `map`, `delete`, `range`, `iteration`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	m := map[string]int{
		"a": 1,
		"b": 2,
		"c": 3,
	}

	count := 0
	for k := range m {
		delete(m, k)
		count++
	}

	fmt.Println(len(m), count)
}
```

## Question

Does this code compile? If so, what is the output?

## Options

- A) `0 3`
- B) Panic: concurrent map iteration and modification
- C) `0 1` — only the first key is visited before the map is empty
- D) Undefined behavior: the program may crash or produce random results
