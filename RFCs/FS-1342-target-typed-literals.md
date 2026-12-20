# F# RFC FS-1342 - Contextual typing for numeric literals

- [x] [Numeric part of suggestion #1421](https://github.com/fsharp/fslang-suggestions/issues/1421)
- [x] [Approved in principle, #800 section a, levels 1–2](https://github.com/fsharp/fslang-design/pull/800#issuecomment-3852354596)
- [ ] Implementation
- [ ] Discussion

# Summary

Allow an unsuffixed numeric literal to take a known target type at a .NET call site or explicit type annotation when ordinary checking fails.

```fsharp
let root = System.MathF.Sqrt(2.0)
let alpha: byte = 255
```

# Motivation

The suffixes in `2.0f` and `255uy` repeat known types. `op_Implicit` needs a typed value. Reading the original digits lets the compiler check range and round directly to the target precision.

# Detailed design

## Where the target comes from

1. At a .NET method, constructor, indexer, property setter or known delegate invocation, use the parameter type for positional, named and supplied optional arguments.
2. At an explicit expression, binding or return annotation, use the annotated type.

Both contexts pass the target through parentheses and result branches of `if`, `match` and `try`. When ordinary list or array checking passes on a known element type, apply it to numeric literals as in `let bytes: byte array = [|0; 255|]`. The enclosing expression gains no conversion.

Propagation stops at local bindings, lambdas, calls, pipelines, computation expressions and operators. Ordinary curried F# application supplies no target. Without a target, `1` and `1.0` still default to `int` and `float` regardless of later uses.

## Checking order

Apply ordinary rules first, including [FS-1093](../FSharp-6.0/FS-1093-additional-conversions.md) upcasts, conversions from `int32` to `int64`, `nativeint` or `float`, and `op_Implicit`. If **any** overload applies, keep the ordinary winner or ambiguity. Thus `M(1)` still selects `M(int64)` over `M(byte)`.

Otherwise retry only the failing literals. Discard candidates whose targets are not fully determined by the signature, explicit type arguments and arguments that need no retry. For `Id<'T>(x: 'T)`, `Id(1)` still infers `int` and `Id<byte>(1)` supplies the target `byte`. No new constraint participates in generalization or statically resolved type parameter lookup.

## Numeric interpretation

Expand aliases. A suffix fixes the source type and prevents reinterpretation.

| Form | Targets |
| --- | --- |
| Integer or floating point | `float32`, `float`, `decimal` |
| Integer only | `sbyte`, `byte`, `int16`, `uint16`, `int32`, `uint32`, `int64`, `uint64`, `nativeint`, `unativeint`, `bigint` |

If a literal overflows its default type, try the known target before reporting overflow. Parse the original digits, separators, exponent and adjacent unary sign using the target's literal rules for range, rounding, underflow and units of measure. Thus `2_147_483_648` fits `int64` and `-128` fits `sbyte`. Both `256` and `-1` fail for `byte` at compile time.

For binary, octal and hexadecimal integers use the target's signed or unsigned rules, or the equivalent base-ten value for `bigint`, floating point and `decimal`. Floating-point bit patterns still require a suffix. Ordinary widening in `let n: int64 = 0xFFFFFFFF` still gives `-1L`.

Contextual `bigint` uses FSharp.Core's `NumericLiteralI` translation for the corresponding `I` literal and cannot be a .NET constant. No other `NumericLiteralX` lookup, nullable lifting, enum construction or chaining through `op_Implicit` is added. Annotated `[<Literal>]` bindings require valid literal types. Numeric patterns are unchanged.

## Overload ties

After the retry, apply ordinary better-member rules. For remaining ties compare corresponding literals. Prefer a literal's default type. Between other targets prefer the source of a one-way implicit conversion under ordinary F# rules. Otherwise neither is preferred.

Require one candidate that is better than each rival in at least one position and worse in none. With only `M(byte)` and `M(uint16)`, `M(1)` is ambiguous and `M(256)` selects `M(uint16)`.

## Quotations

Select the target before quoting. Quotations and `[<ReflectedDefinition>]` use the selected literal's existing form, including the `I` call for contextual `bigint`. Preserve existing `op_Implicit` calls.

# Changes to the F# spec

Specify target propagation and parsing in §§6.1 and 6.3.1, overload selection in §14.4 and quotation forms in §6.8.

# Drawbacks

Extracting a literal into a separate binding can require an annotation.

# Alternatives

Explicit suffixes keep the type visible at every use. Allowing arbitrary expressions would require a policy for narrowing values of unknown range.

# Prior art

[C# constant expression conversions](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/conversions#10211-implicit-constant-expression-conversions) also check the destination range. This proposal is limited to literals.

# Compatibility

Initially require `--langversion:preview`. Older compilers reject the added cases. Adding an overload can change the winner or introduce ambiguity for calls that rely on the fallback.

# Interop

Older tools can consume the emitted constants and calls. No FSharp.Core addition is required.

# Pragmatics

## Diagnostics

Report missing targets, invalid forms and range errors at the literal. Show competing targets on ambiguity. Keep FS-1093 warnings. A separate opt-in warning flags non-default call-site targets chosen by the fallback. Explicit annotations suppress it.

## Tooling

FSharp.Compiler.Service exposes the selected numeric type and overload for hover and navigation. Preserve necessary annotations on extraction.

## Performance

The compiler emits no runtime narrowing conversion.

## Scaling

Cache each literal's interpretation per target. Comparing tied candidates pairwise is quadratic in their number.

## Culture-aware formatting/parsing

Numeric parsing remains culture-invariant.

# Unresolved questions

None.
