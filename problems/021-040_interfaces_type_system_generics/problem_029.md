# Problem 029: Method Sets — Pointer vs Value Receiver Difference

**Difficulty:** ⭐⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `method-set`, `pointer-receiver`, `value-receiver`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

type Sizer interface {
	Size() int
}

type Resizer interface {
	Resize(int)
}

type Widget struct {
	width int
}

func (w Widget) Size() int   { return w.width }
func (w *Widget) Resize(n int) { w.width = n }

func main() {
	w := Widget{width: 10}
	var s Sizer = w
	var r Resizer = &w

	fmt.Println(s.Size())
	r.Resize(20)
	fmt.Println(w.Size())
}
```

## Question

What is the output of this program?

## Options

- A) 10 followed by 20
- B) 10 followed by 10
- C) Compilation error: Widget does not implement Sizer
- D) Compilation error: *Widget does not implement Resizer
