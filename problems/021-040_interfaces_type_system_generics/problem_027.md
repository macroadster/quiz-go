# Problem 027: Error Interface Custom Implementation

**Difficulty:** ⭐⭐⭐
**Category:** Interfaces, Type System & Generics
**Tags:** `error-interface`, `custom-error`, `method-signature`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

type ValidationError struct {
	Field   string
	Message string
}

func (e ValidationError) Error() string {
	return fmt.Sprintf("%s: %s", e.Field, e.Message)
}

func validate(name string) error {
	if name == "" {
		return ValidationError{Field: "name", Message: "required"}
	}
	return nil
}

func main() {
	err := validate("")
	if err != nil {
		fmt.Println(err)
	}

	ve, ok := err.(ValidationError)
	if ok {
		fmt.Println(ve.Field)
	}
}
```

## Question

What is the output of this program?

## Options

- A) name: required followed by name
- B) name: required followed by a runtime panic
- C) Compilation error: ValidationError does not implement error
- D) name: required only (type assertion fails, ok is false)
