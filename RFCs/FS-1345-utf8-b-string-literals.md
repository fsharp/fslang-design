# F# RFC FS-1345 - UTF-8 `B`-suffix string literals

- [x] [Suggestion #1421](https://github.com/fsharp/fslang-suggestions/issues/1421)
- [x] [Approved in principle, #800 section r](https://github.com/fsharp/fslang-design/pull/800#issuecomment-3852354596)
- [ ] Implementation
- [ ] Discussion

# Summary

Encode regular and verbatim `B` strings as UTF-8 at compile time.

# Motivation

A parser can spell a non-ASCII delimiter directly, without writing individual bytes or calling an encoder at runtime.

```fsharp
let isDelimiter (bytes: byte array) =
    match bytes with
    | "é"B -> true   // matches exactly [| 0xC3uy; 0xA9uy |]
    | _ -> false
```

# Detailed design

Apply the existing regular or verbatim string rules first. Reject unpaired UTF-16 surrogates. Encode each Unicode scalar in shortest-form UTF-8, without normalization or replacement. Add no byte-order mark or terminator. Explicit U+FEFF and U+0000 remain data.

| Literal | Bytes (hex) | Reason |
| --- | --- | --- |
| `"\250"B` | `C3 BA` | Decimal escape for U+00FA |
| `@"\n"B` | `5C 6E` | Verbatim backslash |
| `"e\u0301"B` | `65 CC 81` | Combining accent |
| `"\uD83D\uDE00"B` | `F0 9F 98 80` | One surrogate pair |
| `"\uD800"B` | Error | Unpaired high surrogate |

Each evaluation produces a fresh mutable `byte array`, even for `""B`. Quotations and `[<ReflectedDefinition>]` use `NewArray` with the encoded bytes. A constant pattern matches the same bytes by length and content.

# Changes to the F# spec

Replace the ASCII restriction on `bytearray` and `verbatim-bytearray` (§3.5) for expressions (§6.3.1) and patterns (§7.1). Keep the grammar, single-byte character rules, [triple-quoted byte strings](FS-1335-triple-quoted-byte-string.md) and ordinary strings unchanged. Byte strings still cannot be interpolated or used as `[<Literal>]` values or optional defaults.

# Drawbacks

A numeric escape can now produce several bytes.

# Alternatives

A separate suffix would avoid changing existing sources but give byte strings two encodings.

# Prior art

C# `u8` produces a `ReadOnlySpan<byte>`.

# Compatibility

Initially require `--langversion:preview`. ASCII is unchanged. Today F# rejects code units above U+00FF (FS1140) but emits one byte each for U+0080–U+00FF with warning FS1253. Recompiling the latter changes both values and matches even if the warning was suppressed. Use `[| 0xE9uy |]` to retain the old byte for `"é"B`.

# Interop

Older compilers and other .NET languages consume ordinary `System.Byte[]` values. No FSharp.Core change is needed.

# Pragmatics

## Diagnostics

Point to the invalid escape or unpaired surrogate.

## Tooling

Hover can show encoded length alongside the type.

## Performance

Runtime work is allocation and initialization.

## Scaling

Encoding is linear in input length and uses at most three bytes per UTF-16 code unit.

## Culture-aware formatting/parsing

Encoding is independent of locale and system code page.

# Unresolved questions

None.
