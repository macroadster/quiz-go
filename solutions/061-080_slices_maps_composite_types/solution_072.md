# Problem 072: String to Byte Slice Conversion Copies — Solution

## Answer

**Correct: B)**

`hello` / `Hello`

When you convert a string to a `[]byte` with `[]byte(s)`, Go allocates a new byte slice and copies the string's contents into it. This is necessary because strings in Go are immutable—their underlying bytes cannot be modified. After the conversion, `b` is an independent copy. Modifying `b[0] = 'H'` changes only the byte slice; the original string `s` remains `"hello"`. Converting `b` back to a string with `string(b)` creates yet another copy, producing `"Hello"`. This two-way copying ensures Go's immutability guarantee for strings is never violated.

## Common LLM Mistakes

1. **Assuming the byte slice shares memory with the string:** LLMs sometimes believe `[]byte(s)` creates a view into the string's underlying bytes, predicting option A where both show "Hello". Go guarantees strings are immutable, so a copy is always made.
2. **Predicting a panic or compilation error:** Some LLMs incorrectly believe you cannot modify a byte slice derived from a string, or that the conversion itself is invalid. Both conversions (`[]byte(s)` and `string(b)`) are well-defined built-in operations.
3. **Ignoring the compiler optimization caveat:** While the Go compiler may optimize away the copy in certain read-only contexts (e.g., `string(b)` used directly in a map lookup), any scenario involving mutation always involves a real copy. LLMs sometimes incorrectly extend the optimization to mutation cases.

## Key Concepts

- `[]byte(s)` allocates a new byte slice and copies the string's bytes into it
- Strings in Go are immutable; conversions enforce this by copying
- `string(b)` also creates a copy, ensuring the resulting string is independent of the byte slice
