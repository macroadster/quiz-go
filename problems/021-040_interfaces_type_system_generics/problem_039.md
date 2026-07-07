# Problem 039: Interface Satisfaction with Embedded Struct Methods

**Difficulty:** ⭐⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `struct-embedding`, `method-promotion`, `interface-satisfaction`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

type Logger interface {
	Log(msg string)
}

type Base struct{}

func (b Base) Log(msg string) {
	fmt.Println("base:", msg)
}

type Server struct {
	Base
}

func main() {
	var l Logger = Server{}
	l.Log("started")
}
```

## Question

What is the output of this program?

## Options

- A) base: started
- B) Compilation error: Server does not implement Logger
- C) Compilation error: ambiguous method Log
- D) Runtime panic: nil pointer dereference on embedded struct
