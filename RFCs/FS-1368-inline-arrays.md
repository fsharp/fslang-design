# F# RFC FS-1368 - Inline arrays

The suggestion [Support .NET inline arrays](https://github.com/fsharp/fslang-suggestions/issues/1482) is approved in principle for element access, span conversion, `for ... in`, and equality and comparison.

- [x] [Suggestion](https://github.com/fsharp/fslang-suggestions/issues/1482)
- [x] Approved in principle
- [ ] Implementation (partial: a diagnostic in [dotnet/fsharp#21039](https://github.com/dotnet/fsharp/pull/21039); see [section 5](#5-f-declarations-and-equality))
- [ ] [Discussion](https://github.com/fsharp/fslang-design/discussions/875)

# Summary

An *inline array type* is a struct with `InlineArrayAttribute(N)`: the runtime stores `N` copies of its one field.
Most examples use this type:

```fsharp
[<Struct; InlineArray(4)>]
type Buf4 =
    val mutable E0: int
```

One preview language feature, `InlineArrays`, adds four things for such types, declared in F# or in another language:

1. element access, `b.[i]`, with the address of an element, `&b.[i]`;
2. conversion to `Span<T>` and `ReadOnlySpan<T>` where a span is expected, `let s: Span<int> = b`;
3. iteration, `for x in b do ...`;
4. for a type declared in F#: checks on the declaration, and equality, hashing and comparison over every element; and, beyond the suggestion, whose fourth item is about types declared in F#, a warning where an inline array type of another language that defines no equality of its own is compared or hashed.

The span and the address of an element are references into the array's storage.
This RFC calls them the feature's two *borrows* and writes them `span(e)` and `&e.[i]` in its rules (`span(e)` is notation, not source syntax).
The address of a whole inline array, or of a struct that contains one, is written `&b` today, and the rules treat it as a third borrow: the *array address*.
Because `&b` compiles today, this is where existing code can, with the feature on, become an error or lose a tail call.
A borrow of a local must not outlive the local, and the RFC gives the full rules for where a borrow may be returned, stored and passed.

The general lifetime rules for every byref and span are a separate suggestion, [fsharp/fslang-suggestions#1486](https://github.com/fsharp/fslang-suggestions/issues/1486).
Ideally #1486 would come first and supply all the lifetime rules.
The decisions that are open for the F# team are listed in [Unresolved questions](#unresolved-questions).
The three largest are whether a function body that makes a borrow may lose jumps and tail calls (question 1), whether the general rules should come first (question 2), and whether the array address should be a borrow in this RFC (question 3).

## Reading guide

- **The feature** is sections [1](#1-inline-array-types-and-receivers) to [6](#6-other-interactions) of the detailed design: the types and their receivers, element access, conversion to spans, iteration, F# declarations and equality, and other interactions.
- **The lifetime rules and their limits** are sections [7](#7-lifetimes-of-borrows) and [8](#8-known-limits).
- **The compiler prerequisites** are section [9](#9-prerequisites): three corrections of faults that today's compiler has with or without this RFC, and the whole-body test, which this RFC asks for, with the feature on, in function bodies that make a borrow.
- **The decisions** are in [Unresolved questions](#unresolved-questions); the list below names them.

## The seven open questions

1. [Is it acceptable that, with the feature on, a function body that makes a borrow gets the whole-body test and can lose jumps and tail calls?](#lifetime-safety)
2. [Should the general lifetime rules (#1486) come first?](#lifetime-safety)
3. [Should the array address be a borrow in this RFC?](#lifetime-safety)
4. [Should `[<UnscopedRef>]` on F# struct members be honoured with this RFC, and not be left to #1486?](#lifetime-safety)
5. [Should a call that is read cautiously be taken to store every address that it is given?](#lifetime-safety)
6. [Should `b.Fill(0)` work directly, by converting the receiver of a method call?](#the-feature-itself)
7. [Should `=` on an inline array type of another language that does not override both `Equals` and `GetHashCode` be an error, and not the warning that is specified?](#the-feature-itself)

## What this RFC does not protect

The rules check the three borrows, within the function that makes them.
References made in other ways keep today's checks, even when they reach the same buffer:

```fsharp
let firstOnly () : Span<int> =
    let mutable b = Buf4()
    Span<int>(&b.E0)          // accepted, and unsafe: the span is over a local that is gone
```

This program uses nothing of the feature: `&b.E0` is the address of an `int` field, and no borrow.
Today's F# accepts it with no diagnostic, and the feature does not change that.
C# rejects its twin.
The general rules of #1486 would reject `firstOnly`.

In plain words, three things stay unprotected ([Known limits](#8-known-limits)):

- A span or byref that is made with today's syntax, and not from an array address, is checked only as it is today, as above.
- A tail call in a function body that makes no borrow, or that was compiled with the feature off, can leave a borrow pointing into a stack frame that has ended.
- Code of another language, pointers, and the `Unsafe` and `MemoryMarshal` helpers can break what a signature says.

In programs with no inline array, today's F# already has the first two holes and, of the third, pointers, the helpers, and F# code that gives back more than a contract of another language says.

# Motivation

Today an F# struct can carry the attribute, and the runtime honours it, but F# has no operation on the result:

```fsharp
let mutable b = Buf4()
b.[0] <- 1             // FS0039
let s: Span<int> = b   // FS0001
for x in b do ()       // FS0693
```

- Inline arrays of C#, and .NET 10's `InlineArray2<T>` to `InlineArray16<T>`, fail in the same way.
  C# has all three operations.
- The workaround is `MemoryMarshal.CreateSpan(&b.E0, 4)`.
  It needs an accessible field, and nothing checks its length or its lifetime.
- Two `Buf4` values that differ only in element 3 are equal for `=`, `hash` and `compare`, and as collection keys, with no warning.
- On an inline array of C# that overrides neither `Equals` nor `GetHashCode`, `=` and `hash` either throw or silently compare one element.

The new operations make spans over locals easy to write, so they need lifetime rules.
Today's compiler reports a byref to a local that leaves its function (FS3209, FS3228, FS3232).
For spans it has the diagnostics (FS3229, FS3233, FS3234, FS3235), but nothing in a normal compilation triggers them: a function can return `Span<int>(&x)` over its own local, and the caller then reads a dead stack frame.
C# rejects that function.

A span over a local is not safe today even where it is never returned or stored: a tail call can remove the frame while the span still points into it ([Prerequisite 2](#prerequisite-2-a-call-does-not-end-or-reuse-a-frame-that-the-callee-holds-a-reference-into)).

# Detailed design

Everything below applies with `InlineArrays` on, except where the text says "with the feature off".

The rules are written for a compiler in which three faults of the F# 10 compiler are corrected, the second in part ([Prerequisites](#9-prerequisites)): writes through a read-only reference, calls that end or reuse a frame that their callee holds a reference into, and shared storage of a local whose address is taken.
"Today's compiler" means the F# 10 compiler throughout.

## 1. Inline array types and receivers

`S` is an *inline array type* with *element type* `T` and *length* `N` if it is a struct that is not an enum, with exactly one instance field, of type `T`, and an attribute whose full name is `System.Runtime.CompilerServices.InlineArrayAttribute`, with argument `N >= 1`.
A user-declared copy of the attribute counts, as it does for the runtime.

The *built-in operations* are element access, span conversion and iteration.
Each is an error unless both conditions hold:

1. **Runtime support.**
   The target framework's core library defines the attribute (.NET 8 and later).
   Declarations stay legal everywhere.
2. **Usable types.**
   Neither `S` nor `T` is byref-like, and `T` is not a byref type and not a pointer type in IL (`voidptr`).
   A *byref type* is `byref<T>`, `inref<T>` or `outref<T>`.
   A *byref-like type* is a struct type with `IsByRefLikeAttribute` (`Span<T>`, `ReadOnlySpan<T>`), or a type parameter that allows byref-like type arguments.
   `nativeptr<'U>` is allowed in a type that F# declares, which compiles it to a native integer; for a type of another language the field's type in metadata decides.

**The storage check.**
The type that is loaded can differ from the `N` and `T` that a consumer was compiled against.
Each built-in operation MUST behave as if it made this check once its operands are evaluated (for `e.[i] <- v`, `e` and `i`), before it touches the storage:

```fsharp
if int64 sizeof<S> <> int64 N * int64 sizeof<T>
   || RuntimeHelpers.IsReferenceOrContainsReferences<S>() <> RuntimeHelpers.IsReferenceOrContainsReferences<T>()
then raise (NotSupportedException())
```

A loop checks once.
An implementation MAY omit a check that it can prove.
The check is partial: [Compatibility](#compatibility), "Older compilers and binaries", says what it does not detect.
Changing the element type or the length is a binary-breaking change: recompile consumers even where the check passes.

**User members win.**
Element access applies exactly where today's compiler reports FS0039 for a missing `Item` on `e.[i]`: its resolution found no member of any kind, intrinsic or extension.
A member that it finds and that does not apply to the index stays an error.
The loop applies only where today's enumerable extraction fails.
The conversion never applies to a type that declares an `op_Implicit` to a `Span<_>` or a `ReadOnlySpan<_>`.
C# ignores such a member where its built-in operation applies: an `int` indexer, `GetEnumerator`, a conversion to a span of the element type.

**Receivers.**
A *place* is something that has storage: a local, a parameter, a field of a place, an array element, a static field, a *temporary* (a copy that the compiler makes in order to pass its address), or the *target* that a byref points at.
A *receiver* is the expression `e: S` that an operation applies to.
Its *kind* is decided as F# decides today what `&e` is:

- *writable* (`&e` is a `byref`):
  - a `let mutable` local;
  - the target of a `byref` or of an `outref`, the byref result of a call included;
  - `this` of a struct with a mutable field, except in a member of an optional F# type extension;
  - an array element;
  - this assembly's top-level `let mutable`;
  - a mutable field of an object;
  - a `static let mutable`, or a static field of another language that is not `initonly`;
  - a mutable field of a writable struct place;
- *read-only* (`&e` is an `inref`):
  - an immutable local;
  - a by-value parameter;
  - the target of an `inref`, the inref result of a call included;
  - `this` of a struct with no mutable field, or of any struct in a member of an optional F# type extension;
  - an immutable field, instance or `static let`, whose F# type is declared in this assembly;
  - a mutable field of a read-only struct place;
- a *value* (`&e` is not allowed):
  - a call result that is not a byref, a property value included;
  - an immutable top-level `let`;
  - a top-level value or an immutable field of an F# type of another assembly;
  - a field of an anonymous record;
  - a `static val` field (today's compiler does not allow its address: FS3236);
  - an `initonly` field of another language's type;
  - and every field of a struct value.

An element `e.[i]` has the kind of `e`.
A writable receiver writes elements also where the type's one field is immutable.
An operation that is allowed on a value receiver works on a *temporary copy* of the whole receiver, made once for the operation.

F# dereferences the byref result of a call, so `s.[0]`, with `s: Span<Buf4>`, is a writable receiver.
It does not dereference a read of a C# `ref` field: if `rb` has a C# `ref Buf4` field `B`, `rb.B` has a byref type and is no receiver until it is bound, `let r = rb.B`.
The place that the field refers to is writable (read-only for a `ref readonly` field).

## 2. Element access

`e.[i]` or `e[i]`, with one unnamed argument.
The index is checked as the index of an array is checked: against the expected type `int`, with the inference, conversions and warnings of an array's index, and with no lookup of a member for it.
An operation on the element follows today's rules for a place of the receiver's kind:

| Operation on `e.[i]` | `e` writable | `e` read-only | `e` a value |
|---|---|---|---|
| read, `e.[i].X`, `e.[i].[j]` | reads the element | reads the element | reads the copy of `e` |
| `e.[i] <- v`; for a struct element also `e.[i].X <- v`, `e.[i].[j] <- v`, a property setter, a method named `MoveNext` or `GetNextArg` | writes the element | error | error |
| `&e.[i]` | `byref<T>` | `inref<T>` | error |
| any other member call `e.[i].M()` on a struct element | acts on the element | acts on the element if `M` cannot write it, otherwise on a *defensive copy* | acts on the element of the copy of `e` |

The second and fourth rows are about the element's own storage.
Where the element type is a reference type, only `e.[i] <- v` needs a writable receiver.

**A read-only receiver.**
The element behaves as the target of an `inref`.
A write is an error, and so are the calls of the second row, which the compiler treats as writes.
Given [Prerequisite 1](#prerequisite-1-nothing-is-written-through-a-read-only-reference) the same holds one or more fields further down (`e.[i].F.X <- v`), with one exception, as today: a setter, `MoveNext` or `GetNextArg` that cannot write its receiver (a read-only struct, or a `readonly` member of another language) is called in place where the last field is mutable.

Any other member call is made on the element if the member cannot write it: the element type is declared read-only (`IsReadOnlyAttribute`), or is an F# struct, record or union with no mutable instance field of its own, or the member is a `readonly` member of a type of another language.
For a type of this assembly, or one that F# signature data describes, only its fields decide.
For every other type the compiler trusts `IsReadOnlyAttribute` in a *marked* module, one that carries `RefSafetyRulesAttribute(11)` ([How a call is read](#how-a-call-is-read)).
Elsewhere it trusts the attribute only if the assembly has no F# signature data and neither references nor links FSharp.Core.

In every other case the member is called on a defensive copy: the element is not changed, and a reference that the member returns into its receiver refers to the copy.
The existing warning FS0052, off by default, reports the copy.
Unlike a field of an immutable local today, an element of a read-only receiver is never written by a member call, also where its type was not declared in F#, except by a member that was compiled without the correction of Prerequisite 1 and writes a field of a nested struct.
An extension member is no such call: for an `inref` first parameter it is given the address of the element itself, with no copy.

Where the element type is a type parameter that is not known to be a reference type, every member call on an element of a read-only receiver, a setter and `MoveNext` included, acts on a copy, with no diagnostic, as on every `inref` target of such a type today.
On a value receiver it acts on the element of the copy of `e`.

**A value receiver.**
A call that needs the element's address is given the address of that element of the temporary copy, and no second copy is made.

**What code is generated.**
After the storage check, the operations behave as if they indexed a span over the storage: `MemoryMarshal.CreateSpan(&Unsafe.As<S, T>(&e), N)`, or `MemoryMarshal.CreateReadOnlySpan(&Unsafe.As<S, T>(&Unsafe.AsRef(&e)), N)` for a read-only `e`.
The generated code need not index such a span: the reads of the built-in loop repeat no bounds check ([Iteration](#4-iteration)).
The lifetime of a borrow is defined by [section 7](#7-lifetimes-of-borrows), not by the signatures of these helpers.
The access is one construct until IL is generated ([Prerequisite 2](#prerequisite-2-what-the-whole-body-test-counts)).

**Further rules.**

- *Order.*
  `e` is evaluated once, then `i`, then the storage check, then the bounds check, then `v`.
- *Constant index.*
  An `int` literal or `[<Literal>]` constant outside `0 .. N-1` is a compile-time error.
  Any other bad index throws `IndexOutOfRangeException`.
- *Not a member.*
  `b.Item(i)` stays an error, and a statically resolved member constraint on `Item`, `get_Item` or `set_Item` is not satisfied.
- *Slices.*
  `b.[1..2]`, `b.[^1]` and `b.[0, 1]` are no built-in access and keep today's result.
- *Pointers.*
  `&&e.[i]` and `fixed &e.[i]` are allowed where `&&e.f` and `fixed &e.f` are allowed today for a field `f` of `e`.
  No rule tracks the pointers.
- *Closures and resumable code.*
  An access whose borrow ends with the expression (`b.[i]`, `b.[i] <- v`, `b.[i].X <- v`) is valid wherever a field access of `b` is valid, except in quotations ([Other interactions](#6-other-interactions)) and in one context of object expressions ([Closures](#closures)).

## 3. Conversion to spans

The *inline array conversion* is a type-directed conversion, tried last:

```fsharp
let w: Span<int> = b                  // span(b)
let r: ReadOnlySpan<int> = b
let n = M(b)                          // given M: ReadOnlySpan<int> -> int
```

It applies when the known type is `Span<U>` or `ReadOnlySpan<U>`, the expression has an inline array type with element type `T`, the type declares no `op_Implicit` to a span, `U` unifies with `T`, and none of the existing type-directed conversions of FS-1093 applies (`op_Implicit` among them).
The condition on `op_Implicit` is deliberate: a type that declares any implicit conversion to a span, also to a span of another element type, has taken the conversion into its own hands.
It yields `span(e)`: either span type from a writable receiver, `ReadOnlySpan<T>` only from a read-only receiver, and an error on a value receiver.

- **Unsolved element types.**
  `U` may be an inference variable: `let s: Span<_> = b` solves it to `T`.
  So the generic methods of `System.MemoryExtensions` accept an inline array.
- **Method calls** resolve first as today, without the conversion.
  Only if no candidate is applicable does resolution make a second pass with it.
  So the conversion changes no call that resolves today.
- **The kind of the receiver is not part of applicability.**
  If a `Span<T>` overload is selected and the argument is a read-only receiver, the conversion is then an error, as in C#.
- **A `Span<T>` and `ReadOnlySpan<T>` pair of overloads** is resolved as for an `int[]` argument: ambiguous (FS0041) without priorities, and by the library's `OverloadResolutionPriorityAttribute` in a compiler that implements FS-1338.
  This RFC adds no preference of its own.
- **Method-call syntax.**
  The conversion applies to arguments, not to the receiver of a call.
  `b.Fill(0)` stays an error: write `(b: Span<int>).Fill(0)`.
- **Statically resolved member constraints** ignore the conversion, as they ignore the others.
- **Warning.**
  A new warning, off by default, reports each use of the conversion.

## 4. Iteration

For a loop that no sequence, list or array expression and no computation expression translates:

```fsharp
for x in e do body      // for i = 0 to N - 1 do (let x = e.[i] in body)
for pat in e do body    // for i = 0 to N - 1 do (match e.[i] with pat -> body | _ -> ())
```

`e.[i]` is the built-in element read.
For a value loop variable:

1. *Which place is read is fixed once, before the loop.*
   A value receiver is copied once.
   For any other receiver, every operand of the receiver expression is evaluated once, in the order in which `&e` evaluates them.
   The place itself is read live: an element that the body writes is seen by a later iteration.
2. *The storage check is made once.*
   The reads repeat neither it nor a bounds check.
3. *Each iteration binds a fresh `x` to a copy of the element.*
   With a pattern, an element that does not match is skipped, and a pattern that can fail gets today's warning FS0025.
4. *The loop keeps no address of the frame that it takes itself.*
   Where the receiver expression names a by-value parameter, a temporary or a local that is not a byref, or a field or an element inside one, an implementation MUST NOT keep the address of the place, or of a part of it, across the loop.
   Where the receiver is reached through a byref, an inref or an outref, such as the byref result of a call, the loop keeps that byref, which is treated as a byref local that is bound before the loop.

So this loop makes no borrow of its own.
Its reads are ordinary element reads: over an element of an inline array (`for x in outer.[k] do`), each read `outer.[k].[j]` takes the address of the element `outer.[k]`, as an access one level down that acts on a struct element in place does.
That makes the body one that makes a borrow, and where `outer` is in the body's own frame the address always counts in the whole-body test ([Prerequisite 2](#prerequisite-2-what-the-whole-body-test-counts)).
It is not kept across the loop.

**A byref or inref loop variable** (for FS-1348, byref iteration variables, where that proposal is accepted).
The place is fixed once and the storage check is made once, as in points 1 and 2.
Each iteration binds `x` to `&e.[i]`: a borrow of `e`, held for the loop.
`x: T byref` needs a writable receiver, `x: T inref` a writable or read-only one, and both are errors on a value receiver.

**User enumerators win.**
A type for which today's enumerable extraction succeeds is iterated as today, through its `GetEnumerator` (its own or an extension) or its `IEnumerable<T>`, on a hidden copy of the collection.
A type with its own `Item`, for which today's enumerable extraction fails, gets the built-in loop, which does not call that `Item`.

**Inside comprehensions** a `for` that the sequence, list, array or computation expression translates keeps today's meaning.
Where that fails on an inline array type, the error SHOULD suggest an index loop.

## 5. F# declarations and equality

**Declarations.**
For an F# type that has the attribute:

1. It MUST be a struct with exactly one instance field.
   It MUST NOT be a record, a union or an enum.
2. `N` MUST be a positive constant.
   `StructLayout` MUST NOT be `Explicit` and MUST NOT set `Size`.
3. A signature file and its implementation MUST agree on the attribute and on `N`, and the signature MUST show the field.
   A struct with a primary constructor cannot show its field in a signature, so it cannot be declared in a signature file.

**Generated members.**
Where equality, hashing or comparison is generated today and the two conditions of [section 1](#1-inline-array-types-and-receivers) hold, the generated members MUST treat the type as a struct with `N` fields of type `T` in index order: the same members and interfaces, and the same semantics for each element; the generated hash combines the elements as today's generator combines the fields of a struct with those `N` fields, so the two hashes are equal.
They MUST make the storage check before they read elements, and MUST NOT let a reference to `this` leave.

The assembly MUST record on the type that its members cover every element, with a custom attribute that older compilers ignore.
The compiler synthesises the attribute's type, as an internal type, in each assembly that needs it, and a consumer recognises it by its full name, so neither FSharp.Core nor F# signature data changes.
Its name is fixed with the implementation.
A reference assembly MUST keep the record: the attribute on the type, and the attribute's type.

**Members that cover only the first element.**
[dotnet/fsharp#21039](https://github.com/dotnet/fsharp/pull/21039) implements only a diagnostic for generated members that cover just the first element: a warning, and an error under a preview feature, for length `N = 1` as well.
Under this RFC it is a warning, the *first-element warning*, for `N > 1` only, and is not reported where the generated members cover every element.

**With the feature off,** or where a condition fails, the members are generated as today, over the first element, and the first-element warning is reported at the declaration when `N > 1` and the type has generated members, under every `--langversion`.
Where the generated members cover every element, neither that warning nor an error in its place is reported at the declaration for the type's own generated members.
Where the feature is off or a condition fails, this paragraph wins over "Generated members" above: the type keeps the members, equality and comparison that it has today.

**Across assemblies.**
With the feature on, the first-element warning is also reported at a use of the generated equality, hashing or comparison of an F# inline array type with `N > 1` from an assembly that lacks the record above: wherever the compiler solves an `equality` or `comparison` constraint for the type, alone or inside a structural type, or resolves a call of one of its generated members.
It is not reported for equality or comparison that the type declares itself (`[<CustomEquality>]`, `[<CustomComparison>]`): only a generated member counts.
An F# record, union or struct that has a field of such a type reports the warning for that type at its declaration, where the declaration is compiled with the feature on and its generated equality, hashing or comparison would read the field, alone or inside a structural type.
A use of `=`, `hash` or `compare` on its values then reports nothing more for that field.
The struct may itself be an F# inline array type.
Where only a type argument brings in such a type, the warning is reported at the use, as for the default-equality warning below.

**Types not declared in F#.**
Such an inline array type has no equality of its own unless it overrides both `Object.Equals(obj)` and `Object.GetHashCode()`.
Without both, `=`, `hash` and collection keys can get the runtime's default, below.
Ordering uses the type's `IComparable`, but the warning is reported for comparison too, because code with a `comparison` constraint may use `=` and `hash`.
The type satisfies the `equality` and `comparison` constraints as it does today, and the compiler MUST report a new warning, on by default, the *default-equality warning*:

- *at a use:* wherever it solves an `equality` or `comparison` constraint for such a type, alone or inside a structural type (a tuple, an anonymous record, an array, or an instantiation of an F# type whose type parameter carries equality conditionally, such as `option` or `list`): for `=`, `hash`, `compare`, the ordering operators, `List.sort`, and a key of a `Set`, of a `Map`, or of a `Dictionary` without a comparer;
- *at a declaration:* of a record, union or struct declared in F#, an F# inline array type over such an element type included, whose generated equality, hashing or comparison would read a field of such a type, alone or inside a structural type.
  The declaration keeps every member and interface that is generated today.

No warning is reported for a member that the declaration supplies or disables itself (`[<CustomEquality>]`, `[<ReferenceEquality>]`, `[<NoEquality>]`; for comparison `[<CustomComparison>]`, `[<NoComparison>]`): only a member that is still generated counts.
One expression or one declaration reports once, however often the type occurs in it.
A use of `=`, `hash` or `compare` on a value of such a record, union or struct reports nothing: the warning stands at its declaration.
A generic record such as `type Wrapper<'T> = { Value: 'T }` is no such record: its declaration reads no field of such a type.
So `Wrapper<ForeignBuffer>`, where `ForeignBuffer` is such a type, reports at the use.

The runtime's default for a type that overrides neither member reads element 0 only on .NET 8.
From .NET 9 it throws `NotSupportedException`.
On .NET 10, hashing certain structs that contain the type ends that for the rest of the process: a struct whose first field is the type, directly or as the first field of a nested struct, did so; a struct in which an `int` field or a non-null object field stands before it did not.
From then on the default reads only element 0 of the array, silently, for the type and in every struct that contains it.
[The runtime's source](https://github.com/dotnet/runtime/blob/e90aefe1c96f1632dd6892fb72fc179ef60d64a6/src/coreclr/vm/comutilnative.cpp#L1597-L1785) at .NET 10.0.16 explains the change: the exception is raised only while the runtime has not yet recorded how the type may be compared, and hashing a containing struct can record that without raising it.
The warning has no condition on `N`: on .NET 10 the default throws for `N = 1` too.

**Not covered.**
The warning is static.
`HashSet<T>`, a `Dictionary` with a comparer, a boxed `Equals`, `Unchecked.equals`, C# callers, a generic type of another language (`KeyValuePair<_, _>`), a struct of another language that has a field of such a type, an exception declared in F# that carries one, and a record, union or struct that contains one or an F# inline array type, of an F# assembly that was built with the feature off, solve no such constraint: they report nothing, and get whatever the type has at execution time.

## 6. Other interactions

- **Quotations.**
  The built-in operations are errors in quotations, in `[<ReflectedDefinition>]` bodies, and in `query` and LINQ expression trees, as an access to an element of a span is today.
- **Type providers.**
  Generative provided types follow the rules for types not declared in F#.
  Erased types are never inline array types.
- **FS-1350** (params collections).
  Its compiler-made buffers are not F# declarations, and only its own rules apply to them.
- **A warning for a span over a local.**
  [dotnet/fsharp#21155](https://github.com/dotnet/fsharp/pull/21155) proposes a warning, under a preview feature of its own, where a span that is built from the address of a local is returned or stored where it can outlive the local.
  It would fall on many programs that [these rules](#7-lifetimes-of-borrows) reject, and also on `firstOnly` and on a local whose type is a type parameter, which these rules accept.
  Where a rule of this RFC reports an error, that warning is not reported for the same place.
- **Out of scope:** byref-like buffers and elements, array and list patterns on inline arrays, multi-dimensional access, collection expressions, construction from a list of elements.

## 7. Lifetimes of borrows

An inline array adds no new kind of lifetime.
An element has the storage scope of its array, and so do `&e.[i]` and `span(e)`.
In outline, the three checks below apply one rule: a reference may go only to a destination whose required scope is no wider than the reference's own.
The sections that follow define the scopes and the checks, and say which failures are reported.

The rules work in three steps:

- *Scopes.*
  Every place and every value gets its scopes.
- *What derives.*
  One closure over the function finds everything that derives from a borrow.
- *Checks.*
  The return, store and call checks are made, and a failure is an error where, and only where, the reference that is too narrow derives from a borrow.

The whole-body test stands apart from these: it rejects no program, and decides which calls in return position stay ordinary calls ([Tail calls](#tail-calls)).
The rules also report errors outside the three checks: see [Closures](#closures), [A mark with another number](#a-mark-with-another-number) and [`ref` fields to byref-like types](#ref-fields-to-byref-like-types).

The terms of the rules, in short, each linked to its definition:

| Term | In short |
|---|---|
| [place](#1-inline-array-types-and-receivers) | something that has storage: a local, a parameter, a field of a place, an array element, a static field, a temporary, or the target that a byref points at |
| [reference](#what-is-reported) | a value of a byref type or of a byref-like type |
| [borrow](#what-is-reported) | `span(e)`, `&e.[i]`, or an array address |
| [array address](#what-is-reported) | the address of a place whose type is an inline array type, or a struct type that contains one; a receiver's address is one only where the call is read by signature and the member, or its property, carries `UnscopedRefAttribute` |
| [derives from a borrow](#what-derives-from-a-borrow) | everything that the scope rules reach from a borrow, or from a copy that a built-in operation makes, through the scopes that they compute and the stores that they see. The three checks report only a reference that derives |
| [scope](#scopes-and-blocks) | how long something lives, as seen from one function: `caller`, `return-only`, or a *block* of the current function (the body of a function, or a loop) |
| [storage scope](#the-scope-of-a-place) | of a place: the widest scope in which a reference to it may exist |
| [holds](#the-scope-of-a-place) | of a place of byref-like type: the scope that a value read from it has, and that a value stored in it must at least have; two kinds of place give less on a read than they accept on a store |
| [carries](#the-scope-of-a-value) | of a byref whose target is byref-like: what that target gives on a read through the byref, and what it accepts on a store through it |
| [marked](#how-a-call-is-read) | of a module: it carries `RefSafetyRulesAttribute(11)` |
| [by signature, cautiously](#how-a-call-is-read) | how a call is read: by the callee's declared signature, for a marked module's non-virtual members and structs' own members; cautiously for every other call, where every value and address contributes and every address is storable |
| [contribution](#how-a-call-is-read) | a value or an address that an argument gives the callee and that may come back out of the call; an address is *storable* if the callee may also store it through a target of the call |
| [writable target](#how-a-call-is-read) | a byref-like place that the callee can write |

One function that the rules accept:

```fsharp
let middle (s: Span<int>) : int = (s.[1] + s.[2]) / 2

let median4 (sample: int -> int) : int =
    let mutable b = Buf4()         // a local: its storage scope is the function's block
    for i in 0 .. 3 do
        b.[i] <- sample i          // element access: a write; nothing of it outlasts the expression
    let s: Span<int> = b           // span(b), a borrow of b: s holds the function's block
    MemoryExtensions.Sort s        // a library method of a marked module, read by signature: it has no target to store s in
    middle s                       // a function of this assembly, read cautiously: s contributes, but the result is an int
```

No reference leaves `median4`: its result is an `int`.
The borrow of `b` counts in the whole-body test, so `middle s` stays an ordinary call ([Tail calls](#tail-calls)), and `b` is still allocated while `middle` reads it.

### What can go wrong

A borrow refers to the storage of the place that it is taken from.
Three programs show the ways in which it can outlive that storage.
Later examples use `Holder` and `stash` again.

```fsharp
[<Struct; IsByRefLike>]
type Holder =
    val mutable S: Span<int>
    new (s: Span<int>) = { S = s }

let bad1 () : Span<int> =
    let mutable b = Buf4()
    b                                  // error (return check): the span would outlive b

let bad2 (h: byref<Holder>) =
    let mutable b = Buf4()
    h.S <- b                           // error (store check): the caller's holder outlives b

let stash (h: byref<Holder>) (x: byref<int>) = h.S <- Span<int>(&x)
let bad3 (h: byref<Holder>) =
    let mutable b = Buf4()
    stash &h &b.[0]                    // error (call check): stash may store the address in h
```

So there are three checks: the *return check*, the *store check* and the *call check*.
Each compares two *scopes*, which the next sections define.

### What is reported

A *reference* is a value of a byref type or of a byref-like type; a class is not one.
The rules compute scopes for every reference in a function, and report an error only for a reference that *derives from a borrow* ([below](#what-derives-from-a-borrow)).
Every other reference is checked as today: the existing errors for a byref that leaves its function and the existing rules on where a reference may be placed stay.

There are three borrows: `span(e)` and `&e.[i]`, which only the feature makes, and the array address.
**The address of a place whose type is an inline array type, or a struct type that contains one in a field at any depth, is also a borrow, whether the source writes `&` or the compiler takes the address, and whether of the place or of a copy.
One address is excepted: the receiver of an instance member call, unless the call is read by signature and the member, or its property, carries `UnscopedRefAttribute`.**

```fsharp
let ok1 (b: byref<Buf4>) : Span<int> = b      // accepted: a borrow of the caller's buffer may be the result
let bad4 () : Span<int> =
    let mutable b = Buf4()
    ok1 &b                                    // error (return check): &b is a borrow of the local b
```

- *An address is a reference value* that the program passes, stores, binds or returns.
  A field read or write (`b.E0 <- 1`) makes none and is no borrow.
- *Contains* is decided over the instance fields of struct types, with type arguments substituted: `struct (Buf4 * int)` contains one.
  A place whose type is a type parameter is not such a place.
- *The compiler takes the address by itself*
  - for a receiver,
  - for the first argument of an extension member whose first parameter has a byref type (of a copy, where that argument is a value such as a call's result),
  - for the hidden local of an omitted `out` argument,
  - and for the temporary that holds the default of an omitted optional argument of a byref parameter.

  (For an F# parameter that is `[<Optional>]` with no default value, today's compiler passes a null reference instead.)
  A `ref` cell that is given for a `byref` parameter of a method passes the address of its contents, a field of an object.
  For any other written argument it takes none: `M(w)` for an `inref` parameter is an error, and `M(&w)` is the form where the parameter is not optional.
- *The exception* is about the whole place (`b.M()`), and covers enumerator loops, `use`, generated equality and defensive copies.
  The first argument of an extension member is no receiver.
  The address of an element, or of a field path inside the element's own storage, is always the borrow `&e.[i]`, also for the receiver of `e.[i].M()` and of `e.[i].F.M()` where the call is made in place.

Reporting only what derives from a borrow keeps existing programs compiling except where an array address fails a check, and in one rare case ([Compatibility](#compatibility)).

Two errors are reported whatever the function borrows: a variable in the receiver of a built-in operation, in one closure context ([Closures](#closures)); and an expression that names a `ref` field to a byref-like type ([`ref` fields to byref-like types](#ref-fields-to-byref-like-types)).

### Scopes and blocks

A *scope* says how long something lives, as seen from one function.
It is one of:

- `caller`: it outlives the current call, and may be stored wherever the caller could store it;
- `return-only`: it may leave the current function only as its result, or through an `out` parameter;
- a *block* of the current function.

`caller` is wider than `return-only`, which is wider than the function's block, which is wider than the blocks nested in it.

A *function* is anything with its own body and parameters: a let-bound function, a member, a constructor, a lambda, a member of an object expression, a static initialiser, a value with explicit type parameters.
One lambda is no function of its own: a lambda that stands directly as the right-hand side of a top-level `let`, of a `let` of a class, or of a `static let`, which the compiler counts into that definition's parameters.
There are two kinds of block: the body of a function (the *function's block*), and a loop (the body of a `for` loop with its loop variable; the condition and body of a `while` loop).
Each iteration is a new instance of the loop's block.
A `let`, a branch of `if`, a rule of `match` and the parts of `try` are not blocks; [Prerequisite 3](#prerequisite-3-a-local-whose-address-is-taken-keeps-its-own-storage) makes that sound.
Every local and every temporary belongs to the innermost block that contains it.

### The scope of a place

Every place has a *storage scope*: the widest scope in which a reference to it may exist.
A place of byref-like type also *holds* a scope, fixed when the place is created: a value read from it has that scope, and only a value at least that wide may be stored in it.
Two kinds of place *give* less on a read than they *accept* on a store: the target of an `out` parameter, and one kind of target in a [body behind a contract](#bodies-behind-a-contract).

```fsharp
let ok2 (b: byref<Buf4>) : byref<int> = &b.[1]     // accepted: the target of b is return-only, as for the span in ok1
let ok3 (a: Buf4[]) : Span<int> = a.[0]            // accepted: an array element is caller
let ok4 () : int =
    let mutable b = Buf4()
    let s: Span<int> = b                           // accepted: s stays in the function's block
    s.[0]
let bad5 (b: Buf4) : ReadOnlySpan<int> = b         // error (return check): a by-value parameter
let bad6 () =
    let mutable b = Buf4()
    let mutable last: Span<int> = b                // last holds the function's block
    for i = 0 to 3 do
        let mutable c = Buf4()
        last <- c                                  // error (store check): c is in the loop's block
```

| Place | Storage scope | What it holds, if it is byref-like |
|---|---|---|
| a local: a `let`, `use`, pattern, loop or exception variable, or a hidden local that a translation introduces | its block | the scope of its first value |
| a by-value parameter | the function's block | `caller` |
| the target of a `byref` or `inref` parameter | `return-only` | `caller` |
| the target of an `out` parameter (`outref<T>`, or `[<Out>]` on a `byref`: in metadata the `Out` flag without the `In` flag) | the function's block | it gives the function's block and accepts `return-only` |
| `this` of a struct, in a member | the function's block | `caller` |
| `this` of a struct, in a constructor | the function's block | it accepts `return-only`; nothing reads it, since a struct constructor cannot name `this` |
| a field of a struct place | that of the struct | what the struct holds |
| a field of an object; an array element; a static field; a top-level `let mutable` | `caller` | (never byref-like) |
| the target of a byref expression `r`: a byref local, the byref result of a call, a conditional between byrefs | the scope of the value `r` | the scopes that `r` *carries* for reads and stores (what its target gives and accepts) |
| the place that a C# `ref` field `q.F` refers to | the scope of the value `q` | |
| an element of an inline array place | that of the receiver | |
| a temporary | its block | the scope of the value stored |
| inside a closure, a variable that the closure captured | the closure's own block | |

Five things complete the table.

- *An `out` target.*
  A caller that reads the call by signature does not count what its `out` argument held before the call among the things that can come out of the call.
  F# has no definite assignment, so a read of an `out` parameter may see that old value, and gives only the function's block.
- *Addresses follow the generated code.*
  The scope of an address is the storage scope of the storage whose address the generated code passes.
  Where the compiler passes the address of a copy, that storage is a temporary of the function, whatever the source expression names.
  An implementation MUST compute scopes from the same decision by which it generates code.
  Two exceptions: an omitted optional argument of a byref parameter for which the compiler passes a null reference is taken to pass the address of a hidden local (rule 10 of [The scope of a value](#the-scope-of-a-value)); and a `let mutable` local that a closure captures keeps the scope of its block, also where the compiler moves it to the heap, which can depend on optimisation.
- *Class bindings.*
  Whether a class binding, a primary-constructor parameter or a `static let` binding is a field is set out in the appendix: [Class bindings](#class-bindings).
- *A byref parameter that is not written as a simple name.*
  Which parameters those are, and what scope a borrow of what one binds has, is set out in the appendix: [A byref parameter that is not written as a simple name](#a-byref-parameter-that-is-not-written-as-a-simple-name).
- *`this` of a struct is always in the function's block.*
  `[<UnscopedRef>]` on a member of an F# struct has no effect on how its body is judged, as today; honouring it is left to #1486.
  The author of a struct that wraps a buffer writes a function that takes the struct by reference:

```fsharp
[<Struct>]
type W =
    val mutable Data: Buf4
    member this.AsSpan() : Span<int> = this.Data        // error (return check): this is in the member's block
let asSpan (w: byref<W>) : Span<int> = w.Data           // accepted: the target of w is return-only
```

A caller that returns `asSpan &w` for its own local is an error, as `ok1 &b` is in `bad4`: `&w` is an array address.

### The scope of a value

Every expression has a *value scope*: the widest scope into which its value may go.

```fsharp
let ok5 (b: byref<Buf4>) (a: Buf4[]) (c: bool) : Span<int> =
    let s: Span<int> = b
    let t: Span<int> = a.[0]
    if c then s else t                 // accepted: the narrower branch is return-only
let bad7 () : Span<int> =
    let mutable b = Buf4()
    Holder(b).S                        // error (return check): the new Holder is as narrow as b, and so is its field
```

1. A value that is not a reference has `caller`, and so has a default value (`Span<int>()`, an omitted optional argument of a by-value parameter).
2. A read of a byref-like place has the scope that the place gives.
3. `&p` has the storage scope of `p`.
   If `p` is byref-like, the byref also carries what `p` gives and what `p` accepts.
   A byref local or parameter that is used as a value has the scopes that it was bound with.
4. `span(e)` has the storage scope of `e`.
   `&e.[i]` is a byref to the element, which has the storage scope of `e`.
5. An expression whose value is the value of one of its subexpressions (the body of `let`, the last expression of a sequence, a branch of `if`, a rule of `match`, a body or handler of `try`, a parenthesised or annotated expression) has the narrowest scope among them.
   If it is a byref to a byref-like target, it carries the narrowest scope that any of them gives and the widest that any of them accepts.
6. A record or union-case construction of a byref-like type has the narrowest scope of its field values.
   A copy-and-update expression counts the fields that it does not replace as well.
7. A field `e.f` of byref-like type, where `e` is a byref-like value that is not a place, has the scope of `e`.
   A read of a C# `ref` field `e.F`, which F# types as a byref, has the scope of the value `e`, whether `e` is a place or not.
8. A pattern variable is a local whose first value is the part of the input that it matches.
9. A call has the scope that [How a call is read](#how-a-call-is-read) gives its result.
10. A construct that F# defines by translation is checked as its translation, with the locals and temporaries that the translation introduces, among them: a `for ... in` loop over an enumerator, `use`, a conversion that calls `op_Implicit`, a property setter, an active pattern, an object initialiser, and an omitted `out` argument or an omitted optional argument of a byref parameter, for which the compiler passes, or is taken to pass, the address of a hidden local.
    In an enumerator loop the hidden copy of the collection and the enumerator are locals of the block that contains the loop.

### How a call is read

As a rule of thumb, the signature of a callee is believed only for a non-virtual member, or a struct's own member, of a module that carries C#'s reference-safety mark.
For every other call the rules assume that anything that is passed in may come back out or be stored.

A *call* is an application of a method, a let-bound function, a constructor, a property or indexer accessor, an operator, an active pattern, a delegate's `Invoke`, or a member through `base`.

A *module* is a compiled .NET module, for most libraries the assembly.
It is *marked* if it carries C#'s reference-safety *mark*, `RefSafetyRulesAttribute(11)`: its compiler held its bodies to C# 11's lifetime rules.
C# 11 and later emit the mark.
F# does not emit it under this RFC.

```fsharp
// C#, a marked module:
//   public static class Lib {
//       public static Span<int> Skip(Span<int> data, int n);
//       public static Span<int> Find(scoped ReadOnlySpan<int> key, Span<int> table);
//   }
//   public interface IEcho { Span<int> Echo(scoped Span<int> s); }
let ok6 (table: Span<int>) : Span<int> =
    Lib.Skip(table, 1)       // accepted: read by signature; only table can come back
let bad8 (table: Span<int>) : Span<int> =
    let mutable k = Buf4()
    Lib.Find(k, table)       // error (return check): read by signature; scoped is not read, so the key may come back
let bad9 (e: IEcho) : Span<int> =
    let mutable b = Buf4()
    e.Echo(b)                // error (return check): read cautiously; s may come back
let ok7 (e: IEcho) : int =
    let mutable b = Buf4()
    e.Echo(b).[0]            // accepted: the result stays in the function
```

**What a call is given.**
The receiver is the first argument.
A receiver of a class, interface or delegate type, or of a type parameter that is known to be a reference type, is an object reference and gives nothing.
A receiver of a struct type, or of any other type parameter, is passed by address: the address of the place, or of a copy where the compiler makes one.
An extension member's first argument is an ordinary argument.
A member of an optional F# type extension (one that is not in the same module, or the same namespace declaration group, as the type) takes a struct by value: its body sees a read-only copy.
An argument can give the callee two things:

- its *value*: for a by-value argument of byref-like type, its value scope; for a byref argument whose target is byref-like, what the target gives;
- its *address*, for a byref argument: the storage scope of its target.

Those that may come back out of a call are its *contributions*.
An address is *storable* if the callee may also store it through a target of the call.

**Two readings.**
The module of the callee decides, by its mark.

*By signature.*
A call is read by the callee's declared signature if the callee belongs to a marked module and is one of these:

- a *non-virtual member*: one whose method is not `virtual` in metadata (a let-bound function, a constructor, a static member, a non-virtual instance member, an extension member), or any member that is called through `base`, though its method is virtual.
  It stays one where its receiver is of a type parameter that is constrained to a class;
- a *struct's own member*: a member that the struct declares, called by its own name on a receiver whose static type is the struct, whatever the flags of its method (`e.MoveNext()` on an enumerator struct).

In this reading no parameter is `scoped`: as in [FS-1350](https://github.com/fsharp/fslang-design/pull/848), `ScopedRefAttribute` is not read. The RFC for `ref` fields (suggestion #1143) adds `scoped` for all features.
The value of a by-value argument contributes.
The value of a `byref` or `inref` argument contributes.
Its address contributes; the address of `this` contributes only if the member, or its property, carries `UnscopedRefAttribute`.
The address is storable only if its parameter carries `UnscopedRefAttribute` and is not `this`.
An `out` argument contributes nothing, or only its address if its parameter carries `UnscopedRefAttribute`.

*Cautiously.*
Every other call is read cautiously:

- a call of a member of the current assembly or of any unmarked module, also through `base`;
- of a virtual member of a class, also on a sealed class and also where the method is `final`;
- of an interface member, also on a struct receiver;
- of a static abstract member;
- of a delegate;
- and a *trait call* (a call through a statically resolved member constraint).

The body behind such a call may be F# code that nothing checked, or is selected at execution time.
In this reading every value and every address contributes, every address is storable, and an `out` parameter is read as a `byref` parameter.

The reading depends on the callee alone, never on whether the call is given a borrow.

**The result of a call.**
A byref-like result has the narrowest of `caller` and every contribution.
A byref result has, as the storage scope of its target, the narrowest of `caller` and every contribution, values and addresses alike.
If that target is byref-like, the byref carries the narrowest scope given, and the widest scope accepted, by the byref-like targets of those byref arguments whose addresses contribute; with no such target it carries `caller`.

**Targets.**
The *writable targets* of a call are the byref-like places that the callee can write: the target of each `byref` argument whose target type is byref-like, and a byref-like receiver that is passed by address, unless the member cannot write through `this`.
A member *cannot write through `this`* if it is neither a constructor nor an `init` accessor and its struct, or the member itself, is declared read-only (`IsReadOnlyAttribute`); for a struct that F# compiled, only the struct's fields decide: the member cannot if the struct has no mutable instance field.
In the cautious reading no read-only promise is believed: the target of each `inref` argument of byref-like target type, and every byref-like receiver that is passed by address, is a writable target too.
The *out targets* are the targets of `out` arguments of byref-like type, in a call that is read by signature.

**Hidden locals.**
An object initialiser, `T(args, P = v)`, and an omitted `out` argument make the compiler declare a local that the source does not show, and pass its address.
Such a local holds the narrowest of: `caller`; the value that it is created with; every value that a field initialiser stores in it; and everything that the call check compares with it as a target.
Where its own address is among those things, as for a setter or a callee that is read cautiously, the local holds its own block, and its value cannot leave the function.
The hidden local of an omitted optional argument is not such a local: it holds `caller`.

**Calls that the compiler chooses.**
How the `Dispose` call at the end of `use` and of a `for ... in` loop, and a call of a member of `Object` or `ValueType`, are read on a struct receiver is set out in the appendix: [Calls that the compiler chooses](#calls-that-the-compiler-chooses).

**Trait calls and `inline`.**
A trait call names no member when the body is checked.
It is read cautiously, so its result is no wider than its receiver and its reference arguments.
The member that solves the constraint is not tested.
The checks are made on the code as written, before inlining: the body of an `inline` function is checked once, against its own parameters, and a call of it is a call like any other.

### What derives from a borrow

```fsharp
let bad10 () : Holder =
    let mutable x = 1
    let mutable b = Buf4()
    let mutable h = Holder(Span<int>(&x))   // today's syntax: by itself, h is checked as today
    h.S <- b                                // accepted (store check); the store makes h derive from a borrow
    h                                       // error (return check): h holds the function's block
```

*Derives* has no cases of its own: it follows the scope rules.
It starts from every borrow: the feature's two, written by the user or taken by the compiler (for the receiver of `e.[i].M()`, for the first argument of an extension member called on `e.[i]`, for a byref loop variable), and every array address.
It also starts from every copy that a built-in operation makes: the temporary copy of a value receiver, and every defensive copy of an element or of a field path inside an element.
The variable of the built-in loop is a copy that an element read made, and is not among them.

A value derives from a borrow if it is a borrow, or the address of such a copy or of a place inside it, or if any rule above computes one of its scopes from the scope of something that derives, whether or not that scope was the narrowest.

A place derives from a borrow if it is such a copy or lies inside one, or if a value that derives is stored in it, or in a place inside it to any depth.
The store may stand anywhere in the function, whatever the order of statements: as the place's first value; by an assignment; or by a call to which the value contributes and of which the place is a target (wider than the [call check](#the-three-checks) on purpose: this step can only report more, never accept more).
It may be direct or go through a byref that may point into the place.
A byref *may point into* a place if it is

- `&p` for the place or a place inside it;
- a byref local or pattern variable bound to such a byref;
- an expression whose value is that of a subexpression which is such a byref (rule 5 of [The scope of a value](#the-scope-of-a-value));
- the byref result of a call that was given one and may give it back;
- or `&q`, or `&q.f` at any depth, for a place `q` that is reached through such a byref.

The forms combine.
In `bad10`, `h.S <- b` makes both `h.S` and `h` derive from the borrow.
The address of a place that derives, `&p`, derives too: rule 3 of [The scope of a value](#the-scope-of-a-value) takes its scopes from the place.

So what derives is one closure over the function's assignments and calls, found before anything is reported: a store that stands later in the function can make a use before it an error.

**A mark with another number.**
How a call into a module whose mark has a number other than 11 is treated is set out in the appendix: [A mark with another number](#a-mark-with-another-number).

### The three checks

```fsharp
let ok8 () : int =
    let mutable b = Buf4()
    let mutable h = Holder(b)        // h holds the function's block: the scope of its first value
    stash &h &b.[0]                  // accepted (call check): h accepts the function's block
    h.S.[0]
let bad11 (h: byref<Holder>) (b: byref<Buf4>) =
    stash &h &b.[0]                  // error (call check): h accepts caller; the address is return-only
```

In `bad11` the address of `h` itself is `return-only` and storable too.
That effect alone rejects `cur.Next()` in the [table of rejected code](#safe-code-that-is-rejected-the-full-table).

- **The return check.**
  The result of a function MUST have the scope `caller` or `return-only`.
  The result of a constructor that calls another constructor of its type is the value of that call.
  If the result is a byref to a byref-like target, the scope that the byref carries as given MUST be `caller` or `return-only` too.
- **The store check.**
  In an assignment to a byref-like place (`p <- v`, `p.f <- v`, `r <- v` through a byref `r`, a field initialiser in a constructor), the scope of `v` MUST be at least as wide as what the place accepts; through a byref, that is what the byref carries.
  An assignment of a byref to a C# `ref` field, `p.F <- &q`, is such an assignment, with the storage scope of `q`.
- **The call check.**
  At every call, every contributed value and every storable address MUST be at least as wide as what each writable target accepts.
  Every contributed value and every contributed address MUST be at least as wide as what each out target accepts.

A violation is an error where the reference that is too narrow derives from a borrow.
The errors are the existing ones: FS3234 and FS3235 for a byref-like value that leaves, FS3209, FS3228 and FS3232 for a byref that leaves, FS3229 for a store, FS3233 for a call.

**`ref` fields to byref-like types.**
What the rules assume about a `ref` field that refers to a place of byref-like type, and which expressions and calls are errors on its account, is set out in the appendix: [`ref` fields to byref-like types](#ref-fields-to-byref-like-types).

### Bodies behind a contract

A *body behind a contract* is a body that its callers reach through a declaration other than its own: an `override`; a `default` member; an implementation of an interface member, instance or static abstract; a member of an object expression; and a lambda that is converted to a delegate type.
This RFC does not read the contract.
One rule stands in its place, decided by the body's own source.

```fsharp
type IView =
    abstract View: b: byref<Buf4> -> Span<int>
    abstract Fill: b: byref<Buf4> * dst: byref<Span<int>> -> unit
    abstract Row: rows: Buf4[] * i: int -> Span<int>
    abstract Next: dst: byref<Span<Buf4>> -> Span<int>

type V() =
    interface IView with
        member _.View(b) = b                   // error (return check): b is scoped here
        member _.Fill(b, dst) = dst <- b       // error (store check): dst accepts caller
        member _.Row(rows, i) = rows.[i]       // accepted: an array element is caller
        member _.Next(dst) = dst.[0]           // error (return check): dst gives the function's block
```

In a body behind a contract every `byref`, `inref` and `outref` parameter, and every by-value parameter of byref-like type, is *scoped*:

- the target of a `byref` or `inref` parameter has the function's block as its storage scope;
- a by-value parameter of byref-like type holds the function's block;
- the target of a `byref` or `outref` parameter whose target type is byref-like *gives* the function's block, as the target of an `out` parameter does, whatever flags the parameter is written or emitted with.
  What it *accepts* does not change: `caller` for a `byref` parameter and `return-only` for an `out` parameter, by the flag of the body's own method as it is emitted.
  What the target gives is decided by the parameter's F# type, and by no attribute: `[<In>] dst: byref<_>` counts as a `byref` parameter here;
- the target of an `inref` parameter holds `caller`, as everywhere: an `inref` parameter cannot stand below an `out` or `ref` parameter of the member that the body implements or overrides, or of the delegate type (today's error).

So such a body may use a borrow of a parameter, pass it down to a call and keep it in its own locals.
It may hand a borrow of a local to a member of a by-value byref-like parameter that stores it: that parameter is the body's own copy.
It may not return a borrow of a parameter, and may not store one through a parameter.
A parameter of a class type is not affected: a borrow over a field of an object, or over an element of an array, that the body is given has `caller`.

A let-bound function, a non-virtual member and a closure that is not converted to a delegate are no bodies behind a contract.
Neither is a method group or a let-bound function that is converted to a delegate type: it keeps the scopes of its own declaration.

The rule changes how a borrow is judged and reports nothing else: a body that returns its *plain* span parameter, `member _.Echo(s) = s`, is not reported.
The address of a parameter whose type is or contains an inline array is itself a borrow.

### Closures

A function value holds no reference, and neither does an object.
Today's errors for that stay (FS0406, FS0412, FS0418, FS0425).
Two errors are added where the F# 10 compiler accepts a capture and generates a class that cannot hold the reference: the program can fail when it executes, work on a copy, or reach unrelated memory ([dotnet/fsharp#21081](https://github.com/dotnet/fsharp/issues/21081)).
Where a correction of the compiler reports an incomplete application first ([dotnet/fsharp#21153](https://github.com/dotnet/fsharp/pull/21153) proposes that), its error stands.
They are checked on the program as written, before inlining, so `bad12` is an error though inlining leaves no class there.

```fsharp
let pick (s: Span<int>) (i: int) : int = s.[i]
let ok9 (b: byref<Buf4>) : int = pick b 1          // accepted: a complete application
let bad12 (b: byref<Buf4>) : int = 1 |> pick b     // error (closure rule): pick b is incomplete
let bad13 (b: byref<Buf4>) = (let n = 1 in fun i -> b.[i + n])   // error (FS0406, as today): after the let, the lambda is a closure that captures b
type Keep(n: int) = class end
let bad14 (b: byref<Buf4>) = { new Keep(b.[0]) with override _.ToString() = "" }   // error (closure rule)
```

1. *Free variables.*
   A closure context has no free variable of a byref or byref-like type.
   The closure contexts are a lambda, an inner function, a member of an object expression (which is a function of its own), the body of a sequence expression, of `lazy` or of a computation expression, and the arguments of the base-constructor call of an object expression.
   In all but the last, today's FS0406 decides, and what it misses stays accepted.
   In the base-constructor arguments, where today's compiler reports nothing, such a variable is an error if it derives from a borrow or stands in the receiver of a built-in operation there (`bad14`: the generated class has a field for `b`).
   There the type that decides is the type that the variable is declared with.
   A method value holds the value of its receiver (`this.Add` in a struct that is not byref-like is accepted); any other mention of `this` of a struct counts as a byref.
   Inside an object expression a primary-constructor parameter of a struct is a variable of its own type.
2. *Complete applications.*
   An application that is given an argument which derives from a borrow MUST supply, in that one application, an argument for every curried parameter group that the function or member is compiled with.
   The receiver of a member is not an argument in this rule: `e.[0].Add` is a method value, which holds the value of its receiver (rule 1).
   Parentheses and type annotations do not separate an application: `(pick b) 1` is complete.
   A lambda that stands directly as the right-hand side of a top-level `let`, of a `let` of a class, or of a `static let`, counts into its parameter groups as the compiler counts it; a lambda that is counted is no closure context and no function of its own, and may mention the definition's parameters (`fun i -> b.[i]` directly after the `=` of `bad13` is accepted).
   An incomplete application that is converted to a delegate, `D(pick b)` for a delegate type `D` that takes and returns `int`, is checked as the lambda `fun i -> pick b i`.

No reference may be live across a suspension point of a sequence or computation expression (`yield`, `let!`, `do!`): today's errors for that stay.
Between two suspension points the rules apply as in any function.

### Tail calls

[Prerequisite 2](#prerequisite-2-a-call-does-not-end-or-reuse-a-frame-that-the-callee-holds-a-reference-into), with [the two obligations](#prerequisite-2-what-the-whole-body-test-counts) that this RFC adds to it, is the whole rule: with the feature on, the whole-body test applies to a body that [makes a borrow](#prerequisite-2-a-call-does-not-end-or-reuse-a-frame-that-the-callee-holds-a-reference-into); if an address of its own frame counts in it, every call of that body in return position that passes a reference on stays an ordinary call.
In every other body, calls in return position are compiled as without this RFC.
It rejects no program: it decides which calls in return position stay ordinary calls, where F# would otherwise compile a tail call or, for a call of a function to itself, a *jump*.

```fsharp
let rec total (s: Span<int>) (n: int) : int =
    if n = 0 then s.[0]
    else
        let mutable b = Buf4()
        b.[0] <- s.[0] + n
        total b (n - 1)        // an ordinary call, not a jump: the argument is a borrow of the local b
```

### What is guaranteed

Given the three [prerequisites](#9-prerequisites): within the function that creates it, a borrow does not outlive the place that it borrows through any construct that these rules track, on two conditions and with one exception.

- *The scopes that the borrow's scope is computed from are right.*
  Where the borrowed place is a local, a parameter or a temporary of the function, the function's own declarations fix its scope.
  Where it is reached through a reference (the target of a byref local or of a call's byref result, an element of a span, the place that a C# `ref` field refers to), its scope is what a place holds or what a call gives its result.
  That is right only where what was put into the place, or handed back by the call, would pass the three checks, in the function itself and in every body that hands a reference to it.
  And the checks are not reported for a reference that derives from no borrow.
- *Every member that is read by signature, and to which the borrow is passed, itself or in a place whose address is passed, does no more with it than its signature allows,* the member that solves the constraint of an `inline` function included.
- *The exception is a tail call or jump in a caller that the whole-body test does not reach:* a borrow over storage of a caller whose own body makes no borrow, or that was compiled with the feature off.
  Such a caller gets at most the test of [dotnet/fsharp#21165](https://github.com/dotnet/fsharp/pull/21165), whatever the members that it calls return or carry.
  Two known forms: a span over a local whose type is a type parameter, or a struct that contains an inline array only through one, and storage that a member handed out of a receiver whose type is, or contains an inline array only through, a type parameter.

[Known limits](#8-known-limits) gives a program for each condition and for the exception's first form, and describes the second.

## 8. Known limits

### Unsafe borrows that are accepted

Each program here is accepted and can read storage that is dead or reused.

**In plain F#, cause 1: a reference that derives from no borrow is checked only as today.**
The rules report only what derives from a borrow.
Four kinds of reference into an inline array derive from none:

- *one element through the array's field,* `&b.E0`, as in [`firstOnly`](#what-this-rfc-does-not-protect), whose failed return check is not reported.
  Where a struct member hands out such a reference (`&this.B.E0`) and its caller passes it on in return position, the receiver rule of [Prerequisite 2](#prerequisite-2-what-the-whole-body-test-counts) protects only while the member is not inlined: inlined, its call is gone, this address makes no borrow unless it lies inside a copy that a built-in operation made, and the whole-body test applies only if something in the body makes one;
- *a place whose type is a type parameter,* or a struct that contains an inline array only through one: a local `x: 'T`, or the field of `RowsG` below;
- *a reference in F# code that was compiled without the feature:* an older library's function that returns `Span<Buf4>(&local)`, or its member that hands out its receiver's storage, is as it was, and a caller that borrows from what it gets is accepted;
- *a field that overlaps the array:* in a struct with explicit layout, the address of a field that lies over an inline array, and neither is nor contains one, has that field's own type, and reaches the array's elements.

Such a reference can be returned, stored in a longer-lived place or handed to a function that keeps it, as today.
So can a reference that a member hands out of the variable of the built-in loop, a copy of the element: in `for x in eb do h.S <- x.AsSpan()`, with `h: byref<Holder>` and `eb` an inline array of structs that have such a member, the span outlives `x`.
And a borrow that is taken *through* such a reference is as wide as the reference claims to be:

```fsharp
[<Struct>]
type RowsG<'T> =
    val mutable B: 'T
    member this.All() : Span<'T> = Span<'T>(&this.B)   // accepted as today: this.B has the type 'T, so &this.B is no borrow

let viaPlain () : Span<int> =
    let mutable w = RowsG<Buf4>()
    let mutable s = Span<Buf4>.Empty   // s holds caller
    s <- w.All()                       // fails the store check, not reported: a receiver's address is no borrow
    s.[0]                              // accepted, and unsafe: a borrow over what s refers to
```

With `Buf4` written for `'T`, `All` is an error (return check): `&this.B` is then an array address.

**In plain F#, cause 2: a tail call in a body that makes no borrow.**

```fsharp
type IRead<'T> =
    abstract Read: Span<'T> -> int

type R() =
    interface IRead<Buf4> with
        member _.Read(s) =
            let t: Span<int> = s.[0]              // a borrow: its place is the caller's x
            Console.WriteLine "reading"           // any call may overwrite the old frame
            t.[0]

let run<'T> (r: IRead<'T>) (v: 'T) : int =
    let mutable x = v
    let s = Span<'T>(&x)                          // no borrow: the type of x is a type parameter
    if s.Length = 0 then 0 else r.Read(s)         // accepted, and unsafe: this call may become a tail call
```

`run` makes no borrow, so the whole-body test does not apply to it, and #21165's test does not see a span that is bound by `let` first: `r.Read(s)` may become a tail call, which ends the frame that holds `x`.
With `Buf4` for `'T`, the borrow `t` then points into a frame that is gone.
In a run with 7443 in the buffer, `MemoryMarshal.CreateSpan(&s.[0].E0, 4)` for the borrow and a call in `Read` that fills the stack, `Read` returned a number that was not 7443, with the F# 10 compiler and with a compiler that has #21165's test.
The same follows for a caller that was compiled with the feature off, and for a body that makes no borrow and passes on what a member handed out of a receiver whose type is a type parameter, or a struct that contains an inline array only through one: there neither the receiver rule nor `UnscopedRefAttribute` on an interface's member protects anything.
Question 1 of [Unresolved questions](#unresolved-questions) says why the whole-body test does not apply to all code.

**Across languages.**
A member of a marked module that is read by signature is believed.
Its signature can promise more than happens, mainly in two kinds of arrangement.

*Kind 1: F# code behind a contract of another language gives back more than the contract says.*
The F# body returns what its `out` parameter held before the call, whose read derives from no borrow in this body, so nothing is reported, and a marked member in between believes the contract:

```fsharp
// C#, marked:  public interface IOutEcho { Span<int> Echo(out Span<int> s); }
//              public static class Lib2 { public static Span<int> Via(IOutEcho e, out Span<int> s) => e.Echo(out s); }
type Echo() =
    interface IOutEcho with
        member _.Echo(s) =             // accepted: the read of s derives from no borrow in this body
            let old = s
            s <- Span<int>()
            old
let leak (e: IOutEcho) : Span<int> =
    let mutable b = Buf4()
    let mutable s: Span<int> = b
    Lib2.Via(e, &s)                    // accepted, and unsafe: read by signature, this out argument contributes nothing
```

The same kind covers an override and a lambda with such a body.
It also covers a method group that is converted to a delegate type, which may even return a borrow of its parameter.
A body that returns or stores its plain span parameter, or what a helper makes of it, is of this kind where the marked member in between passes it storage of its own, or is called from another language; an F# caller that gives the marked member a borrow of its own local, and returns the result, gets an error, also where the member declares its parameter `scoped`.

*Kind 2: a class of another language attaches a harmless F# method to a stricter contract.*
An F# class `FBase` has the member `Row(b: byref<Buf4>) : Span<int> = b`, which is accepted and right for its own callers.
A marked C# module declares `interface IRow { Span<int> Row(scoped ref Buf4 b); }` and `class Bridge : FBase, IRow { }`: the F# method becomes the implementation, and a member of a marked module that calls through `IRow` takes `b` not to come back.
The same kind covers a class of another language below an F# override, where the override's emitted `in` and `out` flags differ from those of the member that it overrides, or where the override drops a `scoped` of its contract.
Two corrections of how F# emits overrides and routes interface members would narrow these limits ([dotnet/fsharp#21080](https://github.com/dotnet/fsharp/issues/21080), [dotnet/fsharp#21222](https://github.com/dotnet/fsharp/issues/21222)).

A marked member can break its signature in other ways too: by passing a `scoped ref` buffer to an F# function such as `ok1` and returning the result, which C# accepts because the F# module carries no mark; through older code of another language behind it, a body that C# accepts wrongly, an `unsafe` body, a mark that no compiler earned, or the constructs below.
Where a non-virtual marked member hands out its receiver or its `out` parameter against its signature, or a constructor stores in the value that it builds a reference to that value's own storage, the whole-body test may count no address for it: a call in return position that passes the result on, or a borrow over what it refers to, may stay a tail call or a jump.

**Constructs that are not tracked.**
These make references or pointers that the rules treat as `caller` or do not see, as in C#:

- pointers: `&&x` (so `&&b.[i]`), `fixed`, `NativePtr`, `Unsafe.AsPointer`, a span or a reference that is built from a pointer;
- `MemoryMarshal.CreateSpan`, `MemoryMarshal.CreateReadOnlySpan` and `Unsafe.AsRef` in a body of another language, where they return a reference to a `scoped` parameter and that language does not check it; in F# code a call of them is read as any other call is, by signature where their module is marked;
- reinterpretation and bit copies: `Unsafe.As` and `Unsafe.BitCast` between a byref-like type and one that is not (what is read through the result of `Unsafe.As`, or written there if not byref-like; where it points is tracked), and the `Unsafe.Read` and `Unsafe.Write` family; and references as integers (`Unsafe.ByteOffset`, `Unsafe.AddByteOffset`);
- inline IL, unmanaged calls, a method bound to another signature at execution time (`Delegate.CreateDelegate`), and any body that breaks its signature by these means.

### What is not covered

In each of these a borrow can come to outlive its storage, or, in the last, the program can fail as today.

- *Other assemblies at execution time.*
  If another build of an assembly executes than the one that the function was compiled against, and it changes what a reading relied on, the checks of that call can have passed wrongly.
- *The member that solves a trait call* is not tested, also where an `inline` function of a marked module has the constraint and its call is read by signature.
  In the `inline` case, a solving member that hands out its receiver gives a result that is wider than its storage.
- *A body that hands the target of its own `inref` to code that writes it* is not reported.
  Older F# code can then store a short-lived reference in a place that a caller through a marked member took to be read-only.
- *A type with a `ref` field to a byref-like type* is not supported: naming the field is an error, but a value of such a type can still be passed and copied, and code outside these rules can store through the field.
- *An incomplete application that is given a reference which derives from no borrow* is not reported by these rules.
  Where a closure is generated, unless the compiler reports it itself ([dotnet/fsharp#21153](https://github.com/dotnet/fsharp/pull/21153) proposes that), the closure cannot hold the reference, and the program can fail when it executes, or work on a copy.

### Safe code that is rejected

The full table is in the appendix: twenty-one rows of safe code that these rules reject, each with the reason and its rewrite, or "none", and the rarer kinds after them ([Safe code that is rejected: the full table](#safe-code-that-is-rejected-the-full-table)).

Seventeen of the twenty-one rows have one of five causes.
For each cause, this summary gives the number of rows, one of those rows, and that row's rewrite:

| Cause | Rows | One of the rows | Its rewrite |
|---|---|---|---|
| A call that is read cautiously | 10 | `f k` returned, where `k` is a span over a local inline array and `f` is a function of this assembly, a trait call or a static abstract member that returns other storage | copy the key into an array |
| A body behind a contract | 4 | `member _.View(b) = b` in an interface implementation or an override, returning a borrow of its byref parameter | none |
| A local holds the scope of its first value | 1 | `let mutable s = Span<int>()`, and later `s <- b` with `b` a local | make a borrow of a local the first value: `let mutable s: Span<int> = b` |
| `this` of a struct | 1 | `member this.AsSpan() : Span<int> = this.Data` in a struct | a function that takes the struct by reference (`asSpan`) |
| A parameter that C# declares `scoped` | 1 | `Lib.Find(k, table)` returned, where `k` is a span over a local inline array and `Find` is a method of a marked C# class that declares its key `scoped` | copy the key into an array |

Four rows have none of these causes: `b.Fill(0)`; `let r: ReadOnlySpan<int> = table`, with `table` an immutable top-level value; `dst <- Cursor(items.[0]); dst.Advance()`, where `dst: outref<Cursor>` and `Cursor` is a byref-like struct of a marked module; and `1 |> pick b`.

The calls of the first cause are read cautiously because the body behind such a call may be F# code that nothing checked, or is selected at execution time ([How a call is read](#how-a-call-is-read) lists them).

## 9. Prerequisites

Each of the three corrections is for a fault that today's compiler has with or without this RFC, and applies to all code; the one for tail calls corrects its fault in part.
Beyond them this RFC asks for one thing of its own: the whole-body test of Prerequisite 2, with the feature on, in function bodies that make a borrow.

### Prerequisite 1: nothing is written through a read-only reference

*The property.*
A function body does not write, by its own code, storage that it reaches through an `inref`, at any depth of struct fields below it.
An assignment there is an error.
So is a call that the compiler treats as a write, on a place of struct type: a setter, or a method named `MoveNext` or `GetNextArg` (unless it cannot write its receiver and the last field is mutable: [Element access](#2-element-access)).
Any other member call that may write the place is made on a copy, and so is every member call on a place whose type is a type parameter that is not known to be a reference type.
`this` of a struct with no mutable instance field is such an `inref`, and so is the place that a C# `ref readonly` field refers to.
Today's compiler tests only the last field of the path, so it accepts a write one field below an `inref`.
The fault for fields of structs is [dotnet/fsharp#21275](https://github.com/dotnet/fsharp/issues/21275), and the fault for a `ref readonly` field is [dotnet/fsharp#21337](https://github.com/dotnet/fsharp/issues/21337).

*If it is declined.*
Element access makes the same writes errors itself, one or more fields below an element that may not be written, and makes the same copies.
A rule of this RFC then types the place that a `ref readonly` field refers to as an `inref`.
Such a write breaks a read-only promise and reads no dead frame, so the guarantee of [Lifetimes of borrows](#7-lifetimes-of-borrows) does not depend on it.

### Prerequisite 2: a call does not end or reuse a frame that the callee holds a reference into

F# can compile a call in return position as a tail call, and a call of a function to itself in return position as a jump.
Both end or reuse the caller's frame before the callee starts, and the rules let a reference to a local be passed down to any call.

*The property.*
While a callee executes, every local, by-value parameter and temporary of its caller to which the callee was given a managed reference is still allocated, and the call sequence has not changed it.
For a tail call the CLI standard asks for this already.
ECMA-335 (6th edition, III.2.4, `tail.`, Correctness) says that "no managed pointers can be passed to the method being called if they point into the stack frame that is about to be removed", and the [.NET amendments](https://github.com/dotnet/runtime/blob/main/docs/design/specs/Ecma-335-Augments.md) give byref-like types "the same restrictions as byrefs".
A jump removes no frame, and that rule does not speak of it.

*The test.*
The property needs a test of each whole function body, after inlining and optimisation, the *whole-body test*: an address of one of the body's own locals, by-value parameters or temporaries that *counts* in the test keeps the calls of that body that pass a reference on from becoming tail calls or jumps.
The pull request [dotnet/fsharp#21165](https://github.com/dotnet/fsharp/pull/21165), for [dotnet/fsharp#21056](https://github.com/dotnet/fsharp/issues/21056), is merged.
It covers tail calls and jumps in all code but is narrower: it checks only the arguments of each call.
By its own description it leaves a span that is bound by `let` first, made through a receiver, or chosen by `if` or `match` in the argument: under it alone, `let s: Span<int> = b in total s (n - 1)` in [`total`](#tail-calls) may remain a jump (*The remaining cases*, below).

*Where the whole-body test applies.*
Only with the feature on, and only in a function body that *makes a borrow*: after inlining, the body

- contains `span(e)`, `&e.[i]` (the element address of an access one level down, `e.[i].X`, included: such an access takes it only where the element's type is a struct, or a type parameter that is not known to be a reference type) or an array address,
- or calls a member on a place whose type is, or contains, an inline array type, where the test counts that receiver (below),
- or takes the address of a copy that a built-in operation makes, or of a place inside one, whatever the copy's type: the temporary copy of a value receiver, or a defensive copy of an element or of a field path inside an element.

A counted receiver of any other type, unless it is such a copy or a place inside one, does not make a body one that makes a borrow.
The implementation of this RFC supplies the test.
Every other body keeps #21165's test of the arguments alone, and with the feature off this RFC changes no generated code.
[Known limits](#8-known-limits), cause 2, shows what that leaves.

In short:

- An address of the body's own storage always counts where the body binds it, returns it or produces it as the value of a branch, and as an argument of a call or of a built-in operation it counts in three cases:
  - the result can hold an address;
  - the call is given a byref to a place of byref-like type that the callee may write;
  - or the call is a call of the function to itself (in the last two cases the receiver's address counts too).
- For what a call returns, the receiver of an instance call that is passed by address counts where the member, or its property, carries `UnscopedRefAttribute`, where the member is a virtual method of a type of another language, or where the call is read cautiously and returns a reference (the *receiver rule*, from which calls on `Span<T>` and `ReadOnlySpan<T>` themselves are exempt).
- For what a call returns, the test counts neither the receiver of a non-virtual member that is read by signature and carries no such attribute, nor the argument for an `out` parameter of a non-virtual method of a marked module, unless that parameter carries the attribute.
- This RFC adds two obligations on the compiler: a borrow that the feature makes always counts, and element access stays one construct until IL is generated.

These four sentences are a summary; the rule is [Prerequisite 2: what the whole-body test counts](#prerequisite-2-what-the-whole-body-test-counts), in the appendix.

The rules need two details of the test: it reads `UnscopedRefAttribute` as emitted, whether a signature file or its implementation writes it; and it assumes that a callee may write a struct with a mutable instance field that it is given by reference, whatever attribute the struct declares.

The compiler MUST report the existing warning FS3569 whenever, because of the whole-body test, a recursive call of a `[<TailCall>]` function in return position stays an ordinary call.
*Recursive* is as for today's warning: a call from such a function to itself or to another such function of its recursive group.

*The remaining cases.*
The maintainer [has asked](https://github.com/dotnet/fsharp/pull/21165#issuecomment-8184987771) for a correction of [the remaining cases](https://github.com/dotnet/fsharp/issues/21310), those that #21165 leaves, and [has chosen](https://github.com/dotnet/fsharp/issues/21310#issuecomment-8217697510) a small correction, [dotnet/fsharp#21331](https://github.com/dotnet/fsharp/pull/21331), not yet merged.
It follows a span that is bound by `let`, sliced, or chosen by `if` or `match`.
It leaves other cases.
The issue stays open for three of them: a span that a struct member returns over its own receiver; the same through an interface member called on a value of a type parameter; and a span that a callee stores through a byref.
Two more forms are [reported there](https://github.com/dotnet/fsharp/issues/21310#issuecomment-8228725373): a span over a local that is held in a byref-like record and passed on from its field, and a span that a member of a type extension of `Span<'T>` returns.
Until a correction gives the property in all code, the implementation of this RFC supplies the whole-body test in bodies that make a borrow.
Where a correction does, it replaces that test, and the exception of [What is guaranteed](#what-is-guaranteed) and cause 2 of [Known limits](#8-known-limits) go, for code that is compiled with it.
No check on source can replace the test: the checks are made before optimisation, which can move a call into return position.
A test of another form serves if it protects at least what this one protects in those bodies.

### Prerequisite 3: a local whose address is taken keeps its own storage

*The property.*
If a function takes the address of one of its locals or temporaries, that storage is shared with no other local or temporary for the rest of the function.
Taking the address means every way of making a reference to the place: `&`, `&&`, `fixed`, passing the place as a struct receiver or for a `byref`, `inref` or `outref` parameter (the hidden local of an omitted `out` argument included), and a borrow.
The property holds for the generated code, after inlining, in all code.
The fault is [dotnet/fsharp#21077](https://github.com/dotnet/fsharp/issues/21077), and the pull request [dotnet/fsharp#21159](https://github.com/dotnet/fsharp/pull/21159) is for it.

*If it is declined.*
The implementation of this RFC gives the property where it applies the whole-body test: with the feature on, in a body that makes a borrow, no local or temporary whose address is taken shares its storage.
What remains is a second exception to the guarantee of [section 7](#what-is-guaranteed): a body that makes no borrow, or that was compiled with the feature off, can hand over a reference to a local whose storage a later local of the same type then reuses, and a borrow that a callee makes over it reads the later local: a live local, not a dead frame.

# Changes to the F# spec

By heading in the F# language specification, with the section of this RFC that has the normative text:

- "Lookup Expressions": section 2.
  "Sequence Iteration Expressions": section 4.
- Type-directed conversions (FS-1093) and "Method Application Resolution": section 3.
- "Equality and Comparison Constraints", "Equality, Hashing, and Comparison", "Struct Type Definitions", "Custom Attributes Recognized by F#": sections 1 and 5.
- "Byref Safety Analysis": section 7, with the parts of the appendix that it links to.
  "Quoted Expressions": section 6.

# Drawbacks

- An extension `Item` or `GetEnumerator` that comes into scope, or that a later build of a library adds to its type, changes what `b.[i]` or `for x in b` means.
- An overload that takes `obj` wins silently over the conversion: `sb.Append(buf)` prints the type's name.
- Every operation on a value receiver copies the whole buffer first: each `table.[i]` on a top-level immutable `table` copies all `N` elements, where C# reads a `static readonly` field in place.
- The rules for declarations and the array address reject existing code, some of it safe ([Compatibility](#compatibility)).
  The lifetime guarantee is conditional, and safe code that C# accepts is rejected ([Known limits](#8-known-limits)).
- With the feature on, a function body that makes a borrow can lose jumps and tail calls: a deep recursion that is a loop today can overflow the stack ([Prerequisite 2](#prerequisite-2-a-call-does-not-end-or-reuse-a-frame-that-the-callee-holds-a-reference-into); question 1 of [Unresolved questions](#unresolved-questions)).
- **The seam with #1486.**
  The general rules are a preview feature of their own.
  With it on, they apply to every reference, and these rules fall away.
  They then reject what this RFC leaves unchecked, such as `firstOnly`, and with it programs that compile today and contain no inline array, some of them safe.
  This RFC checks the array address already, so that `bad4` is not accepted with the feature and rejected later.
- These rules also accept a few safe programs that the rules of #1486, or the reading of `scoped` that the RFC for `ref` fields is to add, would reject.
  Here the result of an interface call that is given the address of a local is as narrow as that local, so a span local that starts from it may be assigned a borrow of another local. #1486 reads the member's signature; where that declares the parameter `scoped`, the local starts wider, and the store fails.
  The same holds for a call that is read by signature and is given a local's address, or a span over a local, for a parameter that C# declares `scoped`: once `scoped` is read, as the RFC for `ref` fields is to do, the local can start wider, and the store then fails.
  A local that starts from a parameter of a body behind a contract is alike.

# Alternatives

- **Do nothing; equality only; a helper in FSharp.Core.**
  `MemoryMarshal.CreateSpan(&b.E0, 4)`, or a helper's result, stays unchecked.
- **A single lifetime rule** (check `&b.[i]` as today's compiler checks `&b`, and treat `span(b)` as a span over the stack), with the rest left to #1486.
  Much shorter; but it accepts unsafe borrows made by the feature itself, and #1486 would then break code written with the feature.
- **Check only the feature's two borrows,** and leave `&b` to today's checks.
  Then the lifetime rules reject no program that compiles today, one rare case aside.
  But they accept `bad4`, which the general rules of #1486 would later reject, in code written with the feature.
- **Built-in operations beat user members,** as in C#, or **the conversion as an ordinary candidate** in overload resolution: both change code that compiles today.
- **No generated equality,** as in C#: every author writes the same loop.
- **Report every violation in a function that contains a built-in operation.**
  Then adding one `b.[i]` to a function turns its unrelated span code into errors: every call there that passes a `byref` to a span variable that holds `caller` to an F# helper of the same assembly fails the call check.
- **Let F# code declare a parameter `scoped`,** so that a caller could rely on the promise.
  A `scoped` promise is only safe if every F# body is checked against it, and these rules report only what derives from a borrow: a body that keeps a plain span against its promise is not reported.
  Checking every body is the work of #1486.
  The maintainer [has placed](https://github.com/fsharp/fslang-suggestions/issues/1143#issuecomment-8222424589) `scoped`, both its declaration in F# and its reading from C# assemblies, in the RFC to come for `ref` fields (suggestion #1143); this RFC does not read it.
- **A declaration form,** `type Buf4 = inline array 4 of int`, is left to a later suggestion.

# Prior art

- [C# 12 inline arrays](https://github.com/dotnet/csharplang/blob/main/proposals/csharp-12.0/inline-arrays.md) defines the operations with the same three kinds of receiver and the same constant-index error.
  C# generates no equality for them.
- [C# 11 low-level struct improvements](https://github.com/dotnet/csharplang/blob/main/proposals/csharp-11.0/low-level-struct-improvements.md) is the model of the lifetime rules: `scoped`, `UnscopedRefAttribute`, `return-only`, `out` as write-only, and `RefSafetyRulesAttribute`.
- FS-1053 and the F# language specification, "Byref Safety Analysis", which this RFC extends.

# Compatibility

**With the feature off,** this RFC changes one thing: the first-element warning, on by default, is reported for F# inline array types with generated members and `N > 1`, which fails a build that treats warnings as errors; it changes no generated code.
With the feature on, the whole-body test of [Prerequisite 2](#prerequisite-2-a-call-does-not-end-or-reuse-a-frame-that-the-callee-holds-a-reference-into) can cost jumps and tail calls in today's bodies that make a borrow, as one with an array address does.
The three corrections of [Prerequisites](#9-prerequisites) change more, with the feature on or off; each is decided by itself.

**With the feature on, the equality rules of [section 5](#5-f-declarations-and-equality) change results and add a warning:**

- For an F# inline array with generated members and `N > 1`, where the two conditions of section 1 hold, `=`, `hash`, `compare` and collection keys use every element, so persisted hashes and sorted data are affected.
  A declaration that breaks one of the three rules for declarations becomes an error.
- The default-equality warning reaches programs that compile today: every use that solves `equality` or `comparison` for an inline array type of another language without both overrides, and every F# record, union or struct whose generated members read one.
  It also falls on uses that are right today: ordering a type that implements `IComparable`, and `=` on one that implements `IStructuralEquatable` or overrides `Equals` alone.
  It changes no result and removes no member, so existing binary consumers see no change.
  In source it is reported at each such use and declaration, and it fails a build that treats warnings as errors.

**The lifetime rules reject some programs that compile today, safe ones among them.**
A program that compiles today contains neither of the feature's two borrows, because the built-in operations are errors today, but it can contain an array address.

1. *An array address that fails a check.*
   Unsafe programs such as `bad4`, with the span in `ok1` made in today's syntax, become errors.
   So does safe code: every row of the [table of rejected code](#safe-code-that-is-rejected-the-full-table) but `b.Fill(0)` and the top-level `table` row, and each rarer kind below it, where today's code makes the borrow from the array's address, with the rewrite or "none" that the table gives.
   What stays unchecked is in [Known limits](#8-known-limits), cause 1.
2. *An expression that names a `ref` field to a byref-like type* compiles today and becomes an error.
   Such a field exists only in a module that was written in IL.

**When the general rules of #1486 arrive.**
A compilation that turns them on gets the errors that [Drawbacks](#drawbacks) names; one that leaves them off keeps the rules of this RFC.
Reading `scoped`, which the RFC for `ref` fields is to add, is a second such change, with or without #1486: the programs that the last item of [Drawbacks](#drawbacks) names for it then become errors.

**Older compilers and binaries.**
With an older compiler the new forms give today's errors, and an F# inline array is an ordinary struct.
Generated members belong to the producer: a library compares one element until it is rebuilt with the feature, and its consumers then see other results without being recompiled.
The storage check does not detect a change of a referenced assembly that keeps both the total size and whether the elements hold object references.
An operation can then read an element as a type that it is not: where a library changes its element type from `string` to `obj`, a consumer that is not recompiled reads whatever object is stored through a `string` variable, and the read raises no exception.
C# makes no check at all.

# Interop

C# already indexes, converts, iterates and writes every F# inline array whose element type it accepts.
The two languages differ in this:

- C# ignores a user `GetEnumerator` on an inline array type, so over a type with its own the two execute different loops.
- C# always considers the conversion; F# tries it last.
  F# does not take `Index` or `Range`.
- Where the feature is on and the two conditions of section 1 hold, the generated `Equals` and `GetHashCode` of an F# inline array type cover every element for C# callers too.
- F# emits no mark, so C# reads F# as today.
- C# reads `scoped` on a parameter; F# does not, so F# rejects some calls that C# accepts ([Safe code that is rejected](#safe-code-that-is-rejected)).

# Pragmatics

## Diagnostics

Numbers are unassigned unless given.

| Condition | Severity |
|---|---|
| What sections 1 to 6 forbid | error |
| `for x in b` inside a comprehension; `b.M(...)` with `M` an extension method on a span type | today's error, with a hint |
| An `equality` or `comparison` constraint is solved for an inline array type of another language without both overrides, or an F# declaration generates equality, hashing or comparison over a field of such a type | the default-equality warning, on by default (number unassigned) |
| First-element members with `N > 1`, at the declaration or at a use | the first-element warning, on by default (number unassigned) |
| The conversion was used | new warning, off by default |
| A member call acts on a defensive copy of an element or of a field below it, except where the type of the place is a type parameter | FS0052 (existing, off by default) |
| The return, store and call checks | the existing errors that [The three checks](#the-three-checks) names |
| The closure rule; a mark with another number; a `ref` field to a byref-like type | new errors |
| Because of the whole-body test, a recursive call of a `[<TailCall>]` function in return position stays an ordinary call | FS3569 (existing) |

A message for one of the three checks SHOULD say which storage the reference refers to and where that storage ends ("refers to local 'b', which ends with this function"), why a call is read cautiously, and that a parameter is scoped in a body behind a contract.
Where the reference derives from a borrow only through a store that stands elsewhere in the function, the message SHOULD also name that store.

## Tooling

Hover on `b.[i]` shows `T` and `N`.
Hover on a span or byref local SHOULD show what it holds when that is narrower than `caller`.

## Performance

The built-in operations allocate nothing.
The buffer of a receiver that is not a value MUST NOT be copied.
The lifetime analysis is one pass over each function, in the pass that checks byrefs today, after one closure for what derives from a borrow.

## Scaling

The runtime bounds `N`.
Code size and compile time MUST NOT grow with `N`.
Scopes nest as deep as loops do; a depth of 1,000 MUST be accepted.

## Culture-aware formatting/parsing

Not applicable.

# Unresolved questions

This RFC proposes, as its default, that the feature is a preview language feature, `InlineArrays`.
These questions are open:

## Lifetime safety

1. **Is it acceptable that, with the feature on, a function body that makes a borrow gets the whole-body test and can lose jumps and tail calls?**
   - *The two requests and the answer.*
     On [dotnet/fsharp#21056](https://github.com/dotnet/fsharp/issues/21056#issuecomment-7925906146) the maintainer asked for a narrow correction and to "keep all other loops as they are".
     That correction, [dotnet/fsharp#21165](https://github.com/dotnet/fsharp/pull/21165), is merged.
     For [the remaining cases](https://github.com/dotnet/fsharp/issues/21310) two rules were put to the maintainer, one that tests whole functions and one that follows each argument, both in all code.
     The maintainer [chose neither](https://github.com/dotnet/fsharp/issues/21310#issuecomment-8217697510) and asked for a smaller correction that keeps loops that those rules lose and leaves some of the cases ([Prerequisite 2](#prerequisite-2-a-call-does-not-end-or-reuse-a-frame-that-the-callee-holds-a-reference-into), "The remaining cases").
     The first request and this answer are both about all code.
   - *What this RFC does.*
     It keeps to both with the feature off, where the whole-body test changes no code.
     With the feature on it departs from both in one place: a function body that makes a borrow.
     [Prerequisite 2](#prerequisite-2-a-call-does-not-end-or-reuse-a-frame-that-the-callee-holds-a-reference-into) defines the test and what makes a borrow.
   - *The cost.*
     In such a body that takes an address of its own frame that counts, calls in return position that pass a reference on become ordinary calls.
     Some jumps and tail calls are lost, and a deep recursion that is a loop today can overflow the stack.
     Part of the cost is the receiver rule: such a body that calls, on its own local, by-value parameter or copy, a member that is read cautiously and returns a reference loses them even where the member returns other storage.
   - *The narrower receiver rule.*
     It is an option: count a receiver only where the member, or its property, carries `UnscopedRefAttribute`, or where the member is a virtual method of a type of another language.
     It keeps those jumps and tail calls, and adds an exception to the guarantee: a borrow over storage that a struct member without the attribute handed out of its own receiver, as in `last` of [Prerequisite 2](#prerequisite-2-what-the-whole-body-test-counts), whose last call could then become a jump.
   - *Why not all code.*
     A whole-body test in all code would close the exception of [What is guaranteed](#what-is-guaranteed) and cause 2 of [Known limits](#8-known-limits), in every assembly that is compiled with it.
     The maintainer's answer rules that out for now.
     Such a test costs loops: a function that recurs over a span, takes the address of a local on each pass and passes the rest of the span on in return position is a loop today.
     Of four such functions run over 1,000,000 items, all four finished with the F# 10 compiler, two finished and two overflowed the stack under #21165's test, and one finished and three overflowed under a whole-body test.
   - **Recommendation:** the test as specified, with the full receiver rule.
     The narrower rule keeps more loops, but it can leave a span pointing into a frame that a tail call has ended, or into storage that a jump reuses.
     A stack overflow ends the process, so it is seen; a read through such a span can give a wrong result with no error.
2. **Should the general lifetime rules ([#1486](https://github.com/fsharp/fslang-suggestions/issues/1486)) come first?**
   - *What has been said.*
     On #1482 the maintainer [asked for](https://github.com/fsharp/fslang-suggestions/issues/1482#issuecomment-7954477152) the full lifetime rules for `span(e)` and `&e.[i]` in this RFC: accepting unsafe borrows now and tightening them later would break code that compiles.
     On #1486 [two questions](https://github.com/fsharp/fslang-suggestions/issues/1486#issuecomment-8230065026) are open: whether the RFC for `ref` fields should hold the general rules, and whether those rules should come before more fixes of single faults.
   - *If the general rules come first,* this RFC needs no lifetime rules of its own.
     But F# then has no built-in operations on inline arrays, .NET 10's `InlineArray2<T>` to `InlineArray16<T>` included, until #1486 is approved, designed and implemented; its own estimate of the cost is XL.
   - *If this RFC comes first,* F# has the operations sooner, with checks that report only what derives from its own three borrows; what [this RFC does not protect](#what-this-rfc-does-not-protect) stays open.
     The cost is a set of interim lifetime checks that the F# team has to maintain, and that fall away in a compilation that turns the general rules on ([Drawbacks](#drawbacks)).
   - **No recommendation:** the order is for the F# team.
3. **Should the array address be a borrow in this RFC?**
   As specified it is: the three checks apply to `&b` of an inline array, or of a struct that contains one, as they do to the feature's two borrows.
   That buys one thing: [`bad4`](#what-is-reported) is an error with the feature, and is not accepted now and rejected later by the general rules.
   It costs existing code, with the feature on only: the checks can reject programs that compile today, safe ones among them, and an array address makes the whole-body test apply, which can cost a jump or a tail call ([Compatibility](#compatibility)).
   The other way, "Check only the feature's two borrows", is in [Alternatives](#alternatives).
   - **Recommendation:** yes, as specified.
     Otherwise code that is written with the feature can return a span over a dead local through `&b`, and the general rules would break that code later.
4. **Should `[<UnscopedRef>]` on F# struct members be honoured with this RFC,** and not be left to #1486?
   With it, a struct can hand out a borrow of its own buffer from a member, `[<UnscopedRef>] member this.AsSpan() : Span<int> = this.Data`.
   The receiver's address would then count as a borrow for such a member, so an F# caller that returns `w.AsSpan()` for its own local is an error.
   - **Recommendation:** leave it to #1486.
     Until then a function that takes the struct by reference, like `asSpan` in [The scope of a place](#the-scope-of-a-place), returns a span over the same buffer; its caller writes `asSpan &w`.
5. **Should a call that is read cautiously be taken to store every address that it is given?**
   As specified it is, for an array address and for any other.
   So `r.ReadInto(&b)` is an error (call check) where `b` is a local inline array and `r: byref<Reader>` is a parameter whose type is a byref-like struct of this assembly: the address of `b` is storable, and `r` accepts `caller`.
   A reader that fills a buffer on the stack is safe, and C# accepts the twin; for such a parameter `r` there is no short rewrite, unless the function can give a local reader a first value over a local, assign `r` to it, read through it, and then set in `r` how far it has read.
   The same rule rejects every member call, even a getter, on a local byref-like struct of this assembly where the local is passed by address and accepts more than its own block, for example one whose first value is a borrow of a byref parameter's target or of an array element: the local is itself a writable target, and its own address is storable.
   A store can also make an earlier call an error: with `let touch (h: byref<Holder>) = ()`, in `let update (h: byref<Holder>) (rows: Buf4[]) = (touch &h; h.S <- rows.[0])` the store is accepted, and it makes the target of `h` derive from a borrow, so `touch &h` is an error (call check): that target's own address is `return-only` and storable, and the target accepts `caller`.
   The rule is as it is because the callee may keep the address through an `out` parameter of its own, which accepts `return-only`, or may be code that nothing checked.
   Is a narrower rule worth having?
   - **Recommendation:** as specified: the callee may keep the address, or may be code that nothing checked.

## The feature itself

6. **Should `b.Fill(0)` work directly,** by converting the receiver of a method call?
   Users will write it first.
   It needs a rule for when a receiver is converted, which F# has for no other conversion.
   - **Recommendation:** not in this RFC: write `(b: Span<int>).Fill(0)`.
7. **Should `=` on an inline array type of another language that does not override both `Equals` and `GetHashCode` be an error, and not the warning that is specified?**
   As a failed `equality` constraint it would also take the generated equality and comparison from every F# record, union and struct that contains such a type, a source break and a binary break for their consumers, and it would reach programs that are right today: code that only orders values of such a type which implements `IComparable`, and `=` on one that implements `IStructuralEquatable` or overrides `Equals` alone.
   The warning breaks only a build that treats warnings as errors, and leaves the runtime's default reachable.
   - **Recommendation:** keep the warning: an error would also reject programs that are right today.

# Appendix: specification details

This appendix is part of the specification.
Each of its parts is linked from the place in the text where it applies.

## Safe code that is rejected: the full table

Each row is safe code that these rules reject.
Where a row calls `k` a span over a local inline array, the conversion made that span, so it is a borrow.
Much of it compiles today: in every row but `b.Fill(0)` and the top-level `table` row, the same code with `ok1 &b` written for `b` (and a function such as `ok1` that makes its span with `MemoryMarshal.CreateSpan(&b.E0, 4)`) compiles today and becomes an error with the feature on.
Some rows are marked "compiles today": the form so marked uses none of the feature's syntax.
C# accepts fourteen of the twenty-one rows as written.
It too rejects `b.Fill(0)` and the last row's member; and, unless the local or the parameter concerned is `scoped`, the second and third rows and the `t.Find(k)` and `f k` rows.
`1 |> pick b` has no twin in C#.

| Code | Why it is rejected | Rewrite |
|---|---|---|
| `b.Fill(0)` | the conversion does not apply to a receiver | `(b: Span<int>).Fill(0)` |
| `let mutable s = Span<int>()`, and later `s <- b` with `b` a local; or `s <- ok1 &b`, used only locally (compiles today) | `s` holds `caller`, the scope of its first value | make a borrow of a local the first value: `let mutable s: Span<int> = b` |
| `format &scratch dest` returned, or `rest <- step &state rest` in a parser whose `rest` starts as its span parameter, where `scratch` and `state` are local inline arrays and the function, of this assembly, returns a part of its span argument (compiles today) | read cautiously: the result is as narrow as the local whose address is passed | the helper returns a count, and the caller slices |
| `init &b &dst`, where `b` is a local inline array, `dst: byref<Span<int>>` a parameter, and `init` a function of this assembly that stores nothing; or `r.ReadInto(&b)`, or `r.TryRead()` with an omitted `out` inline array, where `r` holds `caller` and its type is a byref-like struct of this assembly (compiles today) | read cautiously: the address of `b` is storable, and `dst` or `r` accepts `caller` | for `dst`, none that is short; for `r` where it is a byref parameter, none that is short either, unless the function can read through a local copy of the reader, made as for `cur` below, and then set in `r` how far the copy has read; for a local `r`, as for `cur` below |
| `while not rest.IsEmpty do (let mutable v = 0 in rest <- tryParse rest &v)`, where `rest` holds a borrow and `tryParse (s: ReadOnlySpan<char>) (v: outref<int>) : ReadOnlySpan<char>` is a function of this assembly or a static method of an unmarked library | read cautiously: the result is as narrow as `v` | declare `v` before the loop; where `rest` does not borrow a local, also give `rest` a first value over a local, or copy the buffer to a local and borrow the copy |
| `t.Find(k)` returned, where `k` is a span over a local inline array and `Find(key: ReadOnlySpan<int>) : Span<int>` is a method of a sealed library class that implements an interface member | the method is virtual in metadata, so it is read cautiously: the key may come back | copy the key into an array and pass a span over that; no rewrite keeps the key on the stack |
| `Lib.Find(k, table)` returned, where `k` is a span over a local inline array and `Find(scoped ReadOnlySpan<int> key, Span<int> table) : Span<int>` is a static method of a marked C# class; or `r.AdvancePastAny(k)`, where `r` is a `SequenceReader<int>` that holds `caller` | `scoped` is not read: the key may come back, or be stored in `r` | copy the key into an array and pass a span over that; for `Find`, no rewrite keeps the key on the stack |
| `let r: ReadOnlySpan<int> = table`, with `table` an immutable top-level value | a value receiver cannot be converted | `let t = table` first, which copies it; the span then stays in the function |
| `let tok = x.Next(b) in tok` returned, where `b: byref<Buf4>` is a parameter and `Next(input: Span<int>, tok: outref<Span<int>>) : unit` is an interface member and the call omits `tok` | read cautiously: the hidden local holds its own block | none; where `tok` is only used locally, it is accepted |
| `e.[0].Items()` returned, where `e` is a local inline array and `Items() : Span<int>` is a member of an F# struct of this assembly that returns a span over an array | read cautiously: the address of the element may come back | `let x = e.[0] in x.Items()`, where the copy `x` is no borrow |
| `last <- d.Invoke(last, &n)` in a loop that declares `n`, where `last` holds a borrow of a local declared before the loop and `d` is a delegate `Span<int> (Span<int> data, out int count)` | read cautiously: the result is as narrow as `n` | declare `n` before the loop |
| `sink.Log(&h, b)`, where `h: inref<Holder>` is a parameter, `b` a local, and `Log(h: inref<Holder>, data: ReadOnlySpan<int>)` an interface member | read cautiously: `h` is a writable target and accepts more than `b` gives | pass a copy of the elements |
| `cur.Next()`, where `cur` was built as `Cursor(b)` over a byref parameter `b`, and `Cursor` is a byref-like struct of this assembly with a span field; or a trait call `Read(&s)` on a span local `s` that holds such a borrow; or `set &h a.[0]`, where `h: byref<Holder>` is a parameter, `a` an array of inline arrays, and `set` a function of this assembly that only stores | read cautiously: `cur`, `s` or `h` is a writable target whose own address is storable | give `cur` or `s` a first value over a local, then assign the borrow; for `h`, store directly: `h.S <- a.[0]` |
| `f k` returned, where `k` is a span over a local inline array and `f` is a function of this assembly, a trait call or a static abstract member that returns other storage | read cautiously: the key may come back | copy the key into an array |
| `member _.View(b) = b` in an interface implementation or an override, returning a borrow of its byref parameter, or storing it through an `out` parameter; the same for a span made from the parameter's address, as in `fun b -> ok1 &b` converted to a delegate (compiles today) | the parameters of a body behind a contract are scoped | none; for a delegate, a static member converted as a method group, `D(M.Ok)`, keeps its own scopes and is accepted |
| `dst <- Cursor(items.[0]); dst.Advance()`, where `dst: outref<Cursor>`, `items` is an array of inline arrays, and `Cursor` is a byref-like struct of a marked module whose `Advance` may write it | the call check fails: an `out` target gives less than it accepts | build the value in a local, then store it |
| `1 \|> pick b` | the application `pick b` is incomplete | `pick b 1` |
| `default _.View(b) = b` beside its `abstract`, returning or storing a borrow of a parameter | every `default` is a body behind a contract | none |
| in a body behind a contract, with `dst: byref<Span<Buf4>>`: `dst.[0]` returned as a span | the target of `dst` gives the function's block | none |
| in the same body, with a borrow `v`: `dst <- v; dst`; or, once `dst` holds `v`, a member call on `dst` that may write it, or `&dst` passed as a `byref` argument, also to the call that itself stores `v` | the same | build the value in a local, use the local, and store it last; where the call is read cautiously, none that is short; for a call that only stores, `dst <- v` |
| `member this.AsSpan() : Span<int> = this.Data` in a struct; or one that makes its span from `&this.Data`, written or taken by the compiler for an extension member (compiles today) | `this` is in the member's block | a function that takes the struct by reference (`asSpan`) |

No rewrite routes a plain span or byref through a helper function: such a helper is accepted only because nothing in it derives from a borrow.
The `Items` row is the one exception.

Rarer kinds: a borrow over the result of an interface, virtual, delegate or trait call that was given no borrow; a call through `base` with a borrowed key; a local's address, or a span over a local, given for a parameter that C# declares `scoped`, where the error falls at an `out` target of that call, at an earlier call, or at an incomplete application; a span field read from a record that was built with a narrower span beside it; a borrow passed into a module whose mark has another number; a borrow of a byref parameter that is not written as a simple name; an object initialiser that sets a span through a property of a byref-like struct of this assembly, where the value is returned (`Holder(P = a.[0])` for a settable property `P`; through the field it is accepted).
Each has a form that compiles today, with an array address as the borrow.

## Class bindings

*Class bindings.*
A class binding or primary-constructor parameter is a field of the object where the compiler stores it as one, and otherwise a local or a parameter of the constructor.
Today it is a field if it is mutable, or is used in a member of the class or in a function that a `let` of the class defines (the initialiser of a `member val`, static or not, counts as a `let` or `static let`, not as a member).
A closure in the constructor does not make it one.
In a struct, every primary-constructor parameter is a field of `this`.
A `static let` binding is a static field where the compiler stores it as one, and otherwise a local of the static initialiser.
Today it is one if it is mutable, or is used in a function that a `static let` defines, in a member, in an instance `let` or `do`, or in the arguments of `inherit`; in a struct it always is one.
Inside the arguments of `inherit` a primary-constructor parameter is always the constructor's parameter.

## A byref parameter that is not written as a simple name

*A byref parameter that is not written as a simple name:* a name that today's compiler reads as a pattern, such as one that begins with an upper-case letter (`B: byref<Buf4>`), or any other pattern (`(b as c)`).
A borrow of what it binds has the function's block.
A primary-constructor parameter of a class counts as a simple name, however it is written.

## Calls that the compiler chooses

**Calls that the compiler chooses.**
Two calls on a struct receiver are read by the module of the member that the runtime selects for the struct: by signature if that module is marked, cautiously otherwise.
One is the `Dispose` call at the end of `use` and of a `for ... in` loop: the member is the struct's explicit implementation of the interface member; without one, its public virtual method that fills the slot; without either, the interface's default body.
The other is a call of a member of `Object` or `ValueType` (`s.ToString()` on a span): the member is the struct's override, or the one that it inherits.

## A mark with another number

**A mark with another number.**
A call that passes a reference which derives from a borrow to a member of a module whose mark has a number other than 11, or stores one through it, is an error: the module's rules are unknown.
Every other call into such a module is read cautiously.

## `ref` fields to byref-like types

**`ref` fields to byref-like types.**
The rules assume that no `ref` field refers to a place of byref-like type.
Only a module that was written in IL can contain one.
An expression that names such a field is an error wherever it stands, whatever the function borrows: the field bound to a local, passed as a `byref` argument, returned as a byref result, named as `this.F` in a type extension, or named in `nameof`.
A call that is given a reference which derives from a borrow together with a value of a type that has such a field, at any depth, is an error too.
One value that holds both counts; a constructor call is not given the value that it builds.

## Prerequisite 2: what the whole-body test counts

This part completes [Prerequisite 2](#prerequisite-2-a-call-does-not-end-or-reuse-a-frame-that-the-callee-holds-a-reference-into), which summarises it.

*What counts.*
An address of the body's own storage counts wherever the body takes it, with one restriction: where the address is itself an argument of a call, or of a built-in operation such as a field access, it counts only in three cases, and a receiver's also as *Receivers* below says.
So an address that the body binds, returns, or produces as the value of a branch always counts.
The three cases:

- the result can hold an address (a byref, a byref-like value, a native pointer or a native integer): every address among the ordinary arguments counts (but see *What it does not protect* for an `out` argument);
- the call is given, as an argument or as its receiver, a byref to a place of byref-like type that the callee may write: every address among its arguments counts, the receiver's included, whatever the call returns, because the callee may store any of them there;
- the call is a call of the function to itself: every address among its arguments counts, the receiver's included, because the call can become a jump.

A call that is itself given a byref argument is never compiled as a tail call, as today; as a call of the function to itself it can still become a jump, which is why the third case is needed.
For this test a field read `w.F` is a built-in operation that is given the address of `w`; it is no borrow.
It copies a value out and keeps no address: the address of `w` counts where one of the first two cases applies, and an implementation MAY exempt it.
Taking a field's address makes a byref, so the first case applies to `&w.F` and to the address that the compiler takes for a member call on the field (`w.F.M()`).

*Receivers.*
For what a call returns, the whole-body test counts the receiver of an instance call that is passed by address (a struct, or a value of a type parameter) in three cases: the member, or the property whose getter it is, carries `UnscopedRefAttribute`; the member is a virtual method of a type of another language, an interface method included; or the call is read cautiously and returns a reference (the *receiver rule*).
Calls on `Span<T>` and `ReadOnlySpan<T>` themselves are exempt from the receiver rule; the exemption matters only where the core library carries no mark, because in a marked one those calls are read by signature.
"Returns a reference" leaves out a native pointer and a native integer on purpose: the rules do not track them ([Known limits](#8-known-limits), "Constructs that are not tracked").
An extension member's first argument is an ordinary argument, and counts as one.
With `RowsG` of [Known limits](#8-known-limits), cause 1:

```fsharp
let rec last (s: Span<int>) (n: int) : int =
    if n = 0 then s.[0]
    else
        let mutable w = RowsG<Buf4>()
        let all = w.All()              // read cautiously, and it returns a reference: the address of w counts
        last (all.[0]) (n - 1)         // an ordinary call, not a jump
```

Without the receiver rule the last call could become a jump: the next pass would reuse the storage of `w` while `s` points into it.
Where the compiler inlines `All`, its call is gone and the test sees the addresses of its body in its place: here the array address `&w.B`, which counts.
The rule costs jumps and tail calls also where the member returns other storage; question 1 of [Unresolved questions](#unresolved-questions) offers a narrower rule.

A copy that a built-in operation makes is counted in the same way, whatever its type.
With `IRead` of [Known limits](#8-known-limits), cause 2:

```fsharp
[<Struct>]
type Cell =
    val mutable V: int
    member this.View() : Span<int> = Span<int>(&this.V)   // accepted as today: &this.V is no borrow

[<Struct; InlineArray(4)>]
type Cells =
    val mutable E0: Cell

let viaCopy (b: Cells) (r: IRead<int>) : int =
    let s = b.[0].View()           // b is read-only and View may write its receiver: a defensive copy, and s is a span over it
    r.Read(s)                      // an ordinary call, not a tail call
```

The body takes the address of the defensive copy, so it makes a borrow and the test applies.
`View` is read cautiously and returns a reference, so that address counts, and the last call stays an ordinary call.
If the copy made no borrow, the test would not apply: the call could become a tail call, and `Read` would be given a span into a frame that has ended.

*What it does not protect.*
For what a call returns, the test counts neither of these, so a reference that the callee hands out of one is unprotected where nothing else makes the address count:

- the receiver of a call that is read by signature, where the method is not virtual and neither it nor its property carries `UnscopedRefAttribute`: a member that hands out its receiver there breaks its signature.
  See [Known limits](#8-known-limits), "Across languages";
- the argument for an `out` parameter of a non-virtual method of a [marked](#how-a-call-is-read) module, unless the parameter carries `UnscopedRefAttribute`.
  See the same section.

In a body that makes no borrow the whole-body test does not apply, so neither the receiver rule nor an attribute protects there ([Known limits](#8-known-limits), cause 2).

*What this RFC adds.*
Two obligations on the compiler.

- *A borrow that the feature makes always counts.*
  The compiler MUST count the address of a local, a by-value parameter or a temporary when a borrow is made over it, whatever is then done with the borrow: `span(e)`, `&e.[i]`, and the element address that the compiler takes for an access one level down (`e.[i].X`, `e.[i].X <- v`, `e.[i].[j]`, a member call on the element in place).
  The compiler takes that address only where the element's type is a struct, or a type parameter that is not known to be a reference type: on an element of a class type, `e.[i].X` reads the element, takes no address and does not count.
  So one `b.[0].X` on a local `b` whose elements are structs keeps every call of the body that passes a span from becoming a tail call.
  A copy that a built-in operation makes counts as a local does.
  The compiler MUST still know such a copy as one when the test is made, also where the member that is called on it has been inlined.
  An array address is not counted always: it counts as any address of a local counts in the test.
- *Element access stays one construct until IL is generated.*
  The passes between the optimiser and the code generator MUST leave it as it is, and the optimiser MUST NOT expand it into calls.
  So a read `e.[i]` or a write `e.[i] <- v` takes no address that counts where `e` is itself a local, a by-value parameter or a temporary.
  Where the inline array is reached from such storage through fields of structs (`s.Buf.[i]`), the access counts, because it takes the address of the field; an implementation MAY treat those field steps as part of the access, and then it does not count.
  A read of an element that is a native pointer or a native integer counts, because it could hold an address; an implementation MAY exempt it.
  Storage outside the frame (the target of a byref parameter, a field of an object, an array element, a static field) never counts.
