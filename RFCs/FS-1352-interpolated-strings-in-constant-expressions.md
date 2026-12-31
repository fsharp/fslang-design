# F# RFC FS-1352 - Interpolated strings in constant expressions

The design suggestion [Support (a subset of) interpolated strings in Attribute parameters](https://github.com/fsharp/fslang-suggestions/issues/1347) has been marked "approved in principle". This RFC covers the detailed proposal for this suggestion.

- [x] [Suggestion](https://github.com/fsharp/fslang-suggestions/issues/1347)
- [x] Approved in principle
- [ ] [Implementation](https://github.com/dotnet/fsharp/pull/20753), [amendment](https://github.com/dotnet/fsharp/pull/20754)
- [x] [Discussion](https://github.com/fsharp/fslang-design/discussions/854)

# Summary

An interpolated string is a constant expression when each hole is a non-null constant string, integer, decimal, character, Boolean, or a `float` from a subset that prints the same on every .NET runtime, with no alignment and no format specifier other than a bare `%s`, `%d`, `%i`, `%c` or `%M`. The compiler evaluates it to the text that the same expression gives at run time. `[<Literal>]` values, attribute arguments and type provider static arguments can then use interpolation, as they already use `+`.

# Motivation

F# accepts `+` concatenation of string constants, and interpolated strings without holes, as constant expressions. It rejects the same text written with holes:

```fsharp
[<Literal>]
let Root = "api/v2"

[<Literal>]
let Items = Root + "/items"     // OK
[<Literal>]
let Items2 = $"{Root}/items"    // error FS0267: This is not a valid constant expression or custom attribute value

[<Obsolete($"Use {nameof getItemV2} instead")>]    // error FS0267
let getItem id = getItemV2 id
```

The `[<Obsolete>]` message is the use case of the suggestion. `+` is harder to read when the text has several holes.

# Detailed design

## Constant interpolated strings

An interpolated string is a *constant interpolated string* when each hole obeys all of these rules:

1. The hole has no alignment (`{e,8}`) and no format specifier (`{e:N2}`, `%x{e}`), except a bare `%s` on a `string` hole, `%d` or `%i` on an integer hole, `%c` on a `char` hole and `%M` on a `decimal` hole. These give the same text as `{e}`; `%b` gives `true` where `{e}` gives `True`, and flags, widths and precisions change the text.
2. The hole expression is a constant expression of type `string`, `decimal`, `char`, `bool`, `float` or an integer type: `sbyte`, `byte`, `int16`, `uint16`, `int32`, `uint32`, `int64` or `uint64`. A numeric type can have a unit of measure: `{5<m>}` gives `5`. A `string` value is not `null`. A `float` value qualifies under the rule in [Float holes](#float-holes).

The rules apply to all interpolated string forms: `$"..."`, `$@"..."`, `$"""..."""` and `$$"""..."""`. A constant interpolated string has type `string` and is a constant expression. So it can be an operand of `+` or a hole of another constant interpolated string. Interpolated strings without holes are constant expressions already and do not change.

## Value

The value is the concatenation of the text fragments and the hole texts, in source order. The text fragments use the run-time escape rules (`{{`, `}}` and `%%`, or their `$$` forms). A `string` hole contributes its value. Any other hole contributes the text that `string` gives for it: `{-12}`, `{1.50m}`, `{'x'}`, `{true}` and `{100.0}` give `-12`, `1.50`, `x`, `True` and `100`. The F# 11 compiler ([dotnet/fsharp#19971](https://github.com/dotnet/fsharp/pull/19971)) also uses `string` for these holes at run time. So the value does not depend on culture, and it is the one that the same expression gives at run time:

```fsharp
[<Literal>]
let Items = $"{Root}/items"          // "api/v2/items"

[<Literal>]
let ApiVersion = 2

[<Literal>]
let Versioned = $"api/v%d{ApiVersion}{'-'}{true}"   // "api/v2-True"

[<Literal>]
let ItemById = $"{Items}/{{id}}"     // "api/v2/items/{id}", a route template

[<Literal>]
let CountFormat = $"{Items}: %%d"    // "api/v2/items: %d", usable as a printf format
```

## Float holes

A `float` prints differently on .NET Framework, which gives 15 significant digits, and on .NET Core 3.0 and later, which give the shortest text that reads back, and the two switch to exponent notation at different magnitudes: `0.1 + 0.2` is `0.3` and `0.30000000000000004`, `-0.0` is `0` and `-0`. A `float` hole is constant only in a subset of the cases where both print the same text, that is when:

- the value is positive zero, or its magnitude is from 0.0001 up to but excluding 10^15;
- it is the double nearest to a decimal number of at most 15 significant digits; and
- the hole does not use `**`, because `Math.Pow` gives different results on the two runtimes: `1.0 ** (0.0 / 0.0)` is `1` on .NET and `NaN` on .NET Framework. The other `float` operations of a constant expression give the same result on both.

In that range such a decimal identifies its double uniquely, so both runtimes print it in plain notation, without exponent or trailing zeros: `{1.5}`, `{-0.25}` and `{100.0}` give `1.5`, `-0.25` and `100`. Every other `float` hole is not a constant (FS0267 where one is required): `0.1 + 0.2`, `-0.0`, `NaN`, the infinities, magnitudes outside the range, and values that need more than 15 digits. `float32` holes are not constants either: their texts differ between the runtimes for more values.

## Contexts

A constant interpolated string is valid where F# requires a constant expression:

- `[<Literal>]` values, in implementation and signature files.
- Attribute arguments, named arguments and array elements included.
- Type provider static arguments, after `const` or through a `[<Literal>]` value.

```fsharp
type Prices = CsvProvider<const ($"{__SOURCE_DIRECTORY__}/data/prices.csv")>
```

Outside these contexts, interpolated strings do not change. In particular, quotations keep their current shape.

## Rejected holes

```fsharp
[<Literal>]
let NoValue: string = null
let dir = "data"

[<Literal>] let A = $"{0.1 + 0.2}"          // rule 2: float whose text differs between runtimes
[<Literal>] let B = $"{Root,10}"            // rule 1: alignment
[<Literal>] let C = $"%x{ApiVersion}"       // rule 1: format specifier
[<Literal>] let D = $"{dir}/x"              // rule 2: not a constant
[<Literal>] let E = $"{NoValue}/x"          // rule 2: null, as for NoValue + "/x" today
[<Literal>] let F = $"{DayOfWeek.Monday}"   // rule 2: enum type
```

# Changes to the F# spec

[Literal Definitions in Modules](https://github.com/fsharp/fslang-spec/blob/main/spec/namespaces-and-modules.md#literal-definitions-in-modules) defines *literal constant expression*. Add one alternative:

> — OR —
>
> - An interpolated string whose holes all obey these rules:
>   - The hole is a literal constant expression of type `string` (not `null`), `decimal`, `char`, `bool`, an integer type or `float`. A numeric type can have a unit of measure.
>   - A `float` hole does not use `**`. Its value is positive zero, or it has a magnitude from 0.0001 up to but excluding 10^15 and is the double nearest to a decimal of at most 15 significant digits.
>   - The hole has no alignment and no format specifier, except a bare `%s` on a `string` hole, `%d` or `%i` on an integer hole, `%c` on a `char` hole and `%M` on a `decimal` hole.
>
>   Its value is the concatenation of its text fragments and hole texts. The text of a `string` hole is its value. The text of any other hole is the culture-invariant text that `string` gives for it: the digits with a leading `-` if negative, a `decimal` with its scale (`1.50m` gives `1.50`), the character, `True` or `False`, and a `float` in plain decimal notation.

[Custom attribute](https://github.com/fsharp/fslang-spec/blob/main/spec/custom-attributes-and-reflection.md#custom-attributes) arguments and [provided type](https://github.com/fsharp/fslang-spec/blob/main/spec/provided-types.md) static parameters use this definition, so they do not change.

# Drawbacks

- The subset is narrower than general interpolation. Some holes, such as `0.1 + 0.2` or a `float32` literal, still fail, and the reason is not obvious.
- There are two ways to write the same constant string.

# Alternatives

- Do nothing: `+` stays the only way.
- Attribute arguments only, as the suggestion title says. Rejected: attribute arguments, `[<Literal>]` values and static arguments share one definition of constant expression.
- Strict parity with C#: `string` holes only, no `%s`. Rejected in [discussion #854](https://github.com/fsharp/fslang-design/discussions/854): F# format specifiers already differ from C#, and F# formats integers, decimals, characters and Booleans with the invariant culture, so their text is known at compile time.
- Every `float` and `float32` hole, with the text of the runtime that runs the compiler. Rejected: the constant would depend on whether the compiler runs on .NET Framework or .NET.
- `float32` holes under a similar rule. Not included: the rule needs more conditions for a case that is rare in constants. It can be added later.
- Alignment and .NET format specifiers, such as `{Root,10}` and `{ApiVersion:D3}`. Rejected: they are rare in constants, and some `float` formats, such as `{0.1:F20}`, give different text on .NET Framework and .NET.

# Prior art

C# 10 [constant interpolated strings](https://github.com/dotnet/csharplang/blob/main/proposals/csharp-10.0/constant_interpolated_strings.md) ([champion issue](https://github.com/dotnet/csharplang/issues/2951)) accept constant `string` holes without alignment or format specifiers, and reject a `null` constant hole (CS0133). F# accepts these holes too, and also the other holes and specifiers of rules 1 and 2. C# cannot fold numeric holes: it formats them with the current culture.

C# also evaluates such strings at compile time outside constant contexts. This RFC does not require that, as F# does not require it for `+`.

# Compatibility

- Not a breaking change: where a new form is evaluated as a constant, it gave FS0267 before. A compiler without the feature, or with an older `--langversion`, still gives FS0267.
- Binaries contain only the evaluated string: a literal field, an attribute blob, or a `Const.String` in F# metadata. Older compilers read them as before. The metadata format does not change.
- No FSharp.Core change.

# Interop

Other .NET languages see an ordinary `const string` field or attribute value.

# Pragmatics

## Diagnostics

Report the existing error FS0267, "This is not a valid constant expression or custom attribute value", on the first hole that breaks a rule, not on the whole string. A hole that breaks a rule and is never evaluated, such as one in the unused branch of `false && (...)`, is not reported as FS0267. The usual type and format checks of the holes still apply there: `false && ($"%d{Root}" = "")` gives FS0001 when `Root` is a `string`, as before.

## Tooling

- The parse tree does not change. Holes are type-checked as today, so navigation, find references, rename and colorization in holes do not change.
- `FSharpMemberOrFunctionOrValue.LiteralValue` and tooltips show the evaluated string.
- In quotations, a use of such a literal is a `Value` node, as for other literals.
- Debugging: no change, because the value is a constant.

## Performance

Evaluation is linear in the number of fragments and holes. Existing code is not affected. An implementation can also fold constant interpolated strings outside constant contexts, as an optimization.

## Scaling

- Holes in one string: about 10 in hand-written code; the compiler accepts any number, in linear time.
- Interpolated strings nested in holes: about 2 in hand-written code; the existing expression-depth limits apply.

## Culture-aware formatting/parsing

None. Integer, `decimal`, `char` and `bool` holes use culture-invariant text, which is the same on every .NET runtime. A `float` hole is accepted only when its culture-invariant text is the same on every runtime too.

# Unresolved questions

None.
