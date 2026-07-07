# Problem 025: Empty Interface (any) and Comparison

**Difficulty:** ⭐⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `any`, `interface-comparison`, `equality`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	var a interface{} = int(1)
	var b interface{} = int64(1)

	fmt.Println(a == b)
}
```

## Question

What is the output of this program?

## Options

- A) true
- B) false
- C) Compilation error: cannot compare mismatched interface types
- D) Runtime panic: comparing uncomparable types
