# Problem 040: Generic Constraints Union and Interface Embedding

**Difficulty:** ⭐⭐⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `generics`, `type-union`, `constraint-embedding`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

type Signed interface {
	~int | ~int8 | ~int16 | ~int32 | ~int64
}

type Unsigned interface {
	~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64
}

type Integer interface {
	Signed | Unsigned
}

type Stringer interface {
	Integer
	String() string
}

type MyInt int

func (m MyInt) String() string {
	return fmt.Sprintf("val:%d", int(m))
}

func PrintVal[T Stringer](v T) {
	fmt.Println(v.String())
}

func main() {
	PrintVal(MyInt(42))
}
```

## Question

What is the output of this program?

## Options

- A) val:42
- B) Compilation error: cannot embed Integer in Stringer (interface has type elements and methods)
- C) Compilation error: MyInt does not satisfy Stringer
- D) Compilation error: cannot use union of interfaces in constraint
