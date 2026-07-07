# Problem 034: Comparable Constraint with Generics

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `generics`, `comparable`, `interface-type-set`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func Contains[T comparable](slice []T, target T) bool {
	for _, v := range slice {
		if v == target {
			return true
		}
	}
	return false
}

func main() {
	ints := []int{1, 2, 3}
	fmt.Println(Contains(ints, 2))

	type MySlice struct{ data []int }
	items := []MySlice{{data: []int{1}}}
	fmt.Println(Contains(items, MySlice{data: []int{1}}))
}
```

## Question

What happens when this program is compiled and run?

## Options

- A) true followed by true
- B) true followed by false
- C) Compilation error: MySlice does not satisfy comparable
- D) true followed by runtime panic: comparing uncomparable type
