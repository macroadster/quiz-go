# Problem 069: Map Value Struct Modification Trap

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `map`, `struct`, `addressability`, `compilation-error`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

type Point struct {
	X, Y int
}

func main() {
	m := map[string]Point{
		"origin": {0, 0},
	}

	m["origin"].X = 5

	fmt.Println(m["origin"])
}
```

## Question

Does this code compile? If so, what is the output?

## Options

- A) `{5 0}`
- B) `{0 0}` — the modification is lost because map values are copies
- C) Compilation error: cannot assign to struct field `m["origin"].X` in map
- D) Panic: cannot modify map value in place
