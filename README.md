# 🐹 100 Difficult Go Problems for LLMs

A curated collection of **100 challenging Go problems** designed to test and benchmark Large Language Models on deep Go knowledge. Each problem targets subtle language semantics, tricky edge cases, and advanced features that require genuine understanding — not pattern matching.

## 🎯 Purpose

These problems are specifically designed to:
- **Benchmark LLM Go competency** beyond surface-level syntax
- **Expose common LLM failure modes** (wrong channel semantics, incorrect nil interface reasoning, missed closure captures, etc.)
- **Test deep understanding** of goroutines, interfaces, memory model, slices, and language edge cases
- **Provide a standardized evaluation set** for comparing models

## 📊 Difficulty Ratings

| Rating | Description |
|--------|-------------|
| ⭐⭐⭐ | Hard — requires solid intermediate Go knowledge |
| ⭐⭐⭐⭐ | Very Hard — requires advanced understanding of Go semantics |
| ⭐⭐⭐⭐⭐ | Expert — requires deep runtime/spec-level knowledge |

## 📂 Categories

| # | Category | Problems | Focus Areas |
|---|----------|----------|-------------|
| 1 | [Goroutines, Channels & Concurrency](problems/001-020_goroutines_channels_concurrency/) | 001–020 | Channel semantics, select behavior, goroutine lifecycle, closures, scheduling |
| 2 | [Interfaces, Type System & Generics](problems/021-040_interfaces_type_system_generics/) | 021–040 | Nil interfaces, method sets, type assertions, comparable, Go generics |
| 3 | [Memory Model, Sync & Race Conditions](problems/041-060_memory_model_sync_race_conditions/) | 041–060 | Happens-before, data races, sync primitives, atomic operations, sync.Once |
| 4 | [Slices, Maps & Composite Types](problems/061-080_slices_maps_composite_types/) | 061–080 | Slice aliasing, append semantics, map iteration, struct comparison, arrays |
| 5 | [Defer, Panic, Init & Language Semantics](problems/081-100_defer_panic_init_language_semantics/) | 081–100 | Defer evaluation, named returns, panic/recover, iota, shadowing, type conversion |

## 📁 Repository Structure

Problems and solutions are kept in **separate parallel directories** so you can present problems to an LLM without leaking answers:

```
quiz-go/
├── problems/                              # Questions only (no answers)
│   ├── 001-020_goroutines_channels_concurrency/
│   │   ├── problem_001.md  …  problem_020.md
│   ├── 021-040_interfaces_type_system_generics/
│   ├── 041-060_memory_model_sync_race_conditions/
│   ├── 061-080_slices_maps_composite_types/
│   └── 081-100_defer_panic_init_language_semantics/
│
└── solutions/                             # Answers + explanations
    ├── 001-020_goroutines_channels_concurrency/
    │   ├── solution_001.md  …  solution_020.md
    ├── 021-040_interfaces_type_system_generics/
    ├── 041-060_memory_model_sync_race_conditions/
    ├── 061-080_slices_maps_composite_types/
    └── 081-100_defer_panic_init_language_semantics/
```

## 📋 File Format

**Problem files** (`problems/*/problem_NNN.md`):
```
# Problem NNN: Title
**Difficulty / Category / Tags**
## Problem Statement  (code snippet)
## Question
## Options  (A–D, multiple choice)
```

**Solution files** (`solutions/*/solution_NNN.md`):
```
# Problem NNN: Title — Solution
## Answer  (correct option + detailed explanation)
## Common LLM Mistakes  (known failure modes)
## Key Concepts  (Go concepts tested)
```

## 🚀 Quick Start

Browse the [problem index](#problem-index) below, or dive into a category folder. Solutions are in the matching `solutions/` subdirectory.

---

## Problem Index

<!-- INDEX_START -->

### Category 1: Goroutines, Channels & Concurrency (001–020)

| # | Problem | Difficulty |
|---|---------|------------|
| 001 | [The Loop Variable Trap](problems/001-020_goroutines_channels_concurrency/problem_001.md) | ⭐⭐⭐ |
| 002 | [Unbuffered Channel Deadlock](problems/001-020_goroutines_channels_concurrency/problem_002.md) | ⭐⭐⭐ |
| 003 | [Sending on a Closed Channel](problems/001-020_goroutines_channels_concurrency/problem_003.md) | ⭐⭐⭐⭐ |
| 004 | [Receiving from a Closed Channel](problems/001-020_goroutines_channels_concurrency/problem_004.md) | ⭐⭐⭐ |
| 005 | [Nil Channel in Select](problems/001-020_goroutines_channels_concurrency/problem_005.md) | ⭐⭐⭐⭐ |
| 006 | [Select with Multiple Ready Cases](problems/001-020_goroutines_channels_concurrency/problem_006.md) | ⭐⭐⭐⭐ |
| 007 | [Select with Default and Goroutine Timing](problems/001-020_goroutines_channels_concurrency/problem_007.md) | ⭐⭐⭐ |
| 008 | [Range Over Channel](problems/001-020_goroutines_channels_concurrency/problem_008.md) | ⭐⭐⭐ |
| 009 | [Directional Channel Subtyping](problems/001-020_goroutines_channels_concurrency/problem_009.md) | ⭐⭐⭐⭐ |
| 010 | [Buffered Channel Ordering and Capacity](problems/001-020_goroutines_channels_concurrency/problem_010.md) | ⭐⭐⭐ |
| 011 | [WaitGroup Add/Done/Wait Ordering Bug](problems/001-020_goroutines_channels_concurrency/problem_011.md) | ⭐⭐⭐⭐ |
| 012 | [Goroutine Closure Over Shared Mutable State](problems/001-020_goroutines_channels_concurrency/problem_012.md) | ⭐⭐⭐⭐ |
| 013 | [Channel of Channels Pattern](problems/001-020_goroutines_channels_concurrency/problem_013.md) | ⭐⭐⭐⭐ |
| 014 | [Context Cancellation and Goroutine Cleanup](problems/001-020_goroutines_channels_concurrency/problem_014.md) | ⭐⭐⭐⭐ |
| 015 | [Goroutine Leak with Unread Channel](problems/001-020_goroutines_channels_concurrency/problem_015.md) | ⭐⭐⭐⭐ |
| 016 | [Select with Timer.C and Ticker.C](problems/001-020_goroutines_channels_concurrency/problem_016.md) | ⭐⭐⭐⭐ |
| 017 | [Once.Do Concurrency Semantics](problems/001-020_goroutines_channels_concurrency/problem_017.md) | ⭐⭐⭐⭐⭐ |
| 018 | [Channel Close Broadcast Pattern](problems/001-020_goroutines_channels_concurrency/problem_018.md) | ⭐⭐⭐⭐ |
| 019 | [Goroutine Scheduling with runtime.Gosched](problems/001-020_goroutines_channels_concurrency/problem_019.md) | ⭐⭐⭐⭐⭐ |
| 020 | [Select with Nil/Closed Channel Interaction](problems/001-020_goroutines_channels_concurrency/problem_020.md) | ⭐⭐⭐⭐⭐ |

### Category 2: Interfaces, Type System & Generics (021–040)

| # | Problem | Difficulty |
|---|---------|------------|
| 021 | [Nil Interface vs Nil Concrete Value](problems/021-040_interfaces_type_system_generics/problem_021.md) | ⭐⭐⭐⭐ |
| 022 | [Pointer Receiver vs Value Receiver and Interface Satisfaction](problems/021-040_interfaces_type_system_generics/problem_022.md) | ⭐⭐⭐⭐ |
| 023 | [Type Assertion Panic vs Comma-Ok](problems/021-040_interfaces_type_system_generics/problem_023.md) | ⭐⭐⭐ |
| 024 | [Type Switch Fallthrough](problems/021-040_interfaces_type_system_generics/problem_024.md) | ⭐⭐⭐⭐ |
| 025 | [Empty Interface (any) and Comparison](problems/021-040_interfaces_type_system_generics/problem_025.md) | ⭐⭐⭐⭐ |
| 026 | [Implicit Interface Satisfaction](problems/021-040_interfaces_type_system_generics/problem_026.md) | ⭐⭐⭐ |
| 027 | [Error Interface Custom Implementation](problems/021-040_interfaces_type_system_generics/problem_027.md) | ⭐⭐⭐ |
| 028 | [Interface Embedding and Method Promotion](problems/021-040_interfaces_type_system_generics/problem_028.md) | ⭐⭐⭐⭐ |
| 029 | [Method Sets: Pointer vs Value Receiver Difference](problems/021-040_interfaces_type_system_generics/problem_029.md) | ⭐⭐⭐⭐ |
| 030 | [Interface Value Internal Representation](problems/021-040_interfaces_type_system_generics/problem_030.md) | ⭐⭐⭐⭐⭐ |
| 031 | [Comparable Interface Values in Maps](problems/021-040_interfaces_type_system_generics/problem_031.md) | ⭐⭐⭐⭐⭐ |
| 032 | [Generic Type Constraint with ~](problems/021-040_interfaces_type_system_generics/problem_032.md) | ⭐⭐⭐⭐ |
| 033 | [Generic Function Type Inference](problems/021-040_interfaces_type_system_generics/problem_033.md) | ⭐⭐⭐⭐ |
| 034 | [Comparable Constraint with Generics](problems/021-040_interfaces_type_system_generics/problem_034.md) | ⭐⭐⭐⭐⭐ |
| 035 | [Generic Type Instantiation with Struct Literals](problems/021-040_interfaces_type_system_generics/problem_035.md) | ⭐⭐⭐⭐ |
| 036 | [Interface with Unexported Methods](problems/021-040_interfaces_type_system_generics/problem_036.md) | ⭐⭐⭐⭐⭐ |
| 037 | [Type Assertion on Concrete Type](problems/021-040_interfaces_type_system_generics/problem_037.md) | ⭐⭐⭐ |
| 038 | [Stringer Interface and fmt.Println](problems/021-040_interfaces_type_system_generics/problem_038.md) | ⭐⭐⭐ |
| 039 | [Interface Satisfaction with Embedded Struct Methods](problems/021-040_interfaces_type_system_generics/problem_039.md) | ⭐⭐⭐⭐ |
| 040 | [Generic Constraints Union and Interface Embedding](problems/021-040_interfaces_type_system_generics/problem_040.md) | ⭐⭐⭐⭐⭐ |

### Category 3: Memory Model, Sync & Race Conditions (041–060)

| # | Problem | Difficulty |
|---|---------|------------|
| 041 | [Data Race on Shared Counter](problems/041-060_memory_model_sync_race_conditions/problem_041.md) | ⭐⭐⭐ |
| 042 | [Mutex Lock/Unlock Ordering with Defer](problems/041-060_memory_model_sync_race_conditions/problem_042.md) | ⭐⭐⭐⭐ |
| 043 | [sync.Map vs Regular Map Under Concurrency](problems/041-060_memory_model_sync_race_conditions/problem_043.md) | ⭐⭐⭐⭐ |
| 044 | [Concurrent Map Read/Write Fatal Error](problems/041-060_memory_model_sync_race_conditions/problem_044.md) | ⭐⭐⭐⭐ |
| 045 | [RWMutex Reader/Writer Semantics](problems/041-060_memory_model_sync_race_conditions/problem_045.md) | ⭐⭐⭐⭐ |
| 046 | [WaitGroup Reuse After Wait Returns](problems/041-060_memory_model_sync_race_conditions/problem_046.md) | ⭐⭐⭐⭐⭐ |
| 047 | [sync.Pool GC Behavior](problems/041-060_memory_model_sync_race_conditions/problem_047.md) | ⭐⭐⭐⭐ |
| 048 | [Atomic Load/Store vs Mutex for Single Values](problems/041-060_memory_model_sync_race_conditions/problem_048.md) | ⭐⭐⭐⭐ |
| 049 | [Race Condition on Interface Value Assignment](problems/041-060_memory_model_sync_race_conditions/problem_049.md) | ⭐⭐⭐⭐⭐ |
| 050 | [Happens-Before with Channel Operations](problems/041-060_memory_model_sync_race_conditions/problem_050.md) | ⭐⭐⭐⭐ |
| 051 | [sync.Cond Signal vs Broadcast](problems/041-060_memory_model_sync_race_conditions/problem_051.md) | ⭐⭐⭐⭐⭐ |
| 052 | [atomic.Value Type Consistency Requirement](problems/041-060_memory_model_sync_race_conditions/problem_052.md) | ⭐⭐⭐⭐⭐ |
| 053 | [Double-Checked Locking Patterns in Go](problems/041-060_memory_model_sync_race_conditions/problem_053.md) | ⭐⭐⭐⭐⭐ |
| 054 | [Mutex is Not Reentrant](problems/041-060_memory_model_sync_race_conditions/problem_054.md) | ⭐⭐⭐⭐ |
| 055 | [Race on Slice Header](problems/041-060_memory_model_sync_race_conditions/problem_055.md) | ⭐⭐⭐⭐ |
| 056 | [sync.Once Blocks Until Completion](problems/041-060_memory_model_sync_race_conditions/problem_056.md) | ⭐⭐⭐⭐ |
| 057 | [Memory Ordering and Goroutine Visibility](problems/041-060_memory_model_sync_race_conditions/problem_057.md) | ⭐⭐⭐⭐⭐ |
| 058 | [runtime.SetFinalizer Ordering](problems/041-060_memory_model_sync_race_conditions/problem_058.md) | ⭐⭐⭐⭐⭐ |
| 059 | [Channel Happens-Before: Buffered vs Unbuffered](problems/041-060_memory_model_sync_race_conditions/problem_059.md) | ⭐⭐⭐⭐ |
| 060 | [Atomic Operations and the Memory Model](problems/041-060_memory_model_sync_race_conditions/problem_060.md) | ⭐⭐⭐⭐⭐ |

### Category 4: Slices, Maps & Composite Types (061–080)

| # | Problem | Difficulty |
|---|---------|------------|
| 061 | [Slice Append and Capacity Growth](problems/061-080_slices_maps_composite_types/problem_061.md) | ⭐⭐⭐ |
| 062 | [Slice Aliasing After Append Within Capacity](problems/061-080_slices_maps_composite_types/problem_062.md) | ⭐⭐⭐⭐ |
| 063 | [Nil Slice vs Empty Slice](problems/061-080_slices_maps_composite_types/problem_063.md) | ⭐⭐⭐ |
| 064 | [Reslicing Beyond Length But Within Capacity](problems/061-080_slices_maps_composite_types/problem_064.md) | ⭐⭐⭐⭐ |
| 065 | [Slice Memory Leak via Sub-Slice](problems/061-080_slices_maps_composite_types/problem_065.md) | ⭐⭐⭐⭐ |
| 066 | [Map Iteration Order is Random](problems/061-080_slices_maps_composite_types/problem_066.md) | ⭐⭐⭐ |
| 067 | [Map Delete During Iteration](problems/061-080_slices_maps_composite_types/problem_067.md) | ⭐⭐⭐⭐ |
| 068 | [Map Insert During Iteration](problems/061-080_slices_maps_composite_types/problem_068.md) | ⭐⭐⭐⭐⭐ |
| 069 | [Map Value Struct Modification Trap](problems/061-080_slices_maps_composite_types/problem_069.md) | ⭐⭐⭐⭐ |
| 070 | [Array Value Semantics](problems/061-080_slices_maps_composite_types/problem_070.md) | ⭐⭐⭐ |
| 071 | [Slice Header Size and Copy Semantics](problems/061-080_slices_maps_composite_types/problem_071.md) | ⭐⭐⭐⭐ |
| 072 | [String to Byte Slice Conversion Copies](problems/061-080_slices_maps_composite_types/problem_072.md) | ⭐⭐⭐ |
| 073 | [Struct Comparability Rules](problems/061-080_slices_maps_composite_types/problem_073.md) | ⭐⭐⭐⭐ |
| 074 | [Struct Padding and unsafe.Sizeof](problems/061-080_slices_maps_composite_types/problem_074.md) | ⭐⭐⭐⭐⭐ |
| 075 | [Slice Full Slice Expression (Three-Index Slice)](problems/061-080_slices_maps_composite_types/problem_075.md) | ⭐⭐⭐⭐ |
| 076 | [Copy Function Behavior](problems/061-080_slices_maps_composite_types/problem_076.md) | ⭐⭐⭐ |
| 077 | [Map Zero Value Access](problems/061-080_slices_maps_composite_types/problem_077.md) | ⭐⭐⭐ |
| 078 | [Slice of Structs vs Slice of Pointers](problems/061-080_slices_maps_composite_types/problem_078.md) | ⭐⭐⭐⭐ |
| 079 | [Map with Slice Key](problems/061-080_slices_maps_composite_types/problem_079.md) | ⭐⭐⭐ |
| 080 | [Multi-Dimensional Slice and Shared Backing Arrays](problems/061-080_slices_maps_composite_types/problem_080.md) | ⭐⭐⭐⭐⭐ |

### Category 5: Defer, Panic, Init & Language Semantics (081–100)

| # | Problem | Difficulty |
|---|---------|------------|
| 081 | [Defer Argument Evaluation at Call Time](problems/081-100_defer_panic_init_language_semantics/problem_081.md) | ⭐⭐⭐⭐ |
| 082 | [Defer LIFO Order](problems/081-100_defer_panic_init_language_semantics/problem_082.md) | ⭐⭐⭐ |
| 083 | [Named Return Values with Defer](problems/081-100_defer_panic_init_language_semantics/problem_083.md) | ⭐⭐⭐⭐ |
| 084 | [Panic and Recover in Deferred Function](problems/081-100_defer_panic_init_language_semantics/problem_084.md) | ⭐⭐⭐⭐ |
| 085 | [Recover Does Not Stop Other Deferred Functions](problems/081-100_defer_panic_init_language_semantics/problem_085.md) | ⭐⭐⭐⭐ |
| 086 | [Panic with Runtime Error vs Explicit Panic](problems/081-100_defer_panic_init_language_semantics/problem_086.md) | ⭐⭐⭐⭐⭐ |
| 087 | [Init Function Ordering](problems/081-100_defer_panic_init_language_semantics/problem_087.md) | ⭐⭐⭐⭐ |
| 088 | [Init Function Side Effects and Blank Import](problems/081-100_defer_panic_init_language_semantics/problem_088.md) | ⭐⭐⭐⭐ |
| 089 | [Iota in Const Blocks](problems/081-100_defer_panic_init_language_semantics/problem_089.md) | ⭐⭐⭐ |
| 090 | [Iota with Blank Identifier and Expressions](problems/081-100_defer_panic_init_language_semantics/problem_090.md) | ⭐⭐⭐⭐ |
| 091 | [Variable Shadowing with := in Inner Scope](problems/081-100_defer_panic_init_language_semantics/problem_091.md) | ⭐⭐⭐⭐ |
| 092 | [Short Variable Declaration Requires One New Variable](problems/081-100_defer_panic_init_language_semantics/problem_092.md) | ⭐⭐⭐⭐ |
| 093 | [Type Conversion vs Type Assertion](problems/081-100_defer_panic_init_language_semantics/problem_093.md) | ⭐⭐⭐ |
| 094 | [Integer Overflow Wraps Silently](problems/081-100_defer_panic_init_language_semantics/problem_094.md) | ⭐⭐⭐⭐ |
| 095 | [String Immutability and Byte Indexing](problems/081-100_defer_panic_init_language_semantics/problem_095.md) | ⭐⭐⭐⭐ |
| 096 | [Rune Iteration vs Byte Iteration](problems/081-100_defer_panic_init_language_semantics/problem_096.md) | ⭐⭐⭐⭐ |
| 097 | [Fallthrough in Switch](problems/081-100_defer_panic_init_language_semantics/problem_097.md) | ⭐⭐⭐⭐ |
| 098 | [Switch with No Condition](problems/081-100_defer_panic_init_language_semantics/problem_098.md) | ⭐⭐⭐ |
| 099 | [Goto and Variable Declaration Restrictions](problems/081-100_defer_panic_init_language_semantics/problem_099.md) | ⭐⭐⭐⭐⭐ |
| 100 | [The Ultimate Go Quiz — Multiple Subtle Features Combined](problems/081-100_defer_panic_init_language_semantics/problem_100.md) | ⭐⭐⭐⭐⭐ |

<!-- INDEX_END -->

## 📄 License

MIT License — free to use for benchmarking, research, and education.
