# Problem 026: Implicit Interface Satisfaction

**Difficulty:** ⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `structural-typing`, `implicit-interface`, `duck-typing`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

type Quacker interface {
	Quack() string
}

type Duck struct{}

func (d Duck) Quack() string { return "quack!" }

type Person struct{}

func (p Person) Quack() string { return "I'm quacking like a duck!" }

func makeNoise(q Quacker) {
	fmt.Println(q.Quack())
}

func main() {
	makeNoise(Duck{})
	makeNoise(Person{})
}
```

## Question

What happens when this program is compiled and run?

## Options

- A) quack! followed by I'm quacking like a duck!
- B) Compilation error: Person does not explicitly implement Quacker
- C) Compilation error: cannot use struct literal without pointer
- D) quack! followed by a runtime panic
