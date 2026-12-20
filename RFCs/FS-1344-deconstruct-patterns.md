# F# RFC FS-1344 - `Deconstruct` in tuple patterns

- [x] [Suggestion #751](https://github.com/fsharp/fslang-suggestions/issues/751)
- [x] [Approved in principle, #800 section h](https://github.com/fsharp/fslang-design/pull/800#issuecomment-3852354596)
- [ ] Implementation
- [ ] Discussion

# Summary

Allow an ordinary tuple pattern to call `Deconstruct` on a known non-tuple input.

```fsharp
type Person(name: string, age: int) =
    member _.Deconstruct(n: string outref, a: int outref) =
        n <- name
        a <- age

let name, age = Person("Ada", 36)
```

# Motivation

Today `let name, age = person.Deconstruct()` gets a tuple from omitted `out` arguments. Using the same method inside a pattern avoids an adapter. For example, `for (key, value) in dictionary do ...` could use `KeyValuePair.Deconstruct` as an alternative to the `KeyValue` active pattern.

# Detailed design

## Input type

For an ordinary pattern `(p1, ..., pn)` of arity two or more, use the input type known at that point.

1. Keep existing checking for reference and struct tuples, including arity errors.
2. For a known non-tuple, look up `Deconstruct`. A bound such as `#Person` or `'T when 'T :> Person` suffices.
3. Otherwise infer a reference tuple. No deferred member constraint or inference from later uses is added.

```fsharp
let pair (x, y) = x, y // tuple inference
let ageOf ((_, age): Person) = age
let names (people: Person list) =
    for (name, _) in people do printfn "%s" name
    people |> List.map (fun (name, _) -> name) // known lambda input
let first (p: Person option) =
    match p with Some (name, _) -> name | None -> ""
let ofObj (o: obj) =
    match o with :? Person as (name, _) -> name | _ -> ""
```

Explicit `struct (...)` still requires a struct tuple. Match a deconstructed lambda parameter as one input. Tupled member parameters, union and exception cases and active patterns keep their arity rules.

## Non-recursive `let`

Keep pattern-first checking. For a .NET `Dictionary`, the pair in `let found, value = dict.Remove key` selects `Remove(key, out value)`. The call alone selects `Remove(key): bool`.

Only retry an unannotated tuple of variables or wildcards when the tuple expectation rules out every result. Discard the failed constraints and check the right-hand side once without that expectation. Accept only an unambiguous non-tuple result with a valid decomposition, as in the `Person` binding. Otherwise retain the original error. Never retry an ambiguous tuple-producing call.

## Method selection

Use ordinary instance and extension lookup by F# name, as for `GetEnumerator`. Optional F# extensions compiled as `Type.Deconstruct` qualify. Require an accessible method returning .NET `void` with exactly one `out` parameter per component and no others except an extension receiver. This excludes optional, caller-info and `ParamArray` inputs.

Apply normal instance precedence and overload rules using only the receiver and independently fixed type arguments. Output-only type parameters cannot be inferred. Overloads differing only in output types are ambiguous even with component annotations. A parameterless `Deconstruct()` returning an actual tuple still requires an explicit call.

## Matching and quotations

Evaluate the input once. Each call uses ordinary instance or extension dispatch and fresh output locations. Match outputs against component patterns in order. Extraction is total for exhaustiveness checking, though nested patterns and guards can fail. Exceptions propagate. A null receiver follows ordinary instance-call rules or passes directly to an extension.

As for [active patterns (§7.2.3)](https://fsharp.github.io/fslang-spec/patterns/#723-active-patterns), call only when required by a left-to-right, top-to-bottom reading. The call count per input is implementation-dependent. The clauses `| ("Ada", _) -> 1` and `| (_, 36) -> 2` may share an extraction.

Quotations and `[<ReflectedDefinition>]` reject a selected decomposition with FS0462, as they do for an explicit call with omitted `out` arguments.

# Changes to the F# spec

Extend pattern checking and compilation (§7), value bindings (§14.6.3) and quoted expressions (§6.8) as above. Use §14.4 for calls.

# Drawbacks

A familiar pattern can run user code. Relying on side effects makes matches fragile.

# Alternatives

A named active pattern makes effects explicit but needs an adapter per type and arity. A tuple conversion would also affect expressions.

# Prior art

C# positional patterns consume `Deconstruct` methods synthesized for positional records.

# Compatibility

Initially require `--langversion:preview`. Older compilers reject the new interpretation but consume the ordinary calls and locals it emits. Adding an overload can make a previously unique decomposition ambiguous.

# Interop

The standard .NET method shape needs no FSharp.Core helper or special metadata.

# Pragmatics

## Diagnostics

Report input type, arity, missing or malformed methods, uninferred type arguments and ambiguity. Use ordinary pattern diagnostics for the outputs. If `List.map (fun (name, _) -> name) people` discovers `Person` too late, suggest annotating the whole pattern.

## Tooling

FSharp.Compiler.Service exposes the method and output types for hover and navigation. Refactorings must preserve necessary annotations.

## Performance

Outputs can go directly into locals without allocating a tuple.

## Scaling

Lookup scales with overload count. Repeated retries in nested bindings risk exponential work. Reuse independent checks.

## Culture-aware formatting/parsing

Not applicable.

# Unresolved questions

Should the unannotated `let` case permit the extra check above or require an input annotation? The extra check enables the `Person` binding.
