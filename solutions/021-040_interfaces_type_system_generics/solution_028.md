# Problem 028: Interface Embedding and Method Promotion — Solution

## Answer

**Correct: A) hello**

Interface embedding in Go composes method sets: the `ReadWriter` interface embeds both `Reader` and `Writer`, so it requires any implementing type to have both `Read() string` and `Write(s string)` methods. The `*File` type has both methods defined with pointer receivers, so `*File` satisfies `ReadWriter`. When `process(f)` is called with `f` (a `*File`), the function calls `rw.Write("hello")` which sets `f.content` to `"hello"`, and then `rw.Read()` returns `f.content` which is now `"hello"`. The `fmt.Println` call prints "hello". Interface embedding is Go's primary mechanism for interface composition, replacing the inheritance hierarchies found in other languages. The embedded interfaces' method sets are unioned together with no ambiguity since they are purely abstract method declarations.

## Common LLM Mistakes

1. **Predicting ambiguity errors:** LLMs sometimes think that embedding multiple interfaces creates naming conflicts or ambiguity, similar to multiple inheritance problems in other languages. Go interface embedding simply unions the method sets — there's no ambiguity unless two embedded interfaces declare the same method with different signatures, which is not the case here.
2. **Confusing interface embedding with struct embedding:** LLMs may apply struct embedding rules (where field name conflicts cause ambiguity) to interface embedding. Interface embedding has simpler rules: duplicate methods with identical signatures are deduplicated.
3. **Forgetting that pointer receiver methods work through interface:** Some LLMs may worry that calling `Write` and `Read` through the `ReadWriter` interface doesn't properly modify the struct. Since `f` is a `*File`, the pointer receiver methods correctly operate on the same underlying struct.

## Key Concepts

- Interface embedding creates a union of method sets
- A type must implement all methods from all embedded interfaces to satisfy the composite interface
- No explicit declaration is needed — structural typing applies to composed interfaces too
