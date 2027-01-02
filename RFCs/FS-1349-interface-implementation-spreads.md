# F# RFC FS-1349 - Interface implementation spreads

The design suggestion [Spread operator for F#](https://github.com/fsharp/fslang-suggestions/issues/1253) has been marked "approved in principle". This RFC covers its second subset, after [FS-1151 Record spreads](https://github.com/fsharp/fslang-design/blob/main/RFCs/FS-1151-record-spreads.md) (F# 11).

- [x] [Suggestion](https://github.com/fsharp/fslang-suggestions/issues/1253)
- [x] Approved in principle
- [ ] Implementation (not started)
- [x] [Discussion](https://github.com/fsharp/fslang-design/discussions/847)

# Summary

`...src` is a member definition in an object expression and in an `interface I with` block of a class or struct. It implements each open abstract slot by forwarding it to the member of `src` that has the same name and a compatible signature.

```fsharp
type IA = abstract A : int -> int
type IB =
    abstract A : int -> int
    abstract B : int -> int

let b (a : IA) =
    { new IB with
        ...a                    // IB.A forwards to a.A
        member _.B x = x - 1 }
```

# Motivation

Suggestions [#132](https://github.com/fsharp/fslang-suggestions/issues/132), [#524](https://github.com/fsharp/fslang-suggestions/issues/524), [#555](https://github.com/fsharp/fslang-suggestions/issues/555) and [#1245](https://github.com/fsharp/fslang-suggestions/issues/1245) ask for delegation of an interface to an object; #1253 subsumes them. Today each member is forwarded by hand, which for `IList<'T>` (13 members) is boilerplate that must change with the interface. Uses are decorators, adapters to interfaces that the source does not implement nominally, test doubles, and `...this` for explicit interface implementations (the need behind [#195](https://github.com/fsharp/fslang-suggestions/issues/195)).

# Detailed design

## Syntax

Grammar: `member-defn += '...' expr`.

A spread is allowed in the member list of an object expression, for the primary type and for each `interface ... with` clause, and in an `interface ... with` block of a class or struct with a primary constructor. It follows the layout rules of `member` and can be interleaved with explicit members. A source that is not a simple path should be parenthesized: `...(createInner ())`. Every other member list reports FS3902: class members outside `interface` blocks, type extensions and interface definitions. Other uses of `...` stay as FS-1151 specifies.

## Open slots

Existing dispatch slot inference ([§14.7](https://fsharp.github.io/fslang-spec/#147-dispatch-slot-inference)) determines the instance slots that still require implementation after explicit members, inherited implementations, class defaults, default interface members, and [FS-1336](https://github.com/fsharp/fslang-design/blob/main/RFCs/FS-1336-Implement-Equally-Named-Abstract-Slots.md) equally named-slot processing. Those slots are *open*. An optional, non-reabstracted slot covered by the selected default interface implementation is closed; a reabstracted slot remains open. Static abstract slots are outside this RFC.

Property getters and setters, and event adders and removers, are separate slots. Event forwarding preserves the sender value raised by the source; it does not substitute the wrapper.

## Resolution

A spread `...src`, with `src : τ`, *provides* an open slot when the forwarding member type-checks under the rules for member bodies ([§8.13](https://fsharp.github.io/fslang-spec/#813-members), [§14.4](https://fsharp.github.io/fslang-spec/#144-method-application-resolution)):

```fsharp
member _.M<'T..>(x1 : p1, ..., xN : pN) : r = src.M<'T..>(x1, ..., xN) // generic method
member _.M (x1 : p1) (y1 : q1) : r = src.M x1 y1                   // method, several argument groups
member _.M(x1 : p1) : r = &src.M(&x1)                              // method, byref p1 and byref r
member _.P with get () : r = src.P                                 // property getter
member _.P with set (v : r) = src.P <- v                           // property setter
member _.Item with get (x : i) : r = src.Item(x)                   // indexer, setter likewise
[<CLIEvent>] member _.E = src.E                                    // CLI event
```

`p1 ... pN`, `q1`, `i` and `r` are the slot types after the implemented type is instantiated. `'T..` are fresh slot method type parameters with the slot constraints. When a source candidate has the same method-generic arity, the generated call passes these type arguments positionally and the slot constraints must imply the candidate constraints. Other generic candidates use ordinary inference from the slot arguments and expected result. A compatible nongeneric candidate remains eligible for every slot instantiation. Two further rules constrain resolution:

1. Candidate lookup is the ordinary qualified instance-member lookup at the spread site: intrinsic members have normal priority over applicable in-scope extension members. Declared and inherited members, record fields, inherited-interface members, and members from declared subtype constraints (`'T :> I`) participate. Declared SRTP member constraints do not; supporting them requires separate trait-call elaboration.
2. The only conversion of the result is coercion to a supertype, including boxing; `op_Implicit` and numeric widening do not apply. Arguments convert as in a hand-written forwarder, type-directed conversions included.

Overloads, accessibility, and byref parameters otherwise follow the handwritten forwarding form. A generated optional call uses `?x = x`; a `ParamArray` value is passed as the existing array, not expanded. An ambiguous overload, or a same-name member whose forwarding form does not type-check, does not provide the slot. When `inner : IList<'T>` is spread into `IList<'T>`, `inner.GetEnumerator ()` provides both `IEnumerable<'T>.GetEnumerator` and, coerced to `IEnumerator`, `IEnumerable.GetEnumerator`; for a `ResizeArray<'T>` source the coercion boxes the struct enumerator.

The static type of `src` must be known at the spread; otherwise an error asks for an annotation. With nullness checking on, a nullable `src` is an error, as in FS-1151. A forwarder that type-checks with warnings, such as FS3261 or FS0044, still provides the slot, and the spread reports the warnings. Explicit interface implementations, including those of an F# class, are not visible through the class type; `...(src :> I)` spreads them.

```fsharp
type IName = abstract Name : string
type INamed =
    abstract Name : string
    abstract Id : int

type Item () as this =
    member _.Name = "intrinsic"
    interface INamed with
        member _.Name = "explicit"
        member _.Id = 1
    interface IName with ...this                // Name = "intrinsic"
    // interface IName with ...(this :> INamed) // Name = "explicit"
```

## Composition

An explicit member closes its slot, so it wins over every spread, whatever its position. This differs from FS-1151, where a spread to the right of an explicit field shadows it with a warning: the order of F# member definitions has no meaning. Each open slot is implemented by the rightmost spread that provides it.

```fsharp
type ILog = abstract Log : string -> unit
type IService =
    abstract Log : string -> unit
    abstract Run : unit -> unit
    abstract Stop : unit -> unit

let service (log : ILog) (impl : IService) =
    { new IService with
        member _.Stop () = ()   // wins over impl.Stop
        ...impl                 // implements Run; its Log is shadowed
        ...log }                // implements Log
```

## Evaluation and elaboration

Each source is evaluated exactly once, even when it implements no final slot. A reference source preserves object identity. A value source is captured by value and has the same receiver behavior as an immutable handwritten capture.

- **Object expressions**: before construction, after the base constructor arguments, in textual order across all clauses. The value is bound to a generated immutable local that the members capture.
- **Classes**: evaluate sources once per instance after the explicit `let` and `do` bindings, in textual order. Values used by generated members are stored as needed; constructor parameters and immutable `let` values are not field-free. `...this` requires `as this`, uses no extra field, and keeps the existing runtime initialization checks.
- **Structs**: a constructor parameter is stored in a field when needed. An immutable module-level or static value is also allowed. Another source that needs per-instance storage is an error.

A source is not rejected because it reads a mutable location. The spread captures the evaluated value; later replacement of that location does not retarget the spread, while mutations of a captured reference object remain visible. Use explicit members for live delegation.

The forwarders are ordinary object expression methods or explicit interface implementations, compiled as hand-written ones and marked with `CompilerGeneratedAttribute` and `DebuggerNonUserCodeAttribute`.

## Interactions

- **Signature files**: unaffected, because `interface IB` in a signature lists no members.
- **Quotations**: object expressions cannot be quoted (FS0449). Under `[<ReflectedDefinition>]`, the forwarders of a class get reflected definitions, as hand-written members do.
- **Type providers**: members of provided types participate as intrinsic members.
- **C#** sees ordinary interface implementations.
- **Tooling**: Go-to-implementation on a slot, and find-all-references on a slot or a source member, include the spreads that use them. Hover on `...src` lists the implemented slots. Stepping skips the forwarders into the source member, and the generated local or field is hidden; a breakpoint on a spread binds to the source evaluation. An unprovided slot does not stop checking.

# Changes to the F# spec

- §6.3.8 and §6.9.13 Object Expressions, §8.14.3 Interface Implementations: the grammar, and [Evaluation and elaboration](#evaluation-and-elaboration).
- §14.7 Dispatch Slot Inference: [Open slots](#open-slots), [Resolution](#resolution) and [Composition](#composition), after inference for explicit members and before member bodies are checked.
- §14.8 Dispatch Slot Checking: the dispatch map includes the generated mappings; the one-to-one requirement is unchanged. Remove the published prohibition on byref use in object-expression member implementations, because the current compiler accepts handwritten byref implementations and generated forwarders use the same behavior.

# Drawbacks

- `...` copies fields of records but forwards calls of interfaces.
- Matching by name and signature is implicit: a source or in-scope extension member that matches by accident is used, and changing open modules can change selection.
- A changed source member changes the target silently. A removed one gives an error at the spread, or silently moves the slot to an earlier spread that provides it.

# Alternatives

- **Header form** `interface IB by a with ...` (#132) and the forms of the other suggestions: one source per interface and no relation to `...`. `{ list with member ... }` (#524) is also ambiguous with record copy-and-update.
- **Require `src :> I`**: excludes adapters; `...(src :> I)` already expresses this subset.
- **Replace virtual members too**, or `override ...src`: a spread could silently replace `Equals` and `GetHashCode`. An opt-in form can be added later.
- **Bare `...` for `...this`**: a second way to refer to the object; `as this` stays the only one. The optimizer may later remove its runtime checks when `this` is used only in spreads.
- **Spreads outside `interface` blocks** for abstract base classes: object expressions cover this case.
- **Evaluate `src` on each call**: allows live delegation to a mutable value, but contradicts FS-1151 and repeats side effects of `...(createInner ())`.
- **Reflection proxies or source generators**: no static checks, or code that drifts from the interface.

# Prior art

- **Kotlin** [`by`](https://kotlinlang.org/docs/delegation.html): evaluated once and stored; explicit overrides win; the delegate must implement the interface.
- **Scala 3** [`export`](https://docs.scala-lang.org/scala3/reference/other-new-features/export.html): forwarders implement deferred members and never override concrete ones, as here.
- **Go** [embedding](https://go.dev/doc/effective_go#embedding): outer methods shadow promoted ones.
- **Delphi** [`implements`](https://docwiki.embarcadero.com/RADStudio/Athens/en/Using_Implements_for_Delegation): the delegate wins over the class's own methods, a known source of confusion.
- **C#** ([#234](https://github.com/dotnet/csharplang/discussions/234), [#5514](https://github.com/dotnet/csharplang/discussions/5514)) and **Rust** ([RFC #2393](https://github.com/rust-lang/rfcs/pull/2393)): requests only.

# Compatibility

Not a breaking change. The feature `InterfaceImplementationSpreads` is in preview until it is stable. Under an earlier language version, a spread reports that the feature needs a later one; earlier compilers report FS0010 (or FS0058 for some layouts). Compiled code contains only ordinary classes and interface implementations. FSharp.Core does not change.

# Interop

See [Interactions](#interactions).

# Pragmatics

## Diagnostics

| Number | Kind | Condition |
|---|---|---|
| FS3902, FS3899 | error | spread in an unsupported member list; no source after `...` |
| new | error | type of the source not known at the spread |
| new | error | nullable source |
| new | error | struct source is neither a constructor parameter nor an immutable module-level or static value |
| new | info, off by default | source reads a mutable location; the spread keeps the value read at construction |
| new | error | open slot not provided; names the spread sources (replaces FS0365/FS0366 when the list has spreads) |
| new | warning | spread implements no slot, e.g. `{ new obj () with ...x }`, or every slot it provides is shadowed |
| new | warning | slot provided by more than one spread; report at the later, shadowing spread and attach the earlier provider as a related range |
| new | info, off by default | source member with the slot's name but an incompatible signature, for a slot that is not provided |

The existing dispatch slot diagnostics (FS0017, FS0357–FS0361, FS0365–FS0367, FS0370, FS3213) still apply to explicit members.

## Tooling

See [Interactions](#interactions).

## Performance

Code without spreads does not change. Compile-time work is bounded by the number of spreads, open slots, and candidates considered by normal member resolution. Runtime calls are the same as handwritten forwarders. A captured constructor parameter or class `let` value normally uses an instance field; `this` and immutable module-level or static values add no instance field.

## Scaling

Tests and benchmarks must cover large COM interfaces, machine-generated member lists, many spreads, and overload-heavy sources. No fixed slot or spread limit is proposed.

## Culture-aware formatting/parsing

Not applicable.

# Unresolved questions

1. **Types without a primary constructor (blocking)**: choose and specify construction-time evaluate-once rules and a self identifier for records, unions, and classes with only explicit constructors. Until this is resolved, these forms are outside the RFC; allowing only storage-free sources does not define when their source effects occur.
