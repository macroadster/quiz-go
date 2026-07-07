# Problem 073: Struct Comparability Rules

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `struct`, `comparability`, `compilation-error`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

type A struct {
	Name string
	Age  int
}

type B struct {
	Name  string
	Codes []int
}

func main() {
	a1 := A{"Alice", 30}
	a2 := A{"Alice", 30}
	fmt.Println(a1 == a2)

	b1 := B{"Bob", []int{1, 2}}
	b2 := B{"Bob", []int{1, 2}}
	fmt.Println(b1 == b2)
}
```

## Question

Does this code compile? If so, what is the output?

## Options

- A) `true` / `true`
- B) `true` / `false`
- C) Compilation error: `B` contains `[]int` which is not comparable
- D) `true` / Panic: comparing uncomparable type
