# Problem 028: Interface Embedding and Method Promotion

**Difficulty:** ⭐⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `interface-embedding`, `method-promotion`, `composition`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

type Reader interface {
	Read() string
}

type Writer interface {
	Write(s string)
}

type ReadWriter interface {
	Reader
	Writer
}

type File struct {
	content string
}

func (f *File) Read() string     { return f.content }
func (f *File) Write(s string)   { f.content = s }

func process(rw ReadWriter) {
	rw.Write("hello")
	fmt.Println(rw.Read())
}

func main() {
	f := &File{}
	process(f)
}
```

## Question

What is the output of this program?

## Options

- A) hello
- B) Compilation error: *File does not implement ReadWriter
- C) Compilation error: ambiguous method set from embedded interfaces
- D) Runtime panic: nil pointer dereference
