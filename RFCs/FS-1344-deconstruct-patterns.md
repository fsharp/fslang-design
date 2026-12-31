# F# RFC FS-1344 - `Deconstruct` in tuple patterns

- [x] [Suggestion #751](https://github.com/fsharp/fslang-suggestions/issues/751)
- [x] [Approved in principle, #800 section h](https://github.com/fsharp/fslang-design/pull/800#issuecomment-3852354596)
- [ ] Implementation
- [ ] [Discussion](https://github.com/fsharp/fslang-design/pull/840)

# Summary

This proposal lets a tuple pattern call `Deconstruct` on a known non-tuple input. Here the annotation on the whole pattern and the type test each establish that the input is a `Person`.

```fsharp
type Person(name: string, age: int) =
    member _.Deconstruct(n: string outref, a: int outref) =
        n <- name
        a <- age

let person = Person("Ada", 36)
let ((name, age): Person) = person

let tryRead (value: obj) =
    match value with
    | :? Person as (name, age) -> Some (name, age)
    | _ -> None
```

# Motivation

In F# today, `let name, age = person.Deconstruct()` gets a tuple from omitted `out` arguments. The proposal lets nested patterns use the same method directly. For example, `for (key, value) in dictionary do ...` could use `KeyValuePair.Deconstruct` as an alternative to the `KeyValue` active pattern.

# Detailed design

## Input type

For an ordinary pattern `(p1, ..., pn)` of arity two or more, use the input type known when checking the pattern.

1. Keep existing checking for reference and struct tuples, including arity errors.
2. If a type variable is unconstrained or its bounds admit a tuple, infer a reference tuple as today, even when an extension supplies `Deconstruct`. For example, `let f (x: #System.IComparable) = let a, b = x in a` still infers a pair with warning FS0064.
3. For a known non-tuple, look up `Deconstruct`. A bound such as `#Person` or `'T when 'T :> Person` excludes tuples and permits lookup on `Person`.

Do not defer lookup or revisit the choice based on later uses.

```fsharp
let pair (x, y) = x, y // tuple inference
let ageOf ((_, age): Person) = age
let names (people: Person list) =
    for (name, _) in people do printfn "%s" name
    people |> List.map (fun (name, _) -> name) // known lambda input
let first (p: Person option) =
    match p with Some (name, _) -> name | None -> ""
```

Explicit `struct (...)` still requires a struct tuple. Match a deconstructed lambda parameter as one input. Tupled member parameters, union and exception cases and active patterns keep their arity rules.

## Non-recursive `let`

Check the pattern first. In `let name, age = person`, the pair requires a tuple from the right-hand side. The binding remains an error for `Person`. Do not retry without the tuple expectation. For a .NET `Dictionary`, `let found, value = dict.Remove key` still selects `Remove(key, out value)`. The call alone selects `Remove(key): bool`.

The annotation in `let ((name, age): Person) = person` fixes the input type before checking the pair, without a runtime test. A result annotation in `let (name, age): Person = person` comes too late.

## Method selection

Use ordinary instance and extension lookup by F# name, as for `GetEnumerator`. Optional F# extensions compiled as `Type.Deconstruct` qualify. Require an accessible method returning .NET `void` with exactly one `out` parameter per component and no others except an extension receiver. This excludes optional, caller-info and `ParamArray` inputs.

Apply normal instance precedence and overload rules using only the receiver and independently fixed type arguments. Output-only type parameters cannot be inferred. Overloads differing only in output types are ambiguous even with component annotations. A parameterless `Deconstruct()` returning an actual tuple still requires an explicit call.

## Matching and quotations

Evaluate the input once. Each call uses ordinary instance or extension dispatch and fresh output locations. Match outputs against component patterns in order. Extraction is total for exhaustiveness checking, though nested patterns and guards can fail. Exceptions propagate.

In `tryRead`, the type test fails for null and for objects that are not instances of `Person`. The fallback returns `None` without calling `Deconstruct`. A call on a null receiver follows ordinary instance-call rules or passes null to an extension.

As for [active patterns (§7.2.3)](https://fsharp.github.io/fslang-spec/patterns/#723-active-patterns), call only when required by a left-to-right, top-to-bottom reading. The call count per input is implementation-dependent. The clauses `| ("Ada", _) -> 1` and `| (_, 36) -> 2` may share an extraction.

Quotations and `[<ReflectedDefinition>]` reject a selected decomposition with FS0462, as they do for an explicit call with omitted `out` arguments.

# Changes to the F# spec

Extend pattern checking and compilation (§7) with the input and extraction rules above. Keep the checking order for value bindings (§14.6.3) and apply method resolution (§14.4) to eligible methods. Reject the implicit call in quoted expressions (§6.8).

# Drawbacks

A familiar pattern can run user code. Relying on side effects makes matches fragile.

# Alternatives

Checking the right-hand side first would change overload selection for `Dictionary.Remove`. Retrying after any error could hide an ambiguous tuple call. Even a retry limited to incompatible results could silently change which method runs when a library adds a tuple-producing overload. A named active pattern makes effects explicit but needs an adapter per type and arity. A tuple conversion would also affect expressions.

# Prior art

C# positional patterns consume `Deconstruct` methods synthesized for positional records.

# Compatibility

Initially require `--langversion:preview`. Existing tuple inference is unchanged. A new tuple-producing overload can make `let x, y = api.Get()` type-check when the caller recompiles. It cannot replace a `Deconstruct` call there because the bare pair always requires a tuple. A competing `Deconstruct` of the same arity can make decomposition ambiguous.

Older compilers reject the new interpretation in source but can consume the emitted assemblies, which use ordinary calls and locals.

# Interop

The standard .NET method shape needs no FSharp.Core helper or special metadata.

# Pragmatics

## Diagnostics

Report the input type and arity. Distinguish missing or malformed methods, uninferred type arguments and ambiguity. Use ordinary pattern diagnostics for the outputs.

If a tuple mismatch reveals a decomposable input too late, suggest annotating the whole pattern, as in `let ((name, age): Person) = person` or `List.map (fun ((name, _): Person) -> name) people`. Preserve overload ambiguity diagnostics.

## Tooling

FSharp.Compiler.Service exposes the method and output types for hover and navigation. Refactorings must preserve necessary annotations.

## Performance

Outputs can go directly into locals without allocating a tuple.

## Scaling

Lookup scales with the number of candidate methods. Matching scales with the number of outputs and the cost of their subpatterns.

## Culture-aware formatting/parsing

Not applicable.

# Unresolved questions

None.
