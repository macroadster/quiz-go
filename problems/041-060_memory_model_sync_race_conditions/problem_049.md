# Problem 049: Race Condition on Interface Value Assignment

**Difficulty:** ⭐⭐⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `interface`, `data-race`, `two-word-value`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"sync"
)

type Dog struct{ name string }
type Cat struct{ name string }

func (d Dog) Speak() string { return d.name + " barks" }
func (c Cat) Speak() string { return c.name + " meows" }

type Speaker interface {
	Speak() string
}

func main() {
	var s Speaker = Dog{name: "Rex"}
	var wg sync.WaitGroup

	wg.Add(2)
	go func() {
		defer wg.Done()
		for i := 0; i < 1000000; i++ {
			s = Dog{name: "Rex"}
		}
	}()

	go func() {
		defer wg.Done()
		for i := 0; i < 1000000; i++ {
			s = Cat{name: "Whiskers"}
		}
	}()

	wg.Wait()
	fmt.Println(s.Speak())
}
```

## Question

What happens when this program is run?

## Options

- A) Prints either `Rex barks` or `Whiskers meows` — the last goroutine to write wins
- B) Data race with potential crash — an interface value is internally two words (type pointer + data pointer), and concurrent assignment can produce a corrupted interface with mismatched type and data
- C) Always prints `Whiskers meows` because the second goroutine starts after the first
- D) Compile error — you cannot assign different concrete types to the same interface variable
