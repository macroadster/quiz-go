# Problem 037: Type Assertion on Concrete Type (Not Interface)

**Difficulty:** ⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `type-assertion`, `concrete-type`, `compilation-error`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	var x int = 42
	y := x.(float64)
	fmt.Println(y)
}
```

## Question

What happens when this program is compiled and run?

## Options

- A) 42
- B) Compilation error: cannot type assert on non-interface value of type int
- C) Runtime panic: interface conversion failed
- D) 42.0 (int converted to float64)
