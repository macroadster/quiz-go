# Problem 070: Array Value Semantics — Solution

## Answer

**Correct: B)**

`[1 2 3]` / `[100 2 3]`

In Go, arrays are value types. The statement `b := a` creates a complete copy of the array—`a` and `b` are independent values stored in separate memory. Modifying `b[0] = 100` does not affect `a`. Similarly, passing `a` to the function `modify` creates another copy as the parameter `arr`. The assignment `arr[0] = 999` modifies only this local copy; the original `a` in `main` is unchanged. This is fundamentally different from slices, which are reference-like types (they contain a pointer to a shared backing array). Arrays in Go, regardless of size, are always copied on assignment and function calls. Therefore, `a` remains `[1 2 3]` and `b` shows `[100 2 3]`.

## Common LLM Mistakes

1. **Confusing arrays with slices:** LLMs frequently conflate Go arrays and slices. Slices are backed by a shared array and behave like references; arrays are fully copied on assignment and function calls.
2. **Assuming `modify` changes the original:** LLMs trained on C/C++ (where arrays decay to pointers when passed to functions) or on Python/Java (where arrays are reference types) predict that `modify(a)` changes `a` to `[999 2 3]`.
3. **Believing assignment creates a reference:** In many languages, `b := a` for array-like types creates an alias. In Go, `b := a` for arrays performs a full copy, making `a` and `b` independent.

## Key Concepts

- Go arrays are value types; assignment and function calls create full copies
- Modifying a function parameter of array type does not affect the caller's variable
- To modify the original array from a function, pass a pointer (`*[3]int`) or use a slice
