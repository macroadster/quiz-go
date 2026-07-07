# Problem 036: Interface with Unexported Methods

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `unexported-method`, `interface-restriction`, `package-boundary`

## Problem Statement

Consider these two files in separate packages:

```go
// Package "animal" (animal/animal.go)
package animal

type Mover interface {
	move() string // unexported method
}

type Dog struct{}

func (d Dog) move() string { return "run" }

func Describe(m Mover) string {
	return m.move()
}
```

```go
// main.go
package main

import (
	"animal"
	"fmt"
)

type Cat struct{}

func (c Cat) move() string { return "sneak" }

func main() {
	d := animal.Dog{}
	fmt.Println(animal.Describe(d))

	c := Cat{}
	fmt.Println(animal.Describe(c))
}
```

## Question

What happens when this program is compiled?

## Options

- A) run followed by sneak
- B) Compilation error: Cat does not implement animal.Mover (move method is unexported)
- C) Compilation error: cannot access unexported method move on Dog
- D) Compilation error: Dog does not implement Mover outside package animal
