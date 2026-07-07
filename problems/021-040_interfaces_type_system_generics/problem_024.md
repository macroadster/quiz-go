# Problem 024: Type Switch Fallthrough

**Difficulty:** ⭐⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `type-switch`, `fallthrough`, `compilation-error`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func classify(x interface{}) {
	switch x.(type) {
	case int:
		fmt.Println("int")
		fallthrough
	case string:
		fmt.Println("string")
	default:
		fmt.Println("other")
	}
}

func main() {
	classify(42)
}
```

## Question

What happens when this program is compiled and run?

## Options

- A) int followed by string (fallthrough works like regular switch)
- B) int
- C) Compilation error: cannot fallthrough in type switch
- D) Runtime panic: invalid type switch fallthrough
