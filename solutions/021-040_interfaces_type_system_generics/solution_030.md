# Problem 030: Interface Value Internal Representation — Solution

## Answer

**Correct: B) true, false, true**

This problem reveals the internal structure of Go interface values. (1) `var a Animal` declares a nil interface — both the type and value fields are nil, so `a == nil` is `true`. (2) After `a = c`, the interface `a` now holds the pair `(*Cat, nil)`. Even though `c` is a nil `*Cat` pointer, wrapping it into the interface sets the type field to `*Cat`. Since the type field is non-nil, `a == nil` is `false` — this is the classic nil interface trap. (3) `a == c` compares the interface value `a` with the `*Cat` value `c`. Per the Go spec, when comparing an interface value to a non-interface value, Go wraps the non-interface value into an interface and compares. Both sides now have dynamic type `*Cat` and dynamic value `nil`, so they are equal: `a == c` is `true`. This demonstrates that while `a != nil` (as an interface), the value stored inside `a` is still the same nil pointer that `c` holds.

## Common LLM Mistakes

1. **Predicting true, true, true:** LLMs often get (2) wrong by assuming that since `c` is nil, assigning it to an interface produces a nil interface. They miss that the interface captures the type information, making it non-nil.
2. **Predicting true, false, false for (3):** Some LLMs reason that since `a` is "not nil" (from check 2), it cannot be equal to `c` which is nil. But `a == c` doesn't check whether `a` is a nil interface — it compares the dynamic type and value of `a` against `c`, and both are `(*Cat)(nil)`.
3. **Confusing interface nil check with value nil check:** LLMs conflate "the interface is nil" with "the value inside the interface is nil." These are distinct concepts. `a == nil` checks the interface itself; `a == c` compares the wrapped values.

## Key Concepts

- Interface values are `(type, value)` pairs
- A nil interface has both fields nil; a non-nil interface with nil value has only the value field nil
- Comparing interface to concrete value wraps the concrete value and compares both type and value
