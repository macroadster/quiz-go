# Problem 021: Nil Interface vs Nil Concrete Value

**Difficulty:** ⭐⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `nil-interface`, `interface-internals`, `comparison`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

type MyError struct {
	Msg string
}

func (e *MyError) Error() string {
	return e.Msg
}

func getError() error {
	var p *MyError = nil
	return p
}

func main() {
	err := getError()
	if err == nil {
		fmt.Println("nil")
	} else {
		fmt.Println("not nil")
	}
}
```

## Question

What is the output of this program?

## Options

- A) nil
- B) not nil
- C) Compilation error: cannot convert *MyError to error
- D) Runtime panic: nil pointer dereference
