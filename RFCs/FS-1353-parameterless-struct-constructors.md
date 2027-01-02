# F# RFC FS-1353 - Parameterless struct constructors and struct initializers

This RFC covers the suggestions [#362](https://github.com/fsharp/fslang-suggestions/issues/362) and [#1056](https://github.com/fsharp/fslang-suggestions/issues/1056), both marked "approved in principle".

- [x] [Suggestion #362](https://github.com/fsharp/fslang-suggestions/issues/362)
- [x] [Suggestion #1056](https://github.com/fsharp/fslang-suggestions/issues/1056)
- [x] Approved in principle
- [ ] Implementation
- [ ] [Discussion](https://github.com/fsharp/fslang-design/discussions/FILL-ME-IN)

**C# reference:** [Parameterless struct constructors (C# 10)](https://github.com/dotnet/csharplang/blob/main/proposals/csharp-10.0/parameterless-struct-constructors.md), [Auto-default structs (C# 11)](https://github.com/dotnet/csharplang/blob/main/proposals/csharp-11.0/auto-default-structs.md)

# Summary

Struct types can declare a parameterless constructor as `new() = ...` or `type S() = ...`. Primary-constructor structs can contain instance `let`, `do` and `member val` definitions, the F# counterpart of C# struct field initializers. `S()` calls a public parameterless constructor. Where `S()` still zero-initializes, the compiler warns. Zero-initialization that skips a constructor or initializers also warns in arrays, fields, omitted optional arguments and `new` constraints. The treatment of non-public imported constructors remains unresolved. The feature is gated behind `--langversion:preview`.

# Motivation

These are errors today:

```fsharp
[<Struct>]
type Options =
    val Retries: int
    new() = { Retries = 3 } // FS0870

[<Struct>]
type Ratio(n: int, d: int) =
    do if d = 0 then invalidArg (nameof d) "zero denominator" // FS0035
    member _.N = n
    member _.D = d
```

FS0870 calls this ban "a restriction imposed on all CLI languages". The CLI has no such restriction, and C# 10 allows these constructors. FS0035 and FS0901 say that the default constructor "would not execute these bindings". Zero-initialization skips every struct constructor, and C# 10 accepted this for field initializers.

- F# structs cannot define `new S()` for C#, `Activator.CreateInstance` or `new()`-constrained code.
- Validation and derived values need `val` fields, explicit constructors and `then` blocks.
- `S()` fails with FS0801 on an imported struct with a non-public parameterless constructor. C# zero-initializes it.

# Detailed design

## Explicit parameterless constructors

A struct type can declare `new() = ...` under the existing rules for struct constructors, also in `[<IsReadOnly>]` and `[<IsByRefLike>]` structs. Struct records and unions cannot declare constructors.

```fsharp
[<Struct>]
type Options =
    val Retries: int
    val DelayMs: int
    new() = { Retries = 3; DelayMs = 100 }

[<Struct>]
type Complex(r: float, i: float) =
    new() = Complex(1.0, 0.0)
    member _.R = r
    member _.I = i
```

## Primary-constructor initializers

A struct can have a parameterless primary constructor, and a primary-constructor struct can contain the instance `let`, `do` and `member val` definitions that a class can ([§8.6.1.3](https://fsharp.github.io/fslang-spec/type-definitions/#8613-instance-function-and-value-definitions-in-primary-constructors)). FS0081, FS0901 and the struct form of FS0035 are removed. Below, *initializers* are these definitions, except function definitions.

```fsharp
[<Struct>]
type Counter() =
    let mutable count = 0
    member _.Count = count
    member _.Increment() = count <- count + 1

[<Struct>]
type Ratio(n: int, d: int) =
    do if d = 0 then invalidArg (nameof d) "zero denominator"
    let sign = if d < 0 then -1 else 1
    member _.N = sign * n
    member _.D = sign * d
```

The rules for classes apply, except:

- Every instance value definition is a field, whether or not members use it, as every struct primary-constructor parameter already is. These fields count as other fields for layout, generated equality, comparison and hashing, default-initialization checks (FS0688, `[<DefaultValue>]`), struct cycles, FS3225 and byref-like rules.
- Closures cannot capture `this` (FS0406). In initializers, parameters and immutable values are locals and can be captured. In members they are fields, as parameters are today.
- No self identifier (FS0658), so initializers cannot call members.

## Accessibility

The proposed rule requires a parameterless struct constructor to be public, including in a signature file. C# also requires `public` (CS8958) and ignores non-public constructors imported from metadata. For imported types, one choice remains unresolved: ignore all non-public parameterless constructors, or ignore only inaccessible constructors under `InternalsVisibleTo`.

## Meaning of `S()`

For a struct type `S`, `S()` and `new S()` resolve as follows ([§6.4.2](https://fsharp.github.io/fslang-spec/expressions/#642-object-construction-expressions)):

1. If `S` has a public parameterless constructor, `S()` calls it. A constructor with only optional or `ParamArray` parameters is not parameterless, as in C#. For a non-public imported constructor, see *Accessibility*.
2. Otherwise, if `S` is an F# struct with initializers, the candidates are the accessible declared constructors. If none applies, the compiler reports an error.
3. Otherwise, where `S()` zero-initializes today, it still does, and the compiler reports the *zero-initialization warning*. The warning is on by default.

Both diagnostics suggest `Unchecked.defaultof<S>`, and a code fix applies it. F# metadata records whether a struct has initializers, so rule 2 applies across assemblies.

`<@ S() @>` is `Expr.NewObject` when `S()` calls a constructor and `Expr.DefaultValue` when it zero-initializes, as for C# structs today.

## Zero-initialization

A struct *has construction code* when it has a public parameterless constructor or initializers. A struct with a field of such a type also has construction code. Zero-initialization skips that code. For a struct with construction code, the compiler reports the zero-initialization warning at:

- `Array.zeroCreate<S>` and the `Array2D`, `Array3D` and `Array4D` variants.
- A `[<DefaultValue>]` field of type `S`.
- An omitted `[<Optional>]` argument of type `S`.
- A `new` constraint that `S` meets by zero-initialization.

`Unchecked.defaultof<S>` zero-initializes without a diagnostic. Its name states the intent, and it is the target of the code fixes.

## Generic code

`'T : struct` does not change. A struct satisfies `'T : (new : unit -> 'T)` when it has a public parameterless constructor, or when it has no initializers and all its fields admit default initialization. F# imports the C# `struct` constraint with `'T : (new : unit -> 'T)`, so `Nullable<S>` and other C# `where T : struct` APIs reject a struct with initializers and no public parameterless constructor. `new 'T()` calls `Activator.CreateInstance<'T>()`, which runs a public parameterless struct constructor on .NET Core and later. For .NET Framework, see the C# proposal. SRTP cannot refer to constructors.

# Changes to the F# spec

- [§8.8](https://fsharp.github.io/fslang-spec/type-definitions/#88-struct-type-definitions): remove the rules that struct primary constructors take arguments, that fields of primary-constructor structs are immutable and that structs have no instance `let` or `do`. Add *Explicit parameterless constructors*, *Primary-constructor initializers*, *Accessibility* and *Zero-initialization*. A struct has an implicit default constructor only when it has no public parameterless constructor and no initializers.
- [§6.4.2](https://fsharp.github.io/fslang-spec/expressions/#642-object-construction-expressions): replace the zero-argument struct rule with *Meaning of `S()`*.
- [§5.2.4](https://fsharp.github.io/fslang-spec/types-and-type-constraints/#524-default-constructor-constraints): add the struct rule from *Generic code*.

# Drawbacks

- Under the new language version, `Nullable()`, `CancellationToken()`, `DateTime()` and other zero-initializing `S()` calls in existing code warn. The code fix rewrites them to `Unchecked.defaultof<S>`.
- A byref-like struct with no `new()` and no field initializers, such as `Span<int>`, does not warn: `S()` skips no construction code, and `Unchecked.defaultof` is an error for it (FS0412). A byref-like struct with construction code still warns.
- When `S()` zero-initializes, the property setter form `S(X = 1)` also warns, and the code fix does not apply.
- Inside generic code, `Unchecked.defaultof<'T>` and `Array.zeroCreate<'T>` zero-initialize any `'T` without a warning, and the compiler does not check library functions that allocate zeroed memory. The zero value of a struct must stay valid.
- A value used only during construction still takes space in each instance.

# Alternatives

- **Attribute to allow zero-initializing `S()`** ([dsyme on #1056](https://github.com/fsharp/fslang-suggestions/issues/1056#issuecomment-895235611)): `Unchecked.defaultof<S>` already says this.
- **Warning off by default for a zero-initializing `S()`**: a silent zero-initialization reads as a constructor call.
- **Error for a zero-initializing `S()`**: breaks `Nullable()`, `CancellationToken()` and `DateTime()` in existing code.
- **Let a struct with initializers satisfy the `new` constraint, as in C#**: `new 'T()` would skip the initializers.
- **Non-public parameterless constructors** ([#362 comment](https://github.com/fsharp/fslang-suggestions/issues/362#issuecomment-894781609)): `S()`, `new 'T()` and C# `new S()` would disagree.
- **Class rule for values** (field only if a member uses it): layout and equality would depend on member bodies.
- **C# 11 auto-default structs**: not needed. Object initialization expressions and primary constructors assign every field.
- **Constructors only**: leaves #1056 open, and `type S() =` is useless without initializers.

# Prior art

C# 10 added parameterless struct constructors and field initializers. C# 11 added auto-default structs. This RFC follows C# 10 for declarations and import. Unlike C#, it warns when zero-initialization skips a constructor or initializers. A struct with initializers and no parameterless constructor does not satisfy the `new` constraint.

# Compatibility

- **Breaking?** All new forms were errors. Under the new language version, existing code gets the zero-initialization warning for a zero-initializing `S()`, which breaks builds that treat warnings as errors. It also gets the warning for arrays, fields and omitted optional arguments of C# structs with a parameterless constructor. The imported-constructor choice can change existing code on recompilation. Ignoring all non-public parameterless constructors makes `S()` zero-initialize an imported struct whose `internal` constructor is visible through `InternalsVisibleTo`. Ignoring only inaccessible constructors preserves the existing call. No C# or F# compiler emits such constructors.
- **Older compilers, new source**: the errors above.
- **Older compilers, new binaries**: `S()` calls a public parameterless F# struct constructor, as it already does for C# 10 structs. Older compilers apply today's rules to structs with initializers, so `S()` and `new 'T()` can zero-initialize them. Older readers must ignore the new metadata flag. CompilerCompat tests must cover it.
- **FSharp.Core**: no change.

# Interop

Under the proposed accessibility rule, C# sees a normal public `.ctor()`, and `new S()` calls it. `default(S)`, arrays and `Activator.CreateInstance` behave as for C# structs. C# `new S()` zero-initializes a struct with initializers and no parameterless constructor without a warning. Imported and provided types follow *Meaning of `S()`* and *Zero-initialization*.

# Pragmatics

## Diagnostics

- Error: a non-public parameterless struct constructor declared in F#.
- Error: `S()` on a struct with initializers when no declared constructor applies.
- Zero-initialization warning, on by default: rule 3 of *Meaning of `S()`* and the sites in *Zero-initialization*. When `S` has a public parameterless constructor, the code fix for `Array.zeroCreate n` is `Array.init n (fun _ -> S())`.
- Older language versions report the new forms as unavailable and do not report the warning.

## Tooling

Navigation, tooltips and generated signatures treat the constructor as any other (`new: unit -> S`). Stepping through initializers works as in classes. No FCS API change.

## Performance

No change for existing code. With a parameterless constructor, `S()` is a call, not `initobj`.

## Scaling

None.

## Culture-aware formatting/parsing

None.

# Unresolved questions

1. For imported types, ignore all non-public parameterless constructors (proposed, as in C#), or only inaccessible constructors under `InternalsVisibleTo`?
2. Should `Unchecked.defaultof<S>` also warn when `S` has construction code? Proposed: no.
3. How do callers get rule 2 and the `new` constraint rule when a signature file hides the fields of a struct? Today such a signature hides FS0688 and the `new` constraint error.
