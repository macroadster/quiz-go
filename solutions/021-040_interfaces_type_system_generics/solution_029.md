# Problem 029: Method Sets — Pointer vs Value Receiver Difference — Solution

## Answer

**Correct: A) 10 followed by 20**

This problem tests two core Go rules about method sets. First, `Widget` (value type) has `Size() int` as a value-receiver method, so `Widget` satisfies `Sizer` — the assignment `var s Sizer = w` is valid. Second, `*Widget` has both value-receiver methods (`Size`) and pointer-receiver methods (`Resize`), so `*Widget` satisfies `Resizer` — the assignment `var r Resizer = &w` is valid. When `s.Size()` is called, it returns `w.width` which is `10`. When `r.Resize(20)` is called, it modifies `w.width` to `20` because `r` holds `&w` — a pointer to the original `w` variable. The final `w.Size()` call is a direct method call (not through an interface) on the now-modified `w`, returning `20`. Crucially, `r.Resize(20)` modifies the original `w` because the interface holds a pointer to `w`, not a copy.

## Common LLM Mistakes

1. **Predicting 10, 10 due to interface value copy semantics:** LLMs sometimes reason that since `s` was assigned the value `w`, and interfaces make copies, the `Resize` call through `r` might not affect `w`. However, `r` holds `&w` (a pointer), so mutations through `r` do affect the original `w`. The value copy only applies to `s`, which holds a copy of `w`'s value.
2. **Thinking the Sizer assignment fails:** Some LLMs incorrectly think that because `Widget` also has pointer-receiver methods, somehow the value type is "tainted" and can't satisfy value-receiver-only interfaces. The method set rules are clear: `Widget`'s method set includes all value-receiver methods regardless of what pointer-receiver methods exist.
3. **Confusing which variable is modified:** LLMs may predict that `r.Resize(20)` modifies only the copy inside the interface, not the original `w`. Since the interface holds `&w`, the pointer itself points to `w`.

## Key Concepts

- Value type `T` method set: only value-receiver methods
- Pointer type `*T` method set: both value and pointer-receiver methods
- Interfaces holding pointers allow mutation of the original value
