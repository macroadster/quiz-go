# Problem 031: Comparable Interface Values in Maps

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `map-keys`, `comparable`, `runtime-panic`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	m := map[interface{}]string{}

	m[1] = "one"
	m["hello"] = "greeting"
	m[[]int{1}] = "slice"

	fmt.Println(len(m))
}
```

## Question

What happens when this program is compiled and run?

## Options

- A) 3
- B) Compilation error: []int cannot be used as map key
- C) Runtime panic: hash of unhashable type []int
- D) Compilation error: interface{} is not comparable
