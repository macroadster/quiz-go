# Problem 032: Generic Type Constraint with ~

**Difficulty:** ⭐⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `generics`, `tilde-constraint`, `underlying-type`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

type Celsius float64
type Fahrenheit float64

type Numeric interface {
	~float64
}

func double[T Numeric](v T) T {
	return v * 2
}

func main() {
	c := Celsius(36.6)
	f := Fahrenheit(98.6)

	fmt.Println(double(c))
	fmt.Println(double(f))
}
```

## Question

What is the output of this program?

## Options

- A) 73.2 followed by 197.2
- B) Compilation error: Celsius does not satisfy Numeric
- C) Compilation error: cannot use * operator with type parameter T
- D) 73.2 followed by compilation error for Fahrenheit only
