# Problem 033: Generic Function Type Inference

**Difficulty:** ⭐⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `generics`, `type-inference`, `constraints`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func MapSlice[S ~[]E, E any](s S, f func(E) E) S {
	result := make(S, len(s))
	for i, v := range s {
		result[i] = f(v)
	}
	return result
}

func main() {
	nums := []int{1, 2, 3}
	doubled := MapSlice(nums, func(n int) int { return n * 2 })
	fmt.Println(doubled)
}
```

## Question

What is the output of this program?

## Options

- A) [2 4 6]
- B) Compilation error: cannot infer type parameter S
- C) Compilation error: cannot infer type parameter E
- D) Compilation error: S is not a valid constraint for make
