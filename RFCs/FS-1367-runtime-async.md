# F# RFC FS-1367 - Runtime-async methods

The implementation precedes this RFC, as for [FS-1087](https://github.com/fsharp/fslang-design/blob/main/FSharp-6.0/FS-1087-resumable-code.md). This RFC specifies the design for review.

- [ ] Suggestion
- [ ] Approved in principle
- [x] [Implementation](https://github.com/dotnet/fsharp/pull/20235), with follow-ups in [Implementation status](#implementation-status)
- [ ] [Discussion](https://github.com/fsharp/fslang-design/discussions/FILL-ME-IN)

Related: [FS-1087 resumable code](https://github.com/fsharp/fslang-design/blob/main/FSharp-6.0/FS-1087-resumable-code.md), [FS-1097 task builder](https://github.com/fsharp/fslang-design/blob/main/FSharp-6.0/FS-1097-task-builder.md), [FS-1098 `InlineIfLambda`](https://github.com/fsharp/fslang-design/blob/main/FSharp-6.0/FS-1098-inline-if-lambda.md), [fslang-suggestions#1473](https://github.com/fsharp/fslang-suggestions/issues/1473) (`ConditionalAutoOpen`), [fslang-suggestions#1474](https://github.com/fsharp/fslang-suggestions/issues/1474) (`valueTask`).

The words MUST, MUST NOT and SHOULD have the meanings in [RFC 2119](https://www.rfc-editor.org/info/rfc2119/).

# Summary

The F# compiler can emit .NET runtime-async methods. FSharp.Core adds compiler intrinsics for this. A return marker, such as `__runtimeAsyncReturn`, makes a method or lambda body runtime-async. A call to `AsyncHelpers.Await` in that body is a suspension point that the .NET runtime manages. Inline computation-expression builders compose such code into one runtime-async method, without a compiler-generated state machine. A sequence marker, `__runtimeAsyncSequence`, compiles a sequence expression to an `IAsyncEnumerable<'T>` whose `MoveNextAsync` method is runtime-async.

```fsharp
let totalLength (paths: string list) : Task<int> =
    runtimeTask {                       // an inline builder, see "Builders"
        let mutable total = 0
        for path in paths do
            let! text = File.ReadAllTextAsync path
            total <- total + String.length text
        return total
    }
```

With optimization, `totalLength` compiles to one method with the `MethodImplOptions.Async` (`0x2000`) flag. Its body calls `AsyncHelpers.Await` directly. The compiler emits no state machine type and no closure for it.

# Motivation

[FS-1097](https://github.com/fsharp/fslang-design/blob/main/FSharp-6.0/FS-1097-task-builder.md) compiles `task { }` with resumable code. Each `task` becomes a struct state machine, with a method builder, awaiter fields and a `MoveNext` jump table. A task that suspends boxes its state machine, at each level of an async call chain. The state machines also make the IL, stack traces and debugging more complex.

.NET 10 adds runtime async ([specification](https://github.com/dotnet/runtime/blob/main/docs/design/specs/runtime-async.md), [code-generation contract](https://github.com/dotnet/runtime/blob/main/docs/design/coreclr/botr/runtime-async-codegen.md)). The runtime owns suspension and resumption for methods with the `Async` implementation flag. It captures a continuation only when a callee really suspends. It also optimizes a call to a task-returning method that an `Await` immediately follows. C# compiles `async` methods this way ([Roslyn design](https://github.com/dotnet/roslyn/blob/main/docs/compilers/CSharp/Runtime%20Async%20Design.md)).

[dotnet/fsharp#20918](https://github.com/dotnet/fsharp/pull/20918) measured the difference (BenchmarkDotNet, .NET 11 RC 2, x64, 100 awaits for each call):

| Benchmark | `task` (FS-1097) | Runtime-async `task` | C# runtime async |
|---|---|---|---|
| `let!` on an F# async helper | 2,696 ns, 13,224 B | 87 ns, 72 B | 84 ns, 72 B |
| `let!` on completed tasks | 907 ns, 6,672 B | 45 ns, 72 B | 46 ns, 72 B |
| `do! Task.Yield()` | 39.7 µs, 288 B | 44.5 µs, 318 B | 44.8 µs, 316 B |

F# has no `async` method modifier. An await occurs only in a computation expression, and a library defines the builder. Thus F# needs:

1. a way for library code to make a body runtime-async,
2. a way to suspend, and
3. a guarantee that composition through inline builders keeps each suspension in that body.

## Design principles

1. No new syntax.
2. The feature is a low-level mechanism for builder authors. Application code uses builders.
3. Composition is static, through `inline` and `[<InlineIfLambda>]`, as for resumable code.
4. The typed tree and the F# metadata format do not change. A marker is an ordinary application of an FSharp.Core value.
5. The runtime defines the execution semantics. The compiler adds no scheduling semantics of its own.
6. Suspension is explicit. The compiler never inserts an await.
7. There is no dynamic fallback. Code that the compiler cannot compose is an error, not a slower path.

# Detailed design

## Terms

| Term | Meaning |
|---|---|
| Return marker | `__runtimeAsyncReturn`, `__runtimeAsyncReturnValueTask`, `__runtimeAsyncReturnUnit` or `__runtimeAsyncReturnValueTaskUnit` |
| Body | The argument of a return marker |
| Sequence marker | `__runtimeAsyncSequence` |
| Recipe | The `unit -> seq<'T>` argument of a sequence marker |
| Suspension | A call to `AsyncHelpers.Await`, `AsyncHelpers.AwaitAwaiter` or `AsyncHelpers.UnsafeAwaitAwaiter` |
| Runtime-async method | A method with the `Async` (`0x2000`) implementation flag |

## FSharp.Core additions

The `net10.0` target of FSharp.Core adds these members. The `netstandard2.0` and `netstandard2.1` targets do not have them.

```fsharp
namespace Microsoft.FSharp.Core.CompilerServices

module StateMachineHelpers =
    val __runtimeAsyncReturn: 'T -> Task<'T>
    val __runtimeAsyncReturnValueTask: 'T -> ValueTask<'T>
    val __runtimeAsyncReturnUnit: unit -> Task
    val __runtimeAsyncReturnValueTaskUnit: unit -> ValueTask
    val __runtimeAsyncSequence: recipe: (unit -> seq<'T>) -> IAsyncEnumerable<'T>
    val __runtimeAsyncSequenceCancellationToken: unit -> CancellationToken

/// The compiler emits subclasses of this type for sequence markers.
[<AbstractClass>]
type GeneratedRuntimeAsyncSequenceBase<'T> =
    new: unit -> GeneratedRuntimeAsyncSequenceBase<'T>
    abstract GetFreshEnumerator: unit -> GeneratedRuntimeAsyncSequenceBase<'T>
    abstract SetCancellationToken: CancellationToken -> unit
    abstract MoveNextAsync: unit -> ValueTask<bool>
    abstract Close: unit -> unit
    abstract Current: 'T
    member CompleteMoveNext: unit -> unit
    interface IAsyncEnumerable<'T>
    interface IAsyncEnumerator<'T>
    interface IAsyncDisposable
```

Each intrinsic has `[<MethodImpl(MethodImplOptions.NoInlining)>]` and throws when called. The compiler recognizes an application of the intrinsic and does not emit a call to it. A user value with the same name is an ordinary value.

The suspensions are the `System.Runtime.CompilerServices.AsyncHelpers` methods of the runtime specification:

- `Await` for `Task`, `Task<'T>`, `ValueTask`, `ValueTask<'T>` and the four configured awaitables that `ConfigureAwait` returns.
- `AwaitAwaiter` for an `INotifyCompletion` awaiter, and `UnsafeAwaitAwaiter` for an `ICriticalNotifyCompletion` awaiter.

The compiler recognizes these methods only when the assembly that defines `System.Object` declares them.

## Checking a return marker

For `__runtimeAsyncReturn e`:

- The checker checks the application as an application of an ordinary function of type `'T -> Task<'T>`. Thus the expected type gives `'T` before the checker checks `e` ([#21133](https://github.com/dotnet/fsharp/pull/21133)).
- `__runtimeAsyncReturnValueTask` has the type `'T -> ValueTask<'T>`. The `Unit` forms have the types `unit -> Task` and `unit -> ValueTask`.
- The pipe form `e |> __runtimeAsyncReturn` is also a marker.

```fsharp
let add (x: int) (y: int) : Task<int> =
    __runtimeAsyncReturn (AsyncHelpers.Await (getTask x) + y)

let wait () : Task =
    __runtimeAsyncReturnUnit (AsyncHelpers.Await (Task.Delay 10))

let widened () : Task<int64> = __runtimeAsyncReturn 1                    // 'T is int64
let length () : Task<string -> int> = __runtimeAsyncReturn _.Length      // 'T gives the type of _
let nested () = __runtimeAsyncReturn (getTask 1)                         // Task<Task<int>>, no await
```

## Placement of a return marker

After optimization, each body is in one of three positions.

1. **Method body.** The marker is the whole body of a module function, a member or an object-expression member. The compiler emits the body as the IL body of that method and sets the `Async` flag. Generic, static, instance and recursive methods are included.
2. **Lambda body.** The marker is the whole body of a lambda. The compiler sets the `Async` flag on the `Invoke` method of the closure.
3. **Other position.** The compiler moves the body into a new runtime-async closure method and calls it, with the semantics of `(fun () -> __runtimeAsyncReturn e) ()`. The result is a started task, see [Hot start](#execution). The marker does not wait for the task to complete.

```fsharp
let pick (b: bool) : Task<int> =
    if b then __runtimeAsyncReturn (AsyncHelpers.Await (getTask 1))   // 3
    else Task.FromResult 0

let next : int -> Task<int> = fun x -> __runtimeAsyncReturn (x + 1)   // 2
```

With `--optimize-`, the inlined `Run` of a builder usually leaves its marker in position 3.

A source `[<MethodImpl(MethodImplOptions.Async)>]` attribute has no effect. Only a marker sets the flag.

## Execution

The runtime specification defines the execution of a runtime-async method. In summary:

- **Hot start.** The body runs at once, on the thread of the caller. It runs until it completes, or until a suspension must wait for a task or awaiter that is not complete. The caller then gets the task and continues. If the body waits, the rest of the body runs later.
- **Result.** The value of the body is the result of the task. An exception from the body faults the task, also before the first suspension. The call does not throw.
- **Contexts.** The method saves and restores `ExecutionContext` and `SynchronizationContext` around the body. An `AsyncLocal` write in the body is visible after a suspension in the body. It does not leak to the caller.
- **Locals.** The runtime keeps ordinary locals across a suspension, but not byref, byref-like or pinned locals. See [Values that cannot be kept](#values-that-cannot-be-kept).

## Suspensions

A suspension MUST be in the IL body of a runtime-async method after optimization and lowering. Otherwise, the compiler reports FS3918. There are two exceptions:

- A suspension in an inline value is a template. The compiler checks it at each use site, see [Compiled inline members](#compiled-inline-members).
- The compiler does not report a suspension that optimization removes or moves into a body. Examples are a removed branch, and a local function that has one use.

FS3918 applies also to a suspension in a resumable-code state machine, such as `task { }`.

The compiler keeps a task-producing call adjacent to its `Await` when evaluation order permits, so that the runtime can optimize the pair.

## Static composition

Each suspension in a body or recipe MUST stay in the method of that body or recipe. A builder gets this result when its members are `inline` and its function arguments are `[<InlineIfLambda>]`. The compiler does these steps only for code that ends in a body or recipe:

- It inlines each inline value that contains a marker or a suspension at each use site, also with `--optimize-`.
- It inlines each `[<InlineIfLambda>]` function or delegate argument at its application.
- It reduces the application of a closure that an inline combinator returns.
- It copies a suspending callback that a branch selects into each invocation, within the limit in [Scaling](#scaling).
- It inlines a delegate that has one invocation.

These steps keep the order and the number of evaluations of the source, `AsyncLocal` writes included.

The compiler does not inline a callback in these conditions:

- The closure escapes. For example, the code stores it, returns it, or gives it to a non-inline function.
- The call is virtual or through an interface.
- A quotation keeps the callback.
- The callback captures a byref or pinned value that the compiler cannot move.

In these conditions, the suspension stays in a closure method and the compiler reports FS3918.

The compiler MUST NOT inline a call to a function that is not `inline`, if the function or an argument contains a marker or a suspension. This rule includes members and local functions. Thus inlining by size does not decide whether a suspension is legal ([#21187](https://github.com/dotnet/fsharp/pull/21187)).

## Exception handling

The runtime does not permit a suspension in a `catch`, filter, `finally` or `fault` block. The compiler rewrites each `try` whose handler, guard or compensation contains a suspension after inlining. Other `try` expressions keep IL exception handling. The rewrite has the semantics of this code ([#20870](https://github.com/dotnet/fsharp/pull/20870)):

```fsharp
// try body with pat -> handler
let mutable pending: exn = null
let mutable result = Unchecked.defaultof<_>
try result <- body with e -> pending <- e
match pending with
| null -> result
| pat -> handler
| _ -> ExceptionDispatchInfo.Capture(pending).Throw(); result     // Throw does not return

// try body finally compensation
let mutable pending: exn = null
let mutable result = Unchecked.defaultof<_>
try result <- body with e -> pending <- e
compensation
if not (isNull pending) then ExceptionDispatchInfo.Capture(pending).Throw()
result
```

Results of the rewrite:

- A handler and its guard run after the protected block exits. Thus inner `finally` blocks run before the guard, which is the usual order for F#. With `--generate-filter-blocks`, a suspending guard also runs at this time, not in the first pass of exception dispatch. It runs once.
- `reraise ()` in `handler` also becomes `ExceptionDispatchInfo.Capture(pending).Throw()`. The exception is the same object. It keeps its original stack trace, with an added dispatch boundary ([#20870](https://github.com/dotnet/fsharp/pull/20870)).
- The rewrite allocates nothing when the body succeeds ([#20870](https://github.com/dotnet/fsharp/pull/20870)).
- The result type of a rewritten `try` MUST NOT be a byref or byref-like type. The compiler reports FS3926 at the `try` ([#20918](https://github.com/dotnet/fsharp/pull/20918)).

## Values that cannot be kept

A byref local, a byref-like local or a pinned local MUST NOT be used after a suspension on any path. The compiler reports FS3919. The compiler also rejects a byref that an inlined closure captures.

In a struct instance member, `this` is a byref. A body in a struct member must read the fields it needs before the first suspension:

```fsharp
[<Struct>]
type Counter(v: int) =
    member this.Next() : Task<int> =
        __runtimeAsyncReturn (
            let v = v                           // without this copy: FS3919 for 'this'
            AsyncHelpers.Await (Task.Delay 1)
            v + 1)
```

The compiler does not track pinned values through reference cells and captured delegates. It does not always report such uses.

## Other runtime restrictions

- The compiler does not emit the `tail.` prefix in a runtime-async method. Calls in the body are not tail calls.
- `NativePtr.stackalloc` (`localloc`) in a runtime-async method is FS3920, also without a suspension.
- `MethodImplOptions.Synchronized` on a runtime-async method is FS3921.

## Async sequences

```fsharp
let values (work: Task<int>) : IAsyncEnumerable<int> =
    __runtimeAsyncSequence (fun () -> seq {
        yield AsyncHelpers.Await work
        try
            yield AsyncHelpers.Await work + 1
        with _ ->
            AsyncHelpers.Await (Task.Delay 10)
            yield -1
    })
```

- After inlining, the recipe MUST be a lambda whose body is a sequence expression that the compiler can compile to a state machine. Otherwise the compiler reports FS3922. An opaque recipe, and a tail `yield!` of an opaque sequence, are FS3922.
- The compiler applies the recipe at compile time. It lowers the sequence expression as for `seq { }`, into a subclass of `GeneratedRuntimeAsyncSequenceBase<'T>`. Its `MoveNextAsync` method is runtime-async and contains all suspensions of the recipe. The compiler does this also with `--optimize-`.
- Code in the recipe before the sequence expression runs at each enumeration.
- A nested ordinary sequence is synchronous. A suspension in it, for example in the source of a `for`, is FS3918.
- `__runtimeAsyncSequenceCancellationToken ()` gives the token of `GetAsyncEnumerator`. Each `MoveNextAsync` calls `ThrowIfCancellationRequested` on it before it runs recipe code. An awaited operation gets the token only when the recipe supplies it.
- The first `GetAsyncEnumerator` uses the sequence object. Each subsequent call returns an independent copy.
- A `MoveNextAsync` or `DisposeAsync` during a pending `MoveNextAsync` throws `InvalidOperationException`.
- The body, guard, handler and `finally` block of a `try` can suspend. A fault runs the pending `finally` blocks, then the innermost handler. A failure in cleanup replaces the original exception.
- `DisposeAsync` runs the pending `finally` blocks. It does not run handlers.
- An unhandled exception keeps its original stack trace. A successful move allocates no exception object.

## Language version and target

- The feature is `LanguageFeature.RuntimeAsync`, in F# 11.2. The .NET 11.0.100 SDK needs `--langversion:preview` for it. A lower language version gives FS3350.
- The reference assemblies of the target MUST define `MethodImplOptions.Async`. Otherwise the compiler reports FS3351. The `net10.0` and later reference packs define it.
- The checker examines each marker in source. Code generation examines each marker that comes from an inlined library builder, with the language version of the consumer. [#21002](https://github.com/dotnet/fsharp/pull/21002) makes this examination work also with `--optimize-`.
- The compiler does not examine the runtime that executes the program. The .NET 10 runtime loads a type with a runtime-async method only when `DOTNET_RuntimeAsync=1` is set. Otherwise it throws `TypeLoadException`. The .NET 11 runtime supports runtime async by default.
- In the `net10.0` reference assemblies, `AsyncHelpers` has `ExperimentalAttribute`. F# then reports warning FS0057 for each use of `AsyncHelpers` in source.

## Compiled inline members

An inline member also has a compiled IL body, for reflection and for compilers that do not inline it. An IL body with a suspension outside a body cannot run correctly. With [#21002](https://github.com/dotnet/fsharp/pull/21002), such an IL body throws `NotSupportedException`, as for `[<NoDynamicInvocation>]`. Builder authors SHOULD put `[<NoDynamicInvocation>]` on such members.

## Builders

A builder for hot tasks needs no wrapper type. Its computation type is the result type. `Delay` returns the function, and `Run` applies the marker:

```fsharp
type RuntimeTaskBuilder() =
    member inline _.Delay([<InlineIfLambda>] f: unit -> 'T) = f
    member inline _.Run([<InlineIfLambda>] f: unit -> 'T) : Task<'T> = __runtimeAsyncReturn (f ())
    member inline _.Zero() = ()
    member inline _.Return(x: 'T) = x
    member inline _.Combine(first: unit, [<InlineIfLambda>] rest: unit -> 'T) = ignore first; rest ()
    member inline _.While([<InlineIfLambda>] guard, [<InlineIfLambda>] body) = while guard () do body ()
    member inline _.For(xs: seq<'T>, [<InlineIfLambda>] body) = for x in xs do body x
    member inline _.TryWith([<InlineIfLambda>] body, [<InlineIfLambda>] handler) = try body () with e -> handler e
    member inline _.TryFinally([<InlineIfLambda>] body, [<InlineIfLambda>] compensation) =
        try body () finally compensation ()
    member inline _.Using(r: #IAsyncDisposable, [<InlineIfLambda>] body) =
        try body r finally AsyncHelpers.Await (r.DisposeAsync ())
    member inline _.Bind(t: Task<'T>, [<InlineIfLambda>] k: 'T -> 'U) = k (AsyncHelpers.Await t)
    member inline _.Bind(t: Task, [<InlineIfLambda>] k: unit -> 'U) = AsyncHelpers.Await t; k ()
    member inline _.ReturnFrom(t: Task<'T>) = AsyncHelpers.Await t

let runtimeTask = RuntimeTaskBuilder()
```

Other builders change only some members:

- **`ValueTask`.** `Run` applies `__runtimeAsyncReturnValueTask`.
- **Cold computations.** `Run` returns a lambda whose body is a marker (position 2). This lambda can take a `CancellationToken` that the builder passes to its sources.
- **Any awaitable.** A `Bind` or `Source` overload with SRTP constraints on `GetAwaiter`, `IsCompleted` and `GetResult` calls `UnsafeAwaitAwaiter` when the awaiter is not complete.
- **`and!`.** `MergeSources` starts both sources before it awaits one of them.
- **Async sequences.** `Run` applies `__runtimeAsyncSequence` to the delayed recipe. The other members use sequence operations.

The compiler tests have sample builders: [`runtimeTask`, `async2` and `asyncSeq2`](https://github.com/dotnet/fsharp/blob/main/tests/FSharp.Compiler.ComponentTests/Language/RuntimeAsync/README.md). [#20918](https://github.com/dotnet/fsharp/pull/20918) proposes FSharp.Core builders `task` and `taskSeq` in `Microsoft.FSharp.Control.RuntimeAsync`.

## Interaction with other features

- **Quotations.** A marker and a suspension are ordinary calls in a quotation, also with `[<ReflectedDefinition>]`. The evaluation of such a quotation calls the intrinsic, which throws.
- **SRTP.** A builder can use SRTP constraints for awaitables. The compiler solves them before it inlines the builder.
- **`task { }` and `async { }`.** They do not change. A builder can bind `Async<'T>` through `Async.StartImmediateAsTask`.
- **Structs.** See [Values that cannot be kept](#values-that-cannot-be-kept).
- **Type providers.** No interaction.
- **FSharp.Compiler.Service.** No new API. `FSharpExpr` shows a marker as a call to the intrinsic.

# Changes to the F# spec

None. The feature adds no syntax and no typing rule. Like FS-1087, it is a set of compiler-recognized FSharp.Core intrinsics, which the spec does not describe.

# Drawbacks

- **Complexity.** The feature adds an analysis, five optimizer and lowering rewrites, an exception-handling rewrite and a sequence lowering. These are approximately 1,600 lines in five new compiler files, plus changes to the optimizer and the code generator.
- **Late diagnostics.** The consumer of an inline builder can get FS3918 or FS3919 for code in the builder.
- **No fallback.** When resumable code does not compile to a state machine, it uses a slower dynamic implementation. Runtime async reports an error.
- **Code size.** Forced inlining makes methods larger, also with `--optimize-`.
- **Runtime dependency.** The runtime specification is a draft. Only `net10.0` and later targets can use the feature.
- **Two task implementations.** Resumable-code tasks and runtime-async tasks have different restrictions, for example for struct `this`.

# Alternatives

1. **Compile `task { }` with runtime async.** This changes existing code: stack traces, `tail.` emission, and new errors such as FS3919 for struct `this`. An opt-in builder is safer. [fslang-suggestions#1473](https://github.com/fsharp/fslang-suggestions/issues/1473) proposes a project-level opt-in.
2. **A method attribute instead of an expression marker.** The `Run` member of a builder cannot put an attribute on the method of its caller. Lambdas and values also need a marker.
3. **An `await` keyword and an `async` modifier, as in C#.** This is new syntax for one family of types. Computation expressions already supply the syntax. Builders supply the variations: hot or cold start, cancellation, `ValueTask` and sequences.
4. **An implicit await in the marker argument.** This is ambiguous for `Task<Task<'T>>`. An explicit suspension is simpler to specify.
5. **Reject suspensions in handlers**, as low-level resumable code does. Then `use` on `IAsyncDisposable` and awaits in `with` do not work.
6. **Move residual callbacks to separate runtime-async methods.** A separate method has its own `ExecutionContext` scope, so its `AsyncLocal` writes do not flow back to the caller. Each call also allocates a task. An early prototype used this design.
7. **`IAsyncEnumerable` in library code only.** A builder can write `MoveNextAsync` by hand as a runtime-async method. But each builder then needs its own state machine for `yield` positions. The compiler already has the sequence lowering.
8. **Do nothing.** F# tasks keep the cost of resumable-code state machines.

# Prior art

- **C#** compiles an `async` method that returns `Task`, `Task<T>`, `ValueTask` or `ValueTask<T>` as a runtime-async method, with the `runtime-async=on` feature flag ([Roslyn design](https://github.com/dotnet/roslyn/blob/main/docs/compilers/CSharp/Runtime%20Async%20Design.md)). It lowers `await` to `AsyncHelpers` calls. It rewrites an `await` in `catch` or `finally` with a pending exception, as F# does. [Runtime-async streams](https://github.com/dotnet/roslyn/blob/features/runtime-async-streams/docs/compilers/CSharp/Runtime%20Async-Streams%20Design.md) extend the design to async iterators.
- **F# resumable code** ([FS-1087](https://github.com/fsharp/fslang-design/blob/main/FSharp-6.0/FS-1087-resumable-code.md)) composes state machines through inline code. This RFC keeps its model of composition and removes the state machine.
- **F# sequence expressions** supply the lowering for async sequences.

# Compatibility

- **Breaking change.** No. The rewrites apply only to code in a body or recipe. Other code compiles as before. [#21002](https://github.com/dotnet/fsharp/pull/21002) changes the IL body of an inline member only when the member contains a suspension outside a body.
- **Older compilers and source code.** An older compiler treats the intrinsics as ordinary functions. The program then calls an intrinsic, which throws. It also calls `AsyncHelpers` outside a runtime-async method, which the runtime specification forbids.
- **Older compilers and compiled code.** A non-inline runtime-async method is an ordinary `Task`-returning method for all compilers. An older compiler inlines an inline builder into ordinary methods, with the result above. A current compiler with an older language version reports FS3350.
- **FSharp.Core.** A library that also targets `netstandard2.0` must put runtime-async code in `#if NET10_0_OR_GREATER`.
- **Runtime.** See [Language version and target](#language-version-and-target).

# Interop

- Other .NET languages see ordinary methods that return `Task`, `Task<T>`, `ValueTask` or `ValueTask<T>`. Reflection shows `MethodImplAttributes.Async`. There is no `AsyncStateMachineAttribute`. C# runtime-async methods have the same properties.
- The runtime optimizes an await between C# and F# runtime-async methods in both directions.
- C# `await foreach` consumes the result of a sequence marker. `WithCancellation` gives its token to `GetAsyncEnumerator`.

# Pragmatics

## Diagnostics

| Code | Condition | Phase |
|---|---|---|
| FS3350 | Language version lower than 11.2 | Checking, and code generation for inlined markers |
| FS3351 | Reference assemblies without `MethodImplOptions.Async` | Checking |
| FS0057 | Use of `AsyncHelpers` with `net10.0` reference assemblies (warning) | Checking |
| FS3918 | Suspension outside a runtime-async method after inlining | Code generation |
| FS3919 | Byref, byref-like or pinned local, struct `this` included, used after a suspension | Lowering |
| FS3920 | `NativePtr.stackalloc` in a runtime-async method | Code generation |
| FS3921 | `MethodImplOptions.Synchronized` on a runtime-async method | Code generation |
| FS3922 | Recipe that is not statically known | Code generation |
| FS3926 | Rewritten `try` with a byref or byref-like result | Lowering |

FS3918 names the suspension method. It does not tell why the compiler did not inline the code. The compiler does not report a marker that code generation did not consume. Such a marker throws when the program calls it.

## Tooling

- **Debugging.** The compiler emits ordinary sequence points. It emits no `StateMachineMethod` or async stepping records, because there is no `MoveNext` method. Forced inlining keeps the sequence points of user code in a computation expression. It maps the builder code to the call site. Stepping over a suspension, and logical async call stacks, need runtime and debugger support for runtime async. A `MoveNextAsync` method from a builder can lose sequence points.
- **Locals.** The expression evaluator shows the locals of a body. Captures that the compiler hoists out of callbacks keep their source names.
- **Editor.** Completion, tooltips, navigation and colorization do not change. The intrinsics are ordinary values with XML documentation.

## Performance

- **Generated code.** See [Motivation](#motivation).
- **Compilation.** The rewrites run only for code that contains a marker or a suspension. Forced inlining with `--optimize-` adds work for that code. For other code, the compiler scans each file for markers. At every language version, the optimizer also examines the functions that it can inline. [#21002](https://github.com/dotnet/fsharp/pull/21002) adds an examination of compiled inline members, which used approximately 0.1% of the time of a FSharp.Core build.

## Scaling

| Dimension | Expected in hand-written code | Accepted |
|---|---|---|
| Suspensions in one body | 100 | No compiler limit |
| Nesting depth of computation-expression constructs | 20 | No fixed limit, with stack-overflow guards |
| Copies of a branch-selected suspending callback | 10 | 2,000 expression nodes for each callback. Above this limit, the callback stays a closure and its suspension is FS3918. |

## Culture-aware formatting/parsing

Not applicable.

# Implementation status

| Part | Pull request | State |
|---|---|---|
| Markers, suspensions, exception rewrite, FS3918 to FS3922, sequences | [#20235](https://github.com/dotnet/fsharp/pull/20235) | Merged |
| FS3918 for `Await` in `task { }` | [#20584](https://github.com/dotnet/fsharp/pull/20584) | Merged |
| Nested `try/with` after a suspension | [#20586](https://github.com/dotnet/fsharp/pull/20586) | Merged |
| Callbacks that a branch selects | [#20647](https://github.com/dotnet/fsharp/pull/20647) | Merged |
| Sequences: awaits in `try/with`, guard for pending moves | [#20655](https://github.com/dotnet/fsharp/pull/20655) | Merged |
| `Await` of a `Task<'T>` upcast to `Task` | [#20726](https://github.com/dotnet/fsharp/pull/20726) | Merged |
| `ExceptionDispatchInfo` rethrow, no allocation | [#20870](https://github.com/dotnet/fsharp/pull/20870) | Merged |
| FS3926. Without it, the program can throw `TypeLoadException`. | [#20918](https://github.com/dotnet/fsharp/pull/20918) | Draft |
| No inlining of runtime-async code from functions that are not `inline`. Without this change, the optimizing compiler accepts more programs, and can hang on a call to a recursive function. | [#21187](https://github.com/dotnet/fsharp/pull/21187) | Merged |
| `Await` in a loop over an integer range. Without this fix, the optimizing compiler can remove the `Await` call. The result is then incorrect, or the program throws `InvalidProgramException`. | [#21188](https://github.com/dotnet/fsharp/pull/21188) | Merged |
| FS3350 with `--optimize-`, throwing IL for compiled inline members | [#21002](https://github.com/dotnet/fsharp/pull/21002) | Merged |
| Expected type reaches the marker argument | [#21133](https://github.com/dotnet/fsharp/pull/21133) | Merged |
| FSharp.Core `task` and `taskSeq` | [#20918](https://github.com/dotnet/fsharp/pull/20918) | Experiment |

# Unresolved questions

1. **Suggestion.** There is no approved language suggestion.
2. **Names.** The intrinsic names are provisional.
3. **FSharp.Core builders.** Should FSharp.Core supply runtime-async builders, and how does a project select them? See [#20918](https://github.com/dotnet/fsharp/pull/20918), [fslang-suggestions#1473](https://github.com/fsharp/fslang-suggestions/issues/1473) and [fslang-suggestions#1474](https://github.com/fsharp/fslang-suggestions/issues/1474). Should `task { }` use runtime async in a future language version?
4. **Struct `this`.** C# async methods use a copy of a struct `this`. Should a body copy `this` before the first suspension, instead of FS3919?
5. **Source flag.** Should a source `MethodImplOptions.Async` attribute be an error, as in C#?
6. **Diagnostics.** Should the compiler report an unconsumed marker at compile time? Should FS3918 tell why the compiler did not inline the code?
7. **Pinned values.** Should the compiler track pinned values through reference cells and captured delegates?
8. **Tail calls.** How do a tail `yield!` in a sequence, `ReturnFromFinal` ([FS-1330](https://github.com/fsharp/fslang-design/blob/main/FSharp-10.0/FS-1330-support-tailcalls-in-computation-expressions.md)) and runtime tail-await optimizations interact?
9. **Tooling.** Specify stepping in a `MoveNextAsync` method from a builder, and hot reload of runtime-async methods.
