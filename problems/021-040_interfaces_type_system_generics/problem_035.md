# Problem 035: Generic Type Instantiation with Struct Literals

**Difficulty:** ⭐⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `generics`, `type-instantiation`, `parse-ambiguity`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

type Pair[A, B any] struct {
	First  A
	Second B
}

func Swap[A, B any](p Pair[A, B]) Pair[B, A] {
	return Pair[B, A]{First: p.Second, Second: p.First}
}

func main() {
	p := Pair[string, int]{First: "hello", Second: 42}
	swapped := Swap(p)
	fmt.Println(swapped.First, swapped.Second)
}
```

## Question

What is the output of this program?

## Options

- A) 42 hello
- B) Compilation error: cannot instantiate Pair with [string, int] in struct literal
- C) hello 42
- D) Compilation error: Swap cannot infer type parameters from Pair[string, int]
