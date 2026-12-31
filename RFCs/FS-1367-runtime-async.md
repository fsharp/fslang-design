# F# RFC FS-1367 - Runtime-async methods

The implementation precedes this RFC, as for [FS-1087](https://github.com/fsharp/fslang-design/blob/main/FSharp-6.0/FS-1087-resumable-code.md). This RFC specifies the design for review. There is no language suggestion, because the feature adds no syntax and no typing rule.

- [x] Suggestion N/A
- [ ] Approved in principle
- [x] [Implementation](https://github.com/dotnet/fsharp/pull/20235)
- [x] [Discussion](https://github.com/fsharp/fslang-design/pull/872)

Related: [FS-1087 resumable code](https://github.com/fsharp/fslang-design/blob/main/FSharp-6.0/FS-1087-resumable-code.md), [FS-1097 task builder](https://github.com/fsharp/fslang-design/blob/main/FSharp-6.0/FS-1097-task-builder.md), [FS-1098 `InlineIfLambda`](https://github.com/fsharp/fslang-design/blob/main/FSharp-6.0/FS-1098-inline-if-lambda.md), [fslang-suggestions#1473](https://github.com/fsharp/fslang-suggestions/issues/1473) (`ConditionalAutoOpen`), [fslang-suggestions#1474](https://github.com/fsharp/fslang-suggestions/issues/1474) (`valueTask`).

The words MUST, MUST NOT and SHOULD have the meanings in [RFC 2119](https://www.rfc-editor.org/info/rfc2119/).

# Summary

The F# compiler can emit .NET runtime-async methods. In these methods, the .NET runtime suspends and resumes the code, and the compiler generates no state machine.

FSharp.Core adds compiler intrinsics for this. `__runtimeAsyncReturn e` makes `e` the body of a runtime-async method and returns a task. In `e`, a call to `AsyncHelpers.Await` waits for a task. `__runtimeAsyncSequence` does the same for a sequence expression and returns an `IAsyncEnumerable<'T>`.

The intrinsics are for authors of computation-expression builders. Application code uses the builders.

# Motivation

[FS-1097](https://github.com/fsharp/fslang-design/blob/main/FSharp-6.0/FS-1097-task-builder.md) compiles `task { }` with resumable code. Each `task` becomes a struct state machine, with a method builder, awaiter fields and a `MoveNext` jump table. A task that suspends boxes its state machine, at each level of an async call chain. The state machines also make the IL, stack traces and debugging more complex.

.NET 10 adds runtime async ([specification](https://github.com/dotnet/runtime/blob/main/docs/design/specs/runtime-async.md), [code-generation contract](https://github.com/dotnet/runtime/blob/main/docs/design/coreclr/botr/runtime-async-codegen.md)). The runtime suspends and resumes methods that have the `Async` implementation flag. It captures a continuation only when a callee really suspends. C# compiles `async` methods this way with the `runtime-async=on` feature flag. [Performance](#performance) compares the results.

F# has no `async` method modifier. An await occurs only in a computation expression, and a library defines the builder. Thus F# needs:

1. a way for library code to make a method body runtime-async,
2. a way to suspend, and
3. a guarantee that inline builders keep each suspension in that method.

## Design principles

1. No new syntax.
2. The feature is a low-level mechanism for builder authors.
3. Composition is static, through `inline` and `[<InlineIfLambda>]`, as for resumable code.
4. The F# metadata format does not change. A marker is an ordinary application of an FSharp.Core value.
5. The runtime defines the execution semantics. The compiler adds no scheduling semantics of its own.
6. Suspension is explicit. The compiler never inserts an await.
7. There is no dynamic fallback. Code that the compiler cannot compose is an error, not a slower path.

# Detailed design

## Example

This builder shows how the parts of the feature operate together:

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

let totalLength (paths: string list) : Task<int> =
    runtimeTask {
        let mutable total = 0
        for path in paths do
            let! text = File.ReadAllTextAsync path
            total <- total + String.length text
        return total
    }
```

The builder needs no wrapper type. Its members are ordinary synchronous code, `Bind` suspends, and `Run` applies the marker. With optimization, `totalLength` compiles to one method with the `Async` flag. This method calls `AsyncHelpers.Await` directly. There is no state machine type and no closure.

## Terms

| Term | Meaning |
|---|---|
| Return marker | `__runtimeAsyncReturn`, `__runtimeAsyncReturnValueTask`, `__runtimeAsyncReturnUnit` or `__runtimeAsyncReturnValueTaskUnit` |
| Marker body | The argument of a return marker |
| Sequence marker | `__runtimeAsyncSequence` |
| Recipe | The `unit -> seq<'T>` argument of a sequence marker |
| Suspension | A call to `AsyncHelpers.Await`, `AsyncHelpers.AwaitAwaiter` or `AsyncHelpers.UnsafeAwaitAwaiter`. The call is a suspension also when the awaited task is complete. |
| Runtime-async code | Code that contains a marker or a suspension |
| Runtime-async method | A method with the `Async` (`0x2000`) implementation flag. Only the compiler makes such methods, from marker bodies and recipes. |
| Callback | A function or delegate argument for an `[<InlineIfLambda>]` parameter |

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

The compiler recognizes these methods only in the assembly that defines `System.Object`. A user type with the name `AsyncHelpers` is an ordinary type.

## Return markers

In the examples, `getTask` has the type `int -> Task<int>`.

### Type checking

The checker checks `__runtimeAsyncReturn e` as an application of an ordinary function. Thus the expected type gives `'T` before the checker checks `e`. The pipe form `e |> __runtimeAsyncReturn` is also a marker. A return marker can also be a first-class value, as in `List.map __runtimeAsyncReturn`.

```fsharp
let add (x: int) (y: int) : Task<int> =
    __runtimeAsyncReturn (AsyncHelpers.Await (getTask x) + y)

let wait () : Task =
    __runtimeAsyncReturnUnit (AsyncHelpers.Await (Task.Delay 10))

let widened () : Task<int64> = __runtimeAsyncReturn 1                    // 'T is int64
let length () : Task<string -> int> = __runtimeAsyncReturn _.Length      // 'T gives the type of _
let nested () = __runtimeAsyncReturn (getTask 1)                         // Task<Task<int>>, no await
```

### Placement

After inlining, each marker is in one of three positions:

1. **Method.** The marker is the full body of a module function, a member or an object-expression member. The compiler emits the marker body as that method and sets the `Async` flag.
2. **Lambda.** The marker is the full body of a lambda. The compiler sets the `Async` flag on the `Invoke` method of the closure.
3. **Other.** All other positions. The compiler emits `(fun () -> __runtimeAsyncReturn e) ()`.

```fsharp
let next (x: int) : Task<int> = __runtimeAsyncReturn (x + 1)          // 1

let adder (n: int) : int -> Task<int> =
    printfn "created"
    fun x -> __runtimeAsyncReturn (x + n)                             // 2

let pick (b: bool) : Task<int> =
    if b then __runtimeAsyncReturn (AsyncHelpers.Await (getTask 1))   // 3
    else Task.FromResult 0
```

The execution is the same in the three positions. Positions 2 and 3 use a closure, which adds a rule for [byrefs](#byrefs-and-pinned-values). With `--optimize-`, a computation expression usually has its marker in position 3.

A source `[<MethodImpl(MethodImplOptions.Async)>]` attribute has no effect.

### Execution

The runtime specification and the code-generation contract define the execution of a runtime-async method. In summary:

- **Hot start.** The marker body runs at once, on the thread of the caller. The caller gets the task when the marker body completes, or when it must wait for the first time.
- **Resumption.** After a wait for a task, the code continues on the captured `SynchronizationContext`. `ConfigureAwait(false)` prevents this.
- **Result.** The value of the marker body is the result of the task. An `OperationCanceledException` cancels the task, and other exceptions fault it. The call does not throw, also when the exception occurs before the first suspension.
- **Contexts.** The method restores `ExecutionContext` and `SynchronizationContext` when it returns to the caller. Thus an `AsyncLocal` write stays visible in the marker body after a suspension, but does not flow to the caller.

## Suspensions

A suspension MUST be in a runtime-async method after inlining. Otherwise, the compiler reports FS3918. This rule also applies in `task { }`, whose state machine is not a runtime-async method.

The compiler does not check a suspension in the definition of an `inline` function or member. It checks each inlined copy.

### Inlining

- An `inline` function or member that contains runtime-async code is inlined at each use site, also with `--optimize-`.
- In a marker body or a recipe, a callback is inlined where the code calls it. If a branch selects the callback, the compiler copies each alternative to each call, within the limit in [Scaling](#scaling).
- A call to a function or member that is not `inline` is not inlined, if the function or an argument contains runtime-async code. This rule includes local functions.

Inlining keeps the order and the number of evaluations of the source, `AsyncLocal` writes included.

A callback stays a closure in these conditions, and a suspension in it is FS3918:

- The code stores the callback, returns it, or gives it to a function that is not `inline`.
- The call is virtual or through an interface.
- A quotation contains the callback.
- The callback captures a byref or pinned value that the compiler cannot move.

With `--optimize+`, the compiler can also remove a branch, or simplify a local function that is unused or used once. If this removes a suspension or moves it into a runtime-async method, the code compiles. The same code gives FS3918 with `--optimize-`. A local function that contains a suspension SHOULD be `inline`. It then compiles in both modes.

### Exception handling

The runtime does not permit a suspension in a `catch`, filter, `finally` or `fault` block. If the handler, the guard or the `finally` block of a `try` contains a suspension, the compiler rewrites the `try`. Other `try` expressions do not change. The rewrite has the semantics of this code:

```fsharp
// try body with pat -> handler
let mutable pending: exn = null
let mutable result = Unchecked.defaultof<_>
try result <- body with e -> pending <- e
match pending with
| null -> result
| pat -> handler
| _ -> ExceptionDispatchInfo.Capture(pending).Throw(); result     // Throw does not return

// try body finally cleanup
let mutable pending: exn = null
let mutable result = Unchecked.defaultof<_>
try result <- body with e -> pending <- e
cleanup
if not (isNull pending) then ExceptionDispatchInfo.Capture(pending).Throw()
result
```

- The guard and the handler run after the `try` block exits. Thus inner `finally` blocks run before the guard, which is the usual order for F#. This applies also with `--generate-filter-blocks`.
- `reraise ()` in the handler becomes `ExceptionDispatchInfo.Capture(pending).Throw()`. The exception object and its original stack trace stay the same.
- The rewrite allocates nothing when the `try` block succeeds.
- The result type of a rewritten `try` MUST NOT be a byref or byref-like type. Otherwise, the compiler reports FS3926.

### Byrefs and pinned values

The runtime does not keep byref, byref-like and pinned values across a suspension. Thus there are two rules:

- Code MUST NOT use such a value after a suspension on any path. This applies also to an operand that comes before a suspension in the same expression. Otherwise, the compiler reports FS3919.
- A computation expression, and a marker body in position 2 or 3, MUST NOT capture such a value, also before a suspension. Otherwise, the compiler reports FS0406, as for other closures. The marker body of an object-expression member has the same rule, which includes the parameters of the member.

An operand that takes the address of a local, a static, an array element or a field is permitted. The compiler takes this address after the suspension. It evaluates the object, the array and the indexes, and checks the bounds, before the suspension.

```fsharp
f &x (AsyncHelpers.Await t)                    // permitted
a.[i].F <- AsyncHelpers.Await t                // permitted
f span (AsyncHelpers.Await t)                  // FS3919
let r = &x in f &r (AsyncHelpers.Await t)      // FS3919
```

In a struct member, `this` is a byref. Copy the necessary fields before the computation expression:

```fsharp
[<Struct>]
type Counter(v: int) =
    member this.Next() : Task<int> =
        let v = v                    // without this copy: FS0406
        runtimeTask {
            do! Task.Delay 1
            return v + 1
        }
```

The compiler does not track pinned values through reference cells and captured delegates. It does not always report such uses.

### Other runtime restrictions

- The compiler does not emit the `tail.` prefix in a runtime-async method.
- `NativePtr.stackalloc` in a runtime-async method is FS3920, also without a suspension.
- `MethodImplOptions.Synchronized` on a runtime-async method is FS3921. On an object-expression member, the compiler ignores this option.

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

The compiler lowers the recipe as for `seq { }`, into a subclass of `GeneratedRuntimeAsyncSequenceBase<'T>`. The `MoveNextAsync` method of this subclass is a runtime-async method and contains all suspensions of the recipe.

**Recipe**

- After inlining, the recipe MUST be a lambda whose body is a sequence expression. Otherwise, the compiler reports FS3922. For example, the recipe cannot be a parameter of a function that is not `inline`. A `yield!` of another sequence cannot be the last operation.
- Code in the recipe before the sequence expression runs at each enumeration.
- A recipe is a `seq<'T>`, so its `for` and `yield!` accept only synchronous sequences. A builder supplies the code that consumes an `IAsyncEnumerable<'T>`.
- A suspension in a nested sequence expression is FS3918.

**Enumeration**

- The first `GetAsyncEnumerator` uses the sequence object. Each subsequent call returns an independent copy.
- A `MoveNextAsync` or `DisposeAsync` during a pending `MoveNextAsync` throws `InvalidOperationException`.

**Cancellation**

- `__runtimeAsyncSequenceCancellationToken ()` in the recipe gives the token of `GetAsyncEnumerator`. An awaited operation gets the token only when the recipe supplies it.
- The compiler does not check the token, as for C# async iterators. A builder that needs automatic cancellation does the check. In the recipe, an enclosing `try ... with` can handle the exception. In an enumerator that wraps the sequence, it cannot.

**Exceptions**

- The `try` block, guard, handler and `finally` block can suspend.
- An exception runs the pending `finally` blocks, then the innermost handler. An exception from a `finally` block replaces the original exception. An unhandled exception keeps its original stack trace.
- `DisposeAsync` runs the pending `finally` blocks. It does not run handlers.

## Compiled inline members

An `inline` member also has a compiled method, for reflection and for compilers that do not inline it. If the member contains a suspension outside a marker body or recipe, this method cannot run correctly. It then throws `NotSupportedException`, as for `[<NoDynamicInvocation>]`.

## Language version and target

- The feature is `LanguageFeature.RuntimeAsync`, in F# 11.2. The .NET 11.0.1xx SDKs need `--langversion:preview` for it. A marker with a lower language version is FS3350. This includes a marker that comes from an inlined library builder.
- The reference assemblies of the target MUST define `MethodImplOptions.Async`. Otherwise, the compiler reports FS3351. The `net10.0` and later reference packs define it.
- The compiler does not examine the runtime that executes the program. The .NET 11 runtime supports runtime async by default. The .NET 10 runtime supports it only when `DOTNET_RuntimeAsync=1` is set. Otherwise, it throws `TypeLoadException` when it loads a type with a runtime-async method.
- In the `net10.0` reference assemblies, `AsyncHelpers` has `ExperimentalAttribute`. F# then reports warning FS0057 for each use of `AsyncHelpers` in source.

## Other builders

These builders change only some members of the [example](#example):

- **`ValueTask`.** `Run` applies `__runtimeAsyncReturnValueTask`.
- **Cold computations.** `Run` returns a lambda whose body is a marker. This lambda can take a `CancellationToken` that the builder passes to its sources.
- **Any awaitable.** A `Bind` or `Source` overload with SRTP constraints on `GetAwaiter`, `IsCompleted` and `GetResult` calls `UnsafeAwaitAwaiter` when the awaiter is not complete.
- **`and!`.** `MergeSources` starts both sources before it awaits one of them.
- **Async sequences.** `Run` applies `__runtimeAsyncSequence` to the delayed recipe. The other members use sequence operations.

The compiler tests have sample builders: [`runtimeTask`, `async2` and `asyncSeq2`](https://github.com/dotnet/fsharp/blob/main/tests/FSharp.Compiler.ComponentTests/Language/RuntimeAsync/README.md).

## Interaction with other features

- **`task { }` and `async { }`.** They do not change. A builder can bind `Async<'T>` through `Async.StartImmediateAsTask`.
- **`reraise ()`.** [FS-1347](https://github.com/fsharp/fslang-design/blob/main/RFCs/FS-1347-reraise-in-computation-expressions.md) permits it in the handler of a computation expression. It operates in the same way in a runtime-async builder, also after a suspension.
- **Quotations.** A marker and a suspension are ordinary calls in a quotation, also with `[<ReflectedDefinition>]`. The evaluation of such a quotation calls the intrinsic, which throws.
- **SRTP.** The compiler solves the constraints of a builder before it inlines the builder.
- **Type providers.** No interaction.
- **FSharp.Compiler.Service.** No new API. `FSharpExpr` shows a marker as a call to the intrinsic.

# Changes to the F# spec

None. The feature adds no syntax and no typing rule.

# Drawbacks

- **Complexity.** The feature adds an analysis and several rewrites to the optimizer and the code generator.
- **Late diagnostics.** The consumer of a builder can get FS3918 or FS3919 for code in the builder.
- **Two optimization modes.** Some code with local functions or removed branches compiles only with `--optimize+`, see [Inlining](#inlining).
- **No fallback.** Resumable code that does not compile to a state machine uses a slower dynamic implementation. Such code is an error here.
- **Code size.** Forced inlining makes methods larger, also with `--optimize-`.
- **Runtime dependency.** The runtime specification is a draft. Only `net10.0` and later targets can use the feature.
- **Two task implementations.** Resumable-code tasks and runtime-async tasks have different restrictions.

# Alternatives

1. **A method attribute instead of a marker.** The `Run` member of a builder cannot put an attribute on the method of its caller. Lambdas and values also need a marker.
2. **An `await` keyword and an `async` modifier, as in C#.** This is new syntax for one family of types. Computation expressions already supply the syntax. Builders supply the variations: hot or cold start, cancellation, `ValueTask` and sequences.
3. **An implicit await in the marker body.** This is ambiguous for `Task<Task<'T>>`. An explicit suspension is simpler to specify.
4. **Reject suspensions in handlers**, as low-level resumable code does. Then `use` on `IAsyncDisposable` and awaits in `with` do not work.
5. **Move remaining callbacks to separate runtime-async methods.** A separate method has its own `ExecutionContext` scope, so its `AsyncLocal` writes do not flow back. Each call also allocates a task.
6. **`IAsyncEnumerable` in library code only.** A builder can write `MoveNextAsync` by hand as a runtime-async method. But each builder then needs its own state machine for `yield` positions. The compiler already has the sequence lowering.
7. **Do nothing.** F# tasks keep the cost of resumable-code state machines.

# Prior art

- **C#** lowers `await` to `AsyncHelpers` calls. It rewrites an `await` in `catch` or `finally` with a pending exception, as F# does ([Roslyn design](https://github.com/dotnet/roslyn/blob/main/docs/compilers/CSharp/Runtime%20Async%20Design.md)). [Runtime-async streams](https://github.com/dotnet/roslyn/blob/features/runtime-async-streams/docs/compilers/CSharp/Runtime%20Async-Streams%20Design.md) extend the design to async iterators.
- **F# resumable code** ([FS-1087](https://github.com/fsharp/fslang-design/blob/main/FSharp-6.0/FS-1087-resumable-code.md)) composes state machines through inline code. This RFC keeps its model of composition and removes the state machine.
- **F# sequence expressions** supply the lowering for async sequences.

# Compatibility

- **Breaking change.** FS3918 applies at every language version. A call to `AsyncHelpers.Await` in an ordinary method compiled before, but the runtime specification does not permit it. Other code without markers compiles as before.
- **Older compilers and source code.** An older compiler treats the intrinsics as ordinary functions. The program then calls an intrinsic, which throws.
- **Older compilers and compiled code.** A runtime-async function that is not `inline` is an ordinary `Task`-returning method for all compilers. An older compiler inlines an `inline` builder into ordinary methods, and the program then throws. A current compiler with an older language version reports FS3350.
- **FSharp.Core.** A library that also targets `netstandard2.0` must put runtime-async code in `#if NET10_0_OR_GREATER`.

# Interop

- Other .NET languages see ordinary methods that return `Task`, `Task<T>`, `ValueTask` or `ValueTask<T>`. Reflection shows `MethodImplAttributes.Async`. There is no `AsyncStateMachineAttribute`. C# runtime-async methods have the same properties.
- The runtime optimizes an await between C# and F# runtime-async methods in both directions.
- C# `await foreach` consumes the result of a sequence marker. `WithCancellation` gives its token to `GetAsyncEnumerator`.

# Pragmatics

## Diagnostics

| Code | Condition | Phase |
|---|---|---|
| FS0057 | Use of `AsyncHelpers` with `net10.0` reference assemblies (warning) | Checking |
| FS0406 | Capture of a byref, byref-like or pinned value in a computation expression, in a marker body in position 2 or 3, or in the marker body of an object-expression member | Checking, and code generation |
| FS3350 | Language version lower than 11.2 | Checking, and code generation for inlined markers |
| FS3351 | Reference assemblies without `MethodImplOptions.Async` | Checking |
| FS3918 | Suspension outside a runtime-async method after inlining | Code generation |
| FS3919 | Byref, byref-like or pinned value used after a suspension | Lowering |
| FS3920 | `NativePtr.stackalloc` in a runtime-async method | Code generation |
| FS3921 | `MethodImplOptions.Synchronized` on a runtime-async method | Code generation |
| FS3922 | Recipe that is not known at compile time | Code generation |
| FS3926 | Rewritten `try` with a byref or byref-like result | Lowering |

FS3918 names the suspension method. It does not tell why the compiler did not inline the code. A `__runtimeAsyncSequenceCancellationToken ()` outside a recipe has no diagnostic. It throws when the program calls it.

## Tooling

- **Debugging.** The compiler emits ordinary sequence points and no async stepping records, because there is no state machine. Inlining keeps the sequence points of user code in a computation expression, and maps the builder code to the call site. Stepping over a suspension, and logical async call stacks, need runtime and debugger support for runtime async. A `MoveNextAsync` method from a builder can lose sequence points.
- **Locals.** The debugger shows the locals of a marker body with their source names.
- **Editor.** Completion, tooltips, navigation and colorization do not change. The intrinsics are ordinary values with XML documentation.

## Performance

The [description of dotnet/fsharp#20918](https://github.com/dotnet/fsharp/pull/20918) compares `let!` on a chain of helper tasks (100 awaits for each call, BenchmarkDotNet, .NET 11, x64):

| `task` (FS-1097) | Runtime-async `task` | C# runtime async |
|---|---|---|
| 3,439 ns, 13,224 B | 91 ns, 72 B | 92 ns, 72 B |

There is no such gain when each await really suspends. An earlier revision of that description measured 100 `Task.Yield` awaits on .NET 11 rc.2: 39.7 µs for `task` and 44.5 µs for runtime async.

The compiler keeps a call that produces a task adjacent to its `Await` when the evaluation order permits. The runtime can then optimize the pair.

For other code, the compilation cost is a scan of each file and of the functions that the optimizer can inline.

## Scaling

| Dimension | Expected in hand-written code | Accepted |
|---|---|---|
| Suspensions in one marker body or recipe | 100 | No compiler limit |
| Nesting depth of computation-expression constructs | 20 | No fixed limit, with stack-overflow guards |
| Copies of a callback that a branch selects | 10 | 2,000 expression nodes in total for all copies of one callback. Above this limit, the callback stays a closure. |

## Culture-aware formatting/parsing

Not applicable.

# Unresolved questions

1. **Names.** The intrinsic names are provisional.
2. **FSharp.Core builders.** Should FSharp.Core supply runtime-async builders, and how does a project select them? See [#20918](https://github.com/dotnet/fsharp/pull/20918), [fslang-suggestions#1473](https://github.com/fsharp/fslang-suggestions/issues/1473) and [fslang-suggestions#1474](https://github.com/fsharp/fslang-suggestions/issues/1474). Should `task { }` use runtime async in a future language version? This changes stack traces and `tail.` emission in existing code, and adds errors such as FS3919.
3. **Optimization modes.** Should code that compiles only with `--optimize+` be an error in both modes?
4. **Struct `this`.** C# async methods use a copy of a struct `this`. Should F# also copy `this`, instead of FS0406 and FS3919?
5. **Source flag.** Should a source `MethodImplOptions.Async` attribute be an error, as in C#?
6. **Diagnostics.** Should `__runtimeAsyncSequenceCancellationToken` outside a recipe be a compile-time error? Should FS3918 tell why the compiler did not inline the code?
7. **Pinned values.** Should the compiler track pinned values through reference cells and captured delegates?
8. **Tail calls.** How do a tail `yield!` in a sequence, `ReturnFromFinal` ([FS-1330](https://github.com/fsharp/fslang-design/blob/main/FSharp-10.0/FS-1330-support-tailcalls-in-computation-expressions.md)) and runtime tail-await optimizations interact?
9. **Tooling.** Specify stepping in a `MoveNextAsync` method from a builder, and hot reload of runtime-async methods.
