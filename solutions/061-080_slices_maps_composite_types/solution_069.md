# Problem 069: Map Value Struct Modification Trap — Solution

## Answer

**Correct: C)**

Compilation error: cannot assign to struct field `m["origin"].X` in map

In Go, map index expressions are not addressable. When you write `m["origin"]`, the runtime returns a copy of the `Point` struct stored in the map—not a pointer to it. Attempting to assign to a field of this copy (`m["origin"].X = 5`) is meaningless because the modification would be lost, so the Go compiler rejects it outright with the error "cannot assign to struct field m[\"origin\"].X in map." The correct pattern is to copy the value out, modify the copy, and reassign it: `p := m["origin"]; p.X = 5; m["origin"] = p`. Alternatively, the map can store pointers (`map[string]*Point`), which allows direct field modification through the pointer.

## Common LLM Mistakes

1. **Assuming the modification silently succeeds:** LLMs trained on languages like Python or JavaScript, where map/dict values are always references, often predict option A—that the modification works and the output is `{5 0}`.
2. **Predicting a runtime panic instead of a compile error:** Some LLMs recognize that map values aren't directly modifiable but incorrectly classify this as a runtime error rather than a compile-time error. The Go compiler catches this statically.
3. **Believing the modification is lost silently:** Option B suggests the code compiles but the change is discarded. Go's compiler is strict—it does not allow assignments to non-addressable expressions, preventing this class of bugs at compile time.

## Key Concepts

- Map index expressions in Go are not addressable; you cannot take the address of `m[k]`
- Assigning to a field of a map value struct is a compile error, not a silent no-op
- Use pointer values (`map[K]*V`) or copy-modify-reassign to update struct fields in maps
