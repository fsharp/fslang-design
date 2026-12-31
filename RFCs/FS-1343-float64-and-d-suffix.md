# F# RFC FS-1343 - `float64` and the `d`/`D` literal suffix

- [x] [Suggestion #1487](https://github.com/fsharp/fslang-suggestions/issues/1487)
- [x] [Approved in principle](https://github.com/fsharp/fslang-design/pull/800#issuecomment-3852354596) as [section e of #800](https://github.com/fsharp/fslang-design/blob/ba77f3c424ca2cded046a2b2b5c114712c7788b9/RFCs/FS-1150-Literal-inferred-types.md#fs-1150e-float64-type-abbreviation-and-d-literal-suffix)
- [ ] Implementation
- [ ] Discussion

# Summary

Add `float64` as a name for double precision and `d` or `D` as a suffix for its literals.

```fsharp
[<Measure>] type s
let elapsed: float64<s> = 0.5d<s>
```

# Motivation

F# pairs `int` with `int32` and `single` with `float32`. The matching name for `float` is missing. `float32` and `decimal` have suffixes for base-ten numbers. The only `float` suffix, `LF`, specifies a bit pattern.

# Detailed design

Add transparent abbreviations in `Microsoft.FSharp.Core` and an inline conversion alongside `double` in `ExtraTopLevelOperators`.

```fsharp
type float64 = System.Double
type float64<[<Measure>] 'u> = float<'u>

let inline float64 value = double value
```

`Microsoft.FSharp.Linq.Nullable.float64` mirrors `Nullable.double`, including constraints, defaults and null handling. As in [FS-1082](../FSharp-5.0/FS-1082-uint-type-abbreviation.md), ship the conversions with the aliases. Adding the function later would break `float64.MaxValue`. Use `System.Double.MaxValue`.

# Changes to the F# spec

In §3.8 extend `ieee64` as [FS-1080](../FSharp-5.0/FS-1080-float32-without-dot.md) extended `ieee32`.

```fsgrammar
token ieee64 =
    | float
    | (float | int) [Dd]
    | xint 'LF'
```

`1D` and `6.022e23d` follow all existing `ieee64` rules, including rounding, measures, patterns and quotations. `0x1d` and `0x1D` remain integers with value 29.

List the aliases in §§18.1.1 and 18.1.2 and the conversion in §18.2.10.

# Drawbacks

A third name for the same type can fragment style conventions.

# Alternatives

The longer `f64` suffix would depart from the single-letter pattern of `f` and `m`.

# Prior art

C# and Java use `d`/`D`. Rust uses `f64`.

# Compatibility

The suffix initially requires `--langversion:preview`. Older compilers reject it. Unsuffixed literals keep their meaning.

The referenced FSharp.Core supplies the new names independently of [language version](../tooling/FST-1028-langversion%20switch.md). Normal shadowing rules apply to collisions. F# signature metadata can retain `float64`, so consuming such a library with an older FSharp.Core can fail with FS0193.

# Interop

Other languages see `System.Double` in emitted signatures.

# Pragmatics

## Diagnostics

Reuse binary64 literal diagnostics.

## Tooling

Highlight the whole token and complete `float64`. Inferred types can still display as `float`.

## Performance

Literals require no runtime conversion.

## Scaling

Scanning remains linear in token length.

## Culture-aware formatting/parsing

Literal parsing remains culture-invariant.

# Unresolved questions

None.
