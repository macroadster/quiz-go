# Problem 023: Type Assertion Panic vs Comma-Ok

**Difficulty:** ⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `type-assertion`, `panic`, `comma-ok`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	var i interface{} = "hello"

	n := i.(int)
	fmt.Println(n)
}
```

## Question

What happens when this program is compiled and run?

## Options

- A) 0
- B) Compilation error: cannot assert interface{} to int
- C) Runtime panic: interface conversion: interface {} is string, not int
- D) Prints an empty line
