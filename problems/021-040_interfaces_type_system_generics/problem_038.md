# Problem 038: Stringer Interface and fmt.Println

**Difficulty:** ⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `stringer`, `fmt-package`, `method-lookup`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

type Point struct {
	X, Y int
}

func (p *Point) String() string {
	return fmt.Sprintf("(%d, %d)", p.X, p.Y)
}

func main() {
	p1 := Point{1, 2}
	p2 := &Point{3, 4}

	fmt.Println(p1)
	fmt.Println(p2)
}
```

## Question

What is the output of this program?

## Options

- A) (1, 2) followed by (3, 4)
- B) {1 2} followed by (3, 4)
- C) (1, 2) followed by &{3 4}
- D) {1 2} followed by &{3 4}
