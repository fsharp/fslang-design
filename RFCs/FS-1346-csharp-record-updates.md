# F# RFC FS-1346 - Copy-and-update for C# records and structs

- [x] [Suggestion #1138](https://github.com/fsharp/fslang-suggestions/issues/1138)
- [x] [Approved in principle, #800 section t](https://github.com/fsharp/fslang-design/pull/800#issuecomment-3852354596)
- [ ] Implementation
- [ ] Discussion

# Summary

Extend `{ source with ... }` to C# record classes and .NET structs.

```fsharp
// C#: public record Person(string Name, int Age);
let birthday (p: Person) = { p with Age = p.Age + 1 }

// C#: public readonly record struct Point(int X, int Y);
let move (p: Point) = { p with X = 10 }
```

# Motivation

Reconstructing a record can lose hidden state and the runtime type of a derived record. Record structs have no reliable metadata marker, so the same rule must work for ordinary structs.

# Detailed design

## Receiver

Give existing F# record and anonymous-record rules priority, including field inference and errors. Otherwise require a static receiver type `R` whose generic arguments are already known. Labels cannot infer `R`. A bare type parameter, `obj` or interface does not suffice.

- A **class** `R` must declare exactly one public, parameterless, non-generic instance method named `<Clone>$` in metadata. It must return `R` or a base class of `R`. Unless `R` is sealed, it must be virtual, abstract or an override. Inherited clones do not count because they can return a base instance.
- A **struct** may be readonly. Exclude byref-like types and `Nullable<_>` wrappers.

The result has type `R` even for a receiver of type `R | null`, which triggers the usual dereference warning FS3261 when nullness checking is enabled.

## Initializers

Resolve labels on the static type with ordinary accessibility, inheritance and hiding. Allow only writable instance fields and non-indexed instance properties with accessible `set` or `init` accessors. Reject extension properties and duplicate assignments. Check expressions against the selected member types using ordinary conversions.

For nested labels apply [FS-1049](../archived/FS-1049-nested-record-field--copy-and-update-expression.md), choosing the update rule at each level. An F# record can have a C# record as its `Customer` field.

```fsharp
{ order with Customer.Age = 30 }
// expands to
{ order with Customer = { order.Customer with Age = 30 } }
```

Group paths sharing a prefix at its first occurrence. Each intermediate member must be readable and writable. Read it once from the saved source at that level.

## Evaluation

1. Evaluate and save the receiver once.
2. For a class, invoke the clone once with virtual dispatch where applicable and checked-cast the result to `R` if necessary. A null receiver throws `NullReferenceException` before any initializer. For a struct, copy the value into an unboxed mutable local.
3. After grouping, evaluate initializers once each from left to right. Apply each assignment immediately. Return the updated copy. Exceptions propagate and leave earlier effects in place.

Struct copies are shallow. The clone determines how a class is copied. Only the fresh result allows `init` assignments here. Required-member checks do not repeat.

## Quotations

Quotations and `[<ReflectedDefinition>]` use existing bindings, calls, casts and sequenced `FieldSet` or `PropertySet` nodes. For a struct with mutable property `P`, `{ s with P = 1 }` quotes like `<@ let mutable v = s in v.P <- 1; v @>`. Assign to that mutable local. Mutating `s` or a boxed copy would change the result.

## Scope

Construction is outside scope. Exclude C# record sources from both `{| p with Z = 1 |}` and proposed [record spreads](FS-1151-record-spreads.md#interop). Both need a rule for projecting readable members, including inherited and computed properties with potentially effectful getters. The clone contract supplies no such field set.

# Changes to the F# spec

Extend §6.3.6 with receiver and label selection, §6.9.11 with evaluation and §6.8 with quotation translation.

# Drawbacks

An update can now run user-defined clone and setter code.

# Alternatives

`ICloneable` returns `obj` and gives no record or initialization guarantee. Inferring classes from labels would require searching unrelated types.

# Prior art

C# `with` supplies the model. [FS-1127](../FSharp-7.0/FS-1127-init-only-and-required-properties.md) defines F# handling of `init` and `required`.

# Compatibility

Initially require `--langversion:preview`. Older compilers reject the added cases but consume the emitted calls, casts and stores. A library can change eligibility by changing its members.

# Interop

Any .NET language can supply the metadata shape. No FSharp.Core helper is needed.

# Pragmatics

## Diagnostics

Distinguish unknown or ineligible receivers, missing or ambiguous clones, invalid paths, duplicate labels and type mismatches.

## Tooling

FSharp.Compiler.Service exposes clone and member symbols. Show clone or copy on hover, complete writable members and navigate to the selected declarations.

## Performance

Copying a large struct can be expensive.

## Scaling

Look up one clone name per class and resolve each path segment by ordinary member lookup.

## Culture-aware formatting/parsing

Not applicable.

# Unresolved questions

None.
