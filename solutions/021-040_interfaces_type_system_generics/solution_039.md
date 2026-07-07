# Problem 039: Interface Satisfaction with Embedded Struct Methods — Solution

## Answer

**Correct: A) base: started**

When a struct embeds another struct, the embedded struct's methods are "promoted" to the outer struct. `Server` embeds `Base`, so all of `Base`'s methods become part of `Server`'s method set. Since `Base` has a value-receiver method `Log(msg string)`, this method is promoted to `Server`. The method set of `Server` now includes `Log(msg string)`, which satisfies the `Logger` interface. The assignment `var l Logger = Server{}` is valid because `Server` (through promotion) has the `Log` method. When `l.Log("started")` is called, it invokes the promoted `Base.Log` method, which prints "base: started". This is Go's composition-over-inheritance model: rather than inheriting from a base class, `Server` composes a `Base` value and gains its methods through promotion. The promoted method receives the embedded `Base` value as its receiver, not the outer `Server` value.

## Common LLM Mistakes

1. **Thinking embedding doesn't promote methods for interface satisfaction:** LLMs sometimes believe that promoted methods only work for direct calls but not for interface satisfaction. In Go, promoted methods are fully part of the outer type's method set and count toward interface satisfaction.
2. **Predicting a nil pointer dereference:** Some LLMs worry that the embedded `Base` is somehow nil. When `Server{}` is created, the embedded `Base` is initialized to its zero value `Base{}`, which is a valid non-nil struct value. Only embedded pointer types can be nil.
3. **Expecting Server-specific behavior:** LLMs may predict that the method call resolves differently because it's called through `Server`, expecting some form of virtual dispatch. Go's promoted methods simply delegate to the embedded type's method with the embedded value as receiver.

## Key Concepts

- Struct embedding promotes the embedded type's methods to the outer type
- Promoted methods are part of the outer type's method set for interface satisfaction
- The promoted method receives the embedded value as its receiver, not the outer struct
