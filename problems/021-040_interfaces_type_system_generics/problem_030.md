# Problem 030: Interface Value Internal Representation

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `interface-internals`, `type-value-pair`, `nil-semantics`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

type Animal interface {
	Sound() string
}

type Cat struct{}

func (c *Cat) Sound() string { return "meow" }

func main() {
	var a Animal         // nil interface
	var c *Cat           // nil *Cat pointer

	fmt.Println(a == nil) // (1)
	a = c
	fmt.Println(a == nil) // (2)
	fmt.Println(a == c)   // (3)
}
```

## Question

What are the three printed values in order?

## Options

- A) true, true, true
- B) true, false, true
- C) true, false, false
- D) false, false, true
