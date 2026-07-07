# Problem 078: Slice of Structs vs Slice of Pointers

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `range`, `value-copy`, `struct`, `slice`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

type Item struct {
	Name  string
	Price int
}

func main() {
	items := []Item{
		{"Apple", 1},
		{"Banana", 2},
		{"Cherry", 3},
	}

	for _, item := range items {
		item.Price *= 2
	}

	ptrs := []*Item{
		{"Apple", 1},
		{"Banana", 2},
		{"Cherry", 3},
	}

	for _, p := range ptrs {
		p.Price *= 2
	}

	fmt.Println(items[0].Price, items[1].Price, items[2].Price)
	fmt.Println(ptrs[0].Price, ptrs[1].Price, ptrs[2].Price)
}
```

## Question

Does this code compile? If so, what is the output?

## Options

- A) `2 4 6` / `2 4 6`
- B) `1 2 3` / `2 4 6`
- C) `1 2 3` / `1 2 3`
- D) `2 4 6` / `1 2 3`
