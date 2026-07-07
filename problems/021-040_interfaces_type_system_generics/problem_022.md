# Problem 022: Pointer Receiver vs Value Receiver and Interface Satisfaction

**Difficulty:** ⭐⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `method-set`, `pointer-receiver`, `interface-satisfaction`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

type Speaker interface {
	Speak() string
}

type Dog struct {
	Name string
}

func (d *Dog) Speak() string {
	return d.Name + " says woof"
}

func main() {
	var s Speaker = Dog{Name: "Rex"}
	fmt.Println(s.Speak())
}
```

## Question

What happens when this program is compiled and run?

## Options

- A) Rex says woof
- B) Compilation error: Dog does not implement Speaker (Speak method has pointer receiver)
- C) Runtime panic: value method called on nil pointer
- D) Compilation error: cannot use struct literal as pointer
