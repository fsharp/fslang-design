# F# RFC FS-1342 - Contextual numeric and collection literals

- [x] [Suggestion #1421](https://github.com/fsharp/fslang-suggestions/issues/1421)
- [x] [Approved in principle, #800 section a, levels 1–2](https://github.com/fsharp/fslang-design/pull/800#issuecomment-3852354596)
- [ ] Implementation
- [ ] Discussion

# Summary

Extend [FS-1093](../FSharp-6.0/FS-1093-additional-conversions.md) with a last-resort conversion for literals with a known target type.

```fsharp
type Texture =
    static member Upload(data: System.ReadOnlySpan<byte>, opacity: float32) = ()

Texture.Upload([0; 255], 0.75)
let data: byte array = [0; 255]
```

# Motivation

`op_Implicit` needs a source value. Reading the literal directly lets the compiler range-check bytes and build a span without allocating a list.

# Detailed design

## Context and checking order

1. At a .NET method, constructor, indexer, property setter or known delegate invocation, use the parameter type for positional, named and supplied optional arguments.
2. At an explicit expression, binding or return annotation, use the annotated type.

Either target propagates through parentheses and result branches of `if`, `match` and `try`. It stops at local bindings, lambdas, calls, pipelines, computation expressions and operators. Ordinary curried F# application supplies no target.

Check ordinary conversions first, including upcasts, `int32` to `int64`, `nativeint` or `float`, and `op_Implicit`. Keep successful checks. If **any** overload applies, retain the ordinary winner or ambiguity. Thus `M(1)` still selects `M(int64)` over `M(byte)`.

Otherwise retry only the mismatches. For each candidate, the signature, explicit type arguments and non-contextual arguments must fully determine the literal's target. Thus `M([1])` cannot supply `'T` for `M(ReadOnlySpan<'T>)`.

No new constraint participates in generalization or statically resolved type parameter lookup. Without context `1`, `1.0` and `[1]` still give `int`, `float` and `int list` regardless of later uses.

## Numbers

Expand aliases. Only unsuffixed literals qualify.

| Form | Targets |
| --- | --- |
| Integer or floating point | `float32`, `float`, `decimal` |
| Integer only | `sbyte`, `byte`, `int16`, `uint16`, `int32`, `uint32`, `int64`, `uint64`, `nativeint`, `unativeint`, `bigint` |

Parse the original digits, separators, exponent and adjacent unary sign for the target before diagnosing overflow. Apply its explicit literal rules for range, rounding, underflow and units of measure. `-128` fits `sbyte`. `256` and `-1` fail for `byte` at compile time.

For binary, octal and hexadecimal integers use the target's signed or unsigned rules, or the equivalent base-ten value for `bigint`, floating point and `decimal`. Floating-point bit patterns still require a suffix.

Contextual `bigint` uses FSharp.Core's `NumericLiteralI` translation for the corresponding `I` literal and cannot be a .NET constant. No other `NumericLiteralX` lookup, nullable lifting, enum construction or chaining through `op_Implicit` is added. Annotated `[<Literal>]` bindings require valid literal types. Numeric patterns are unchanged.

## Collections

Allow `[]` and bracket lists of elements, `yield` and `yield!` under the existing [implicit yield rules](../FSharp-4.7/FS-1069-implicit-yields.md). Ranges, collection-level bindings and control flow such as `for` retain their current meaning. Even `[]` requires a unique element type `T`.

| Target | Construction |
| --- | --- |
| `T array`, `Span<T>`, `ReadOnlySpan<T>` | One-dimensional storage, fresh when writable |
| Type with `CollectionBuilderAttribute` | Call the named factory once after collecting the elements |
| Constructible enumerable | Construct once before evaluating elements, then `Add` each value as it arrives |
| `ICollection<T>`, `IList<T>` | A fresh `System.Collections.Generic.List<T>` |
| `IEnumerable<T>`, `IReadOnlyCollection<T>`, `IReadOnlyList<T>` | As if by `System.Array.AsReadOnly` on a private array |

For builders and constructible targets, `T` is the iteration variable type in an F# `for ... in` over the target. Check elements against `T` recursively. The iteration type of each `yield!` source must convert to `T` by ordinary rules.

**Builders** take precedence over `Add`. Consider only accessible static methods declared directly on the non-generic builder class or struct. Filter by the attribute's method name and the target's generic arity. Apply the target's type arguments in order. Exactly one method must take a single `ReadOnlySpan<T>` by value and return a result convertible to the target by identity, implicit reference or boxing. An invalid builder is an error.

**Constructible classes or structs** must implement `System.Collections.IEnumerable` and have an accessible parameterless constructor. Prefer an applicable `capacity: int` constructor for statically known length. Non-empty input requires an accessible instance or extension `Add` applicable to one `T`.

Evaluate each element or spread source once, left to right. Finish enumerating each `yield!`, including required disposal, before the next expression. Unknown lengths are allowed. Counting and buffering must preserve effects, exceptions and aliasing.

```fsharp
let shared = [|0|]
let mutate n = shared[0] <- n; shared
let values: int array = [yield! mutate 1; yield! mutate 2] // [|1; 2|]
```

## Escape scope

Every directly constructed span is scoped to its enclosing declaration block, even for empty or constant input. Allow local use and direct calls. Reject return, capture or storage beyond the block regardless of backing storage.

For byref-like results, apply [FS-1053](../FSharp-4.5/FS-1053-span.md) to a builder call with that block-scoped span, or take the narrowest scope allowed by the constructor and all `Add` calls.

## Overload ties

After ordinary better-member rules, compare arguments, recursively comparing elements and spread conversions. A candidate must be better on at least one argument and worse on none to win a comparison.

- Prefer a number's default type. Between other numeric targets prefer the source of a one-way implicit conversion. `M(byte)` and `M(uint16)` alone leave `M(1)` ambiguous.
- For equal element types prefer `ReadOnlySpan<T>` to `Span<T>` and either span to an array or listed interface. Between non-span targets prefer the source of a one-way implicit conversion.

Require a unique winner over all rivals.

## Quotations

Select the target before quoting. Quotations and `[<ReflectedDefinition>]` use the selected numeric literal's existing form, including the `I` call for `bigint`. Reject contextual collections with byref-like results. Otherwise quote the selected construction with existing arrays, bindings, loops, disposal, constructors and calls. A factory's span argument can wrap a fresh array. Preserve order and freshness without retargeting.

# Changes to the F# spec

Extend expression checking (§6.1), constants and lists (§§6.3.1, 6.3.3, 6.3.13), quotations (§6.8) and method application (§14.4).

# Drawbacks

Extracting a literal into a binding can require an annotation. Brackets can hide effectful constructors or builders.

# Alternatives

Explicit factories handle full sequence expressions. Moving interface mappings into FSharp.Core would require a discovery rule because that library cannot attach builder attributes to framework interfaces.

# Prior art

[C# collection expressions](https://github.com/dotnet/csharplang/blob/main/proposals/csharp-12.0/collection-expressions.md) supply the construction protocols.

# Compatibility

Initially require `--langversion:preview`. Older compilers reject the added cases. New overloads can change calls that rely on contextual checking.

# Interop

Older tools can consume the emitted .NET operations on a compatible framework. No FSharp.Core addition is required.

# Pragmatics

## Diagnostics

Identify missing targets, invalid numbers, elements, spreads, builders and escapes. Show competing targets on ambiguity. Keep FS-1093 warnings. For new conversions, an opt-in warning flags non-default numeric or non-list collection targets at call sites. Explicit annotations suppress it.

## Tooling

FSharp.Compiler.Service exposes targets, element types, overloads and construction members for hover and navigation. Preserve annotations on extraction.

## Performance

Numbers need no runtime narrowing. Collection work is linear in elements consumed plus user code. Stack allocation is optional.

## Scaling

Cache conversions and builder checks per target. Compare tied candidates pairwise.

## Culture-aware formatting/parsing

Numeric parsing remains culture-invariant.

# Unresolved questions

Should FSharp.Core supply the interface factories? Should targets beyond the [approved array example](https://github.com/fsharp/fslang-suggestions/issues/1421#issuecomment-3852444740) move to a separate RFC for [#1086](https://github.com/fsharp/fslang-suggestions/issues/1086)?
