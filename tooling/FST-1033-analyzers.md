# F# Tooling RFC `FST-1033` - F# analyzers

This revision replaces the [2020 discussion draft](https://github.com/fsharp/fslang-design/blob/35e665069331872903691096fa3a7d2e77f67bc5/tooling/FST-1033-analyzers.md).

- [ ] Suggestion
- [ ] Approved in principle
- [x] [Implementation](https://github.com/dotnet/fsharp/pull/21347)
- [ ] [Discussion](https://github.com/fsharp/fslang-design/discussions/FILL-ME-IN)

# Summary

F# analyzer rules report diagnostics in builds and editor checks.
They use a versioned API for syntax and check results. Visual Studio and `fsharp-analyze` apply their fixes.

# Motivation

- A team can ban calls to `System.DateTime.Now` with the same rule in the build and editor.
- A library maintainer can detect new public members and accept a fix that updates the baseline.

# Detailed design

## Add an analyzer to a project

```xml
<ItemGroup>
  <PackageReference Include="Contoso.FSharp.Analyzers" Version="1.0.0" />
  <AdditionalFiles Include="Rules.txt" />
</ItemGroup>
```

From .NET SDK 12, `analyzers/dotnet/fs` assets become `Analyzer` items. An `Analyzer` item can name a local assembly.
NuGet applies `IncludeAssets`, `ExcludeAssets` and `PrivateAssets`. `ExcludeAssets="analyzers"` disables these assets for that reference.

```sh
fsc --target:library --analyzer:Contoso.FSharp.Analyzers.dll \
    --additionalfile:Rules.txt --analyzerconfig:.editorconfig App.fs
```

| MSBuild item | Repeatable compiler option |
| --- | --- |
| `Analyzer` | `--analyzer:<path>` |
| `AdditionalFiles` | `--additionalfile:<path>` |
| `EditorConfigFiles`, `GlobalAnalyzerConfigFiles` | `--analyzerconfig:<path>` |

- MSBuild passes additional files only with analyzer items.
- Relative paths use the working directory in `fsc` and the project directory in project checks.
- `RunAnalyzers=false` disables build and live analysis and overrides both other properties.
- `RunAnalyzersDuringBuild=false` disables analyzers in builds.
- `RunAnalyzersDuringLiveAnalysis=false` disables live analyzer checks in the editor.
- Both modes run analyzers by default.
- MSBuild finds configuration files beside `Compile`, `CompileBefore` and `CompileAfter` sources and in ancestor directories.
- `DiscoverEditorConfigFiles=false` disables discovery of `.editorconfig` files.
- `DiscoverGlobalAnalyzerConfigFiles=false` disables discovery of `.globalconfig` files and use of `GlobalAnalyzerConfigFiles`.
- MSBuild passes existing files from `GlobalAnalyzerConfigFiles`. Direct calls supply paths.

## Set severity and rule options

```editorconfig
root = true

[*.{fs,fsi,fsx}]
dotnet_analyzer_diagnostic.severity = warning
dotnet_analyzer_diagnostic.category-Style.severity = suggestion
dotnet_diagnostic.APP0001.severity = error
dotnet_diagnostic.FS0025.severity = error
contoso_max_line_length = 120

[Generated/**/*.fs]
dotnet_diagnostic.APP0001.severity = none
```

- Configuration follows [EditorConfig](https://editorconfig.org/) and [.NET global analyzer configuration](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/configuration-files).
- Section patterns match paths case-sensitively. Later matching sections and nearer `.editorconfig` files take precedence.
- `root = true` excludes ancestor `.editorconfig` settings. Global analyzer configuration still applies.
- The name `.globalconfig` marks a file as global. As in Roslyn, so does an `is_global` key before the first section, with any value.
- Named global sections use absolute paths. Settings before the first section apply to the project.
- For a key in a global section, the file with the highest `global_level` wins before validation. As in Roslyn, a tie removes the key even if values match.
- A valid value in a matching global section overrides the project-wide value, regardless of `global_level`.
- A finding without a file location uses only project-wide per-diagnostic severity.
- Per-diagnostic settings apply to compiler warnings even without analyzers. They do not change compiler errors.
- For compiler warnings, step 2 uses only `dotnet_diagnostic.<id>.severity`. In step 3, `--warn:N` suppresses compiler warnings above level `N`.

| Setting | Effect |
| --- | --- |
| `default` | Use the rule's default unless the finding supplies a severity |
| `none` | Suppress the diagnostic |
| `silent` | `Hidden` |
| `refactoring` | Alias for `silent` |
| `suggestion` | `Info` |
| `warning` | `Warning` |
| `error` | `Error` |

- The last entry for a key in a section replaces earlier entries before validation.
- Ordinary `.editorconfig` files set severity only in named sections.
- An invalid per-diagnostic severity, including `unset`, reports `FS3927` when the host reads options for a file that the section matches.
- An invalid per-diagnostic value leaves any severity from an earlier matching section, or from before the first section, in effect.
- An invalid global winner does not fall back to a lower `global_level` for that key and section.
- An invalid value of either `dotnet_analyzer_diagnostic` key gives no diagnostic. Step 2 then tries the next key.
- Earlier values of the invalid key do not apply.

Analyzers define their own keys. `c.Options` gives file options, or global options in signature and project callbacks.
`c.GlobalOptions` gives global options, including `build_property.*` from `CompilerVisibleProperty` items.
Severity keywords and option keys ignore case. Custom values keep their case except `unset`, which lookup returns as `ValueSome "unset"`.

- An analyzer diagnostic identifier matches `[A-Za-z][A-Za-z0-9_. -]*(?<! )` in full. Digits are optional.
- The compiler reserves initial `FS` followed by a nonletter or the end of the identifier. This test ignores case.
- Warning switches and source directives match the full identifier, including case.
- Switches accept interior spaces within one argument. Source directives and configuration keys do not.
- Internal dots stay part of the identifier in `dotnet_diagnostic.<id>.severity`.
- Analyzers can share an identifier. Per-diagnostic settings, switches and directives affect all their findings.

```sh
fsc --nowarn:"TON 618" App.fs
```

| MSBuild property | Compiler option |
| --- | --- |
| `NoWarn` | `--nowarn:APP0001` |
| `WarnOn` | `--warnon:APP0001` |
| `WarningsAsErrors` | `--warnaserror:APP0001` |
| `WarningsNotAsErrors` | `--warnaserror-:APP0001` |
| `TreatWarningsAsErrors` | `--warnaserror` |

```fsharp
module Example

#nowarn "APP0001"
let allowed = ""
#warnon "APP0001"
let reported = ""
```

The last switch in each pair wins. MSBuild passes `WarnOn` after `NoWarn` and `WarningsNotAsErrors` after `WarningsAsErrors`.
Rule enablement and finding severity follow this order:

1. Enable opt-in rules by `--warnon:ID`, `--warnaserror:ID` or a per-diagnostic severity other than `none`, including `default`.
   - Directives do not opt a rule in. `--nowarn:ID` and `--warnaserror-:ID` block opt-in by `--warnaserror:ID`.
2. Select the first applicable severity:
   - `dotnet_diagnostic.<id>.severity`
   - `dotnet_analyzer_diagnostic.category-<category>.severity`
   - `dotnet_analyzer_diagnostic.severity`

   Each per-diagnostic switch bypasses both `dotnet_analyzer_diagnostic` keys. So does a finding without a file location.
3. Before severity changes, `--warn:0` suppresses findings below `Error`. Other `--warn` levels have no effect.
   - In its scope, `#warnon` overrides the level, as does `--warnon:ID`.
   - `#nowarn` and `--nowarn:ID` suppress by identifier, including errors.
   - In its scope, `#warnon` undoes `--nowarn:ID` without changing severity.
4. A finding that steps 1 to 3 suppress stays suppressed. For other findings, `--warnaserror:ID` forces `Error` even with per-diagnostic `none`.
5. Without `--warnaserror:ID`, apply the selected severity. Per-diagnostic `none` still suppresses a finding with `--warnon:ID` or `--warnaserror-:ID`.
   - With `--warnaserror-:ID` and `dotnet_diagnostic.<id>.severity = error`, a `Warning` finding stays a warning. An `Info` or `Hidden` finding becomes an error.
6. Apply global `--warnaserror` to remaining warnings unless `--warnaserror-:ID` applies.

Hidden findings can offer editor fixes. `fsc` omits them.
`#line` changes displayed locations. Configuration uses unmapped paths.
Warning scopes use unmapped start positions. Fixes use unmapped paths and positions.

## Write a rule

`FSharp.Analyzers.Contracts` provides the author API.

```fsharp
module Contoso.FSharp.Analyzers

open FSharp.Analyzers

[<AnalyzerExport>]
let rules () =
    analyzer [
        rule "APP0001" {
            title "Simplify a Boolean if"
            category "Style"

            onSyntax (fun (c: Context<ISynExprIfThenElse>) ->
                let node = c.Node
                let quoted = Syntax.ancestors node |> Seq.exists (fun parent -> parent :? ISynExprQuote)

                match node.ThenExpr, node.ElseExpr with
                | SynExpr.Const t, Some(SynExpr.Const e) when not (node.IsElif || quoted || Syntax.containsDirectives node) ->
                    match t.Constant, e.Constant with
                    | SynConst.Bool t, SynConst.Bool e when t.Item && not e.Item ->
                        let fix = [ { Span = c.Span; NewText = $"({node.IfExpr.SourceText} : global.System.Boolean)" } ]
                        Diagnostic.create c.Span "Return the condition instead of a Boolean if expression."
                        |> Diagnostic.withFix "Use the condition" fix
                        |> c.Emit
                    | _ -> ()
                | _ -> ())
        }
    ]
```

- `SynExpr.Const` and `SynConst.Bool` are Contracts active patterns. They return the views `ISynExprConst` and `ISynConstBool`.
- The rule skips `elif` branches, quoted expressions and spans with directive lines.
- The annotation keeps the condition Boolean when only the `if` constrained its type. Code cannot redefine `global.System.Boolean`.
- It offers no `not (c)` fix for the reversed form, because code can redefine `not`.
- A public static method with `[<AnalyzerExport>]` returns `IAnalyzerRegistration`. All such methods in an assembly load.
- The compiled method has no parameters and no type parameters. F# compiles `let register () =` in a module to a method without parameters.
- A marked method with another shape, or on a generic type, causes `FS3932`.
- A rule declares an identifier and subscriptions. It can supply a description and help link.
- `c.Report` uses the node span and the rule's default severity.
- `c.Emit` accepts a diagnostic with a custom span and optional fixes.
- `severity Severity.Info` sets `IRuleRegistration.Severity` instead of its default of `Warning`.
- `Diagnostic.withSeverity` overrides the rule's default for one finding before the severity and suppression rules apply.
- `enabledByDefault false` makes the rule opt-in.

```fsharp
val configured:
    string list -> (ProjectContext -> IRuleRegistration list seq) -> IAnalyzerRegistration

val withGeneratedCodeAnalysis:
    GeneratedCodeAnalysisFlags -> IAnalyzerRegistration -> IAnalyzerRegistration
```

- The first argument to `configured` lists the identifiers the factory can return. The host matches these by case.
- The host calls the factory again when a `ProjectContext` field differs from the last call. The fields are `Directory OutputFile OutputKind Defines LanguageVersion AdditionalFiles`, including additional file text.
- Configuration options are not `ProjectContext` fields. Callbacks read them through `c.Options` and `c.GlobalOptions`.
- Checks can call the same registration concurrently. Within one check, callbacks run one at a time.
- Registrations must synchronize shared mutable data. Report findings before the callback returns.
- A retained view remains readable after the callback. It keeps data from the original check even after edits.

| Subscription | View |
| --- | --- |
| `onSyntax` | Parsed syntax and source ranges |
| `onTyped` with `IFSharpDeclaredSymbol` | Declarations in the current file |
| `onTyped` with `IFSharpFile` | Checked file and its symbol uses |
| `onTyped` with `IFSharpSymbolUse` | Symbol references and definitions |
| `onTyped` with `IFSharpExprCall` | Checked calls and their resolved members |
| `onSignature` | Partial assembly signature on file checks, assembly signature on project checks |
| `onProject` with `IFSharpProjectSignature` | Same view, on project checks only |
| `onProject` with `IFSharpProject` | Project facts and checked files with symbol uses |

- `ISynExprIfThenElse` selects one kind. `ISynExpr` selects a group of kinds.
- `onSyntaxKinds` and `onTypedKinds` select kinds by enum value. The host rejects author-defined kinds with `FS3932`.
- The typed view shows checked forms before optimization. A typed expression can link back to its syntax node.
- A checked pipeline can appear as a call with extra bindings. Use syntax for a rule about the source text.
- The context gives project facts and a cancellation token. File callbacks can read source text.
- `c.Compilation` gives the assembly signature and references. On a file check, the signature covers that file and the files before it.
- `IFSharpProject` gives metadata type lookup and the entry point.
- Syntax, declaration and signature callbacks do not receive symbol uses.

`withGeneratedCodeAnalysis` sets a registration's flags. `GeneratedCodeAnalysisFlags.None` clears both flags that apply by default.

- Without `Analyze`, the host skips file callbacks for nodes within generated spans.
- `Analyze` leaves signature and project callbacks unchanged. Views keep generated nodes, including files in a project view.
- Without `ReportDiagnostics`, the host omits findings within generated spans from any callback.
- These file name tests ignore case:
  - Prefix `TemporaryGeneratedFile_`
  - `.designer`, `.generated`, `.g`, `.g.i` before the extension
- A leading comment with `<auto-generated` or `<autogenerated` marks a generated file.
- `generated_code = true` or `generated_code = false` overrides file tests. Declaration attributes still apply.
- Only the resolved `System.CodeDom.Compiler.GeneratedCodeAttribute` marks a declaration as generated.
- This covers the declaration body and nested members whose whole span lies inside it.
- The attribute on a signature declaration does not mark the matching implementation.
- `c.IsGeneratedCode` applies to the whole file.

### File declarations

| Interface | Kind | Data |
| --- | --- | --- |
| `IFSharpDeclarationFile` | `FSharpDeclarationFile` | Root with `FileName` |
| `IFSharpDeclaredSymbol` | `FSharpDeclaredSymbol` | `Symbol` and `Span` |

| File in a successful check | Declarations in its view |
| --- | --- |
| Unpaired `.fs` or any `.fsi` | Its public, internal and private declarations |
| `.fs` with a paired `.fsi` | None |

- Declarations present only in a paired `.fs` appear in neither view.
- The views include type abbreviations and extension members but omit compiler-generated members and fields.
- Nested declarations appear under enclosing declarations that the view includes.
- `Span` uses the signature location if available, or the declaration location otherwise.
- A parent node gives no access to checked expression bodies. Expression callbacks do not subscribe to declaration kinds.

## Describe a fix

```fsharp
let addEntry (file: AdditionalText) diagnostic =
    let span =
        { FileName = file.Path
          StartLine = 1; StartColumn = 0
          EndLine = 1; EndColumn = 0 }

    diagnostic
    |> Diagnostic.withLineInsertionFix "Add entry" [ { Span = span; NewText = "entry\n" } ]
```

- Each call adds a titled fix. The tool checks all edits before it accepts a fix.
- The Contracts type `AdditionalText` gives `Path`, `Text` and `Exists`.
- Spans exclude the end. Lines start at one and columns count `UTF-16` code units from zero.
- Fixes can edit source files in the check or any declared additional file. A file check covers one source file.
- A path in both roles uses the analyzed source text.
- A missing declared file has empty `Text` and `Exists = false`. A fix creates it only while absent.
- The host rejects invalid ranges, conflicts within a fix and targets outside those inputs.
- The tool drops the fix if any target changes after analysis or conflicts with an earlier fix.
- Across fixes, overlapping or identical spans in one file conflict, with the exceptions below.
- An insertion inside a replacement conflicts. An insertion at either boundary does not.
- Identical edits have the same span and text. Visual Studio combines them if both are replacements or both are line insertions.
- `fsharp-analyze` treats identical edits as conflicts unless both are line insertions.
- `withLineInsertionFix` requires an empty span in a declared additional file. Empty text can create an empty file.
- Both tools merge line insertions at one position. They omit empty lines and exact duplicates only among the inserted lines.
- They sort the inserted lines in ordinal order without regard to case. Case-sensitive ordinal order breaks ties.
- The first accepted insertion at that position selects `\r\n` if its text contains it, or `\n` otherwise.
- Nonempty merged text ends with one break. It starts with one if any insertion starts with `\r` or `\n`.

## Pack and load

```xml
<PropertyGroup>
  <TargetFramework>netstandard2.0</TargetFramework>
</PropertyGroup>
<ItemGroup>
  <PackageReference Include="FSharp.Analyzers.Authoring" Version="0.9.0" PrivateAssets="all" />
</ItemGroup>
```

- Authoring adds the Contracts reference and packing targets without a Roslyn reference.
- It includes instructions for AI coding agents to port a Roslyn rule to F#.
- `dotnet pack` puts the analyzer and private managed dependencies under `analyzers/dotnet/fs`.
- Analyzer packages omit Contracts and FSharp.Core. Compatible references bind to the host copies.
- The host skips managed assemblies that do not reference Contracts. Dependencies need no such reference.
- As in Roslyn, an assembly without an `[<AnalyzerExport>]` method adds no rules and no diagnostic.
- `fsc` loads analyzers from their paths. The compiler service loads copies by default so the originals remain replaceable.
- The host resolves private dependencies beside the requesting assembly. Separate directories can carry different versions.
- A load fails if it needs an unresolved Contracts, FSharp.Core or private reference.
- If export discovery or a factory call needs an unresolved reference, registration fails.
- Analyzer items add neither compilation references nor program runtime dependencies.

## Test a rule

The test project references `FSharp.Analyzers.Testing` and the analyzer project.

```fsharp
open FSharp.Analyzers.Testing
Analyzer.Verify "module M\nlet f x = {|APP0001:if x then true else false|}"
```

- Use any test framework. One source string still checks a project.
- Discovery needs one analyzer assembly in the output folder. Otherwise it fails and lists candidates by name and path.
- `TestProject.withAnalyzer` selects an assembly by name or `.dll` path instead.
- Debug the test to hit breakpoints in the rule.
- `TestProject.ofFiles` supplies sources in compile order. `withAdditionalFile`, `withEditorConfig` and `withOptions` supply the other inputs.
- `{|APP0001:text|}` marks the span of an expected finding. Markup accepts compiler diagnostic identifiers such as `FS0025` and identifiers the analyzer declares.
- Other `{|x:text|}` forms stay source text. `{|Name:string|}` stays an anonymous record type unless the analyzer declares `Name`.
- `Check` returns all reported diagnostics, including compiler diagnostics and hidden analyzer findings. Suppressed findings do not appear.
- `Verify` fails on missing or unexpected identifier and span pairs. These count:
  - All analyzer findings and `AD0001`
  - Compiler errors and `FS3932`
- Other compiler warnings count only if their identifier occurs in markup. The comparison ignores messages and severities.
- `VerifyFix` takes the first fix per finding of any severity. A title selects the first exact match and skips findings without one.
- The first check selects identifiers whose selected fix has edits. The test fails if it selects none.
- It takes the identifiers in ordinal order and rechecks before each new identifier.
- Conflicts follow the `fsharp-analyze` rules and fail the test. It compares all source and additional file text.
- A missing file differs from an empty one.
- The test fails if any check, including the final one, reports:
  - A compiler error
  - `AD0001`
  - `FS3932`
- The test package pins its compiler service and Contracts versions.

## Shipped analyzers

Both packages use warning severity by default.

### Banned API

```xml
<PackageReference Include="FSharp.Analyzers.BannedApi" Version="0.9.0" />
<AdditionalFiles Include="BannedSymbols.txt" />
```

```text
P:System.DateTime.Now; Pass a clock
M:M.hidden
M:M.C.Find(System.Int32)
M:M.C.Find(System.String)
M:M.C.op_Addition(M.C,M.C)
T:M.Choice
```

- The analyzer reads `BannedSymbols.txt` and `BannedSymbols.*.txt` from `AdditionalFiles`.
- Entries use the shared [documentation comment identifier format](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/documentation-comments#d42-id-string-format), as exposed by `XmlDocSig`.
- Method overloads use their .NET parameter types. Operators use compiled names such as `op_Addition`.
- `RS0030` reports a use of a banned symbol. A namespace ban covers nested namespaces and their types and members.
- A type ban covers its members and union cases. To ban one union case, add the case name to the type entry: `T:M.Choice.Blocked`.
- Each use reports one `RS0030`. Its text comes from the first matching entry in this order:
  - the symbol, then a member it overrides
  - its enclosing types, innermost first
  - its namespaces, innermost first
- If several entries name one symbol, the first in ordinal file path and line order supplies the text.
- `RS0031` reports duplicate entries that resolve. Unknown symbols have no effect.
- `RS0030` says `The symbol '<name>' is banned in this project`. It appends a colon and the optional text after the semicolon.
- No fixes.

### Public API

```xml
<PackageReference Include="FSharp.Analyzers.PublicApi" Version="0.9.0" />
```

```text
#nullable enable
module Acme.Greetings
val Acme.Greetings.hello : name:string -> string
type Acme.Store = class
new Acme.Store.``.ctor`` : unit -> Acme.Store
static member Acme.Store.Create : unit -> Acme.Store
member Acme.Store.Name : string with get
member Acme.Store.Find : key:int -> string
member Acme.Store.Find : key:string -> string
type Acme.Customer = { Name:string; Id:int }
type Acme.Counter = struct
type Acme.IStore = interface
type Acme.Choice = First of value:int | Second
type Acme.Box<'T> = class
```

- File checks report only `RS0016`. Project checks can report all six.
- Nonblank entries match one exact line, including case and spaces.
- Entries use qualified names and F# type notation, with type abbreviations expanded. They include argument names when available.
- Generic values list their type parameters with the compiler's names: `let id x = x` gives `val M.id<'a> : x:'a -> 'a`.
- Type spelling:

  ```text
  F# names:     unit bool byte sbyte int16 uint16 int uint32 int64 uint64
                nativeint unativeint float32 float decimal char string obj
  Postfix:      int list   int option   int voption   int[]
  Other types:  System.Collections.Generic.List<int>
  ```
- `*` joins tupled arguments. `->` separates curried arguments and the return type.
- Type lines include record fields and union cases when the type's representation is public. Otherwise the line ends in `= class`, or `= struct` for a struct type.
- A paired `.fsi` supplies the names and signatures of the public or protected declarations it contains.
- Unless `AdditionalFiles` includes a `PublicAPI.*` item, the package declares `PublicAPI.Shipped.txt` and `PublicAPI.Unshipped.txt` in the project directory.
- Projects can declare both paths under `PublicAPI/$(TargetFramework)/` for separate baselines.
- The analyzer reads only declared files named `PublicAPI.Shipped*.txt` or `PublicAPI.Unshipped*.txt`.
- `#nullable enable` is optional and must match the first line exactly. It does not change generated entries.
- Other `#nullable` lines cause `RS0024`.
- In an unshipped file, start the entry line with `*REMOVED*`: `*REMOVED*val Acme.Greetings.hello : name:string -> string`.
- A removal marker in a shipped file causes `RS0024`.
- For `RS0017`, a removal marker cancels only a matching unmarked entry.

| Code | Meaning |
| --- | --- |
| `RS0016` | No unmarked entry for a public or protected declaration |
| `RS0017` | Unmarked entry has no matching public or protected declaration |
| `RS0024` | Invalid public API file contents |
| `RS0025` | Duplicate entry without a removal marker |
| `RS0048` | One kind of public API file is missing or undeclared |
| `RS0050` | A public or protected declaration still has a removal marker |

`RS0048` applies when only one kind, shipped or unshipped, has a declared file on disk.
It names the first missing declared file of the other kind, in ordinal path order. If there is none, it names `PublicAPI.Shipped.txt` or `PublicAPI.Unshipped.txt` in the project directory, for the missing kind.
A project check reports `RS0016` and `RS0050` if a public or protected declaration has only a removal marker.

`RS0016` offers one line insertion fix per declared unshipped file, for existing and missing targets.
The fixes follow the ordinal order of those file paths. No declared target means no fix.
A fix for a missing target creates it with the text `#nullable enable\n<entry>\n`. It creates all missing declared shipped files as empty files.
A fix for an existing target leaves missing shipped files alone.
An insertion at the end adds a leading break if the last line has none.

# Changes to the F# spec

In §12.4, `#nowarn` and `#warnon` accept analyzer diagnostic identifiers without spaces.
`#nowarn` accepts unquoted arguments from F# 9. `#warnon` requires F# 10.
An unquoted argument ends at a space, so `#nowarn APP-1` names one identifier.
Arguments with the reserved `FS` prefix use the compiler warning number rules.

| Argument | Result |
| --- | --- |
| `FS0040` | Warning 40 |
| `FS0O40`, `FS` | Invalid warning number |
| `FSAC0001` | Analyzer diagnostic identifier |

The [FS-1146 warning scopes](https://github.com/fsharp/fslang-design/blob/main/FSharp-10.0/FS-1146-scoped-nowarn.md#detailed-specification) require F# 10 or later. Analyzer identifiers add no version gate.
Expression and declaration forms, type checking and code generation stay unchanged.

# Drawbacks

- An analyzer runs arbitrary code in the host process and can delay editing or compilation.
- The compiler must keep published views usable. Visual Studio must maintain fix preview and undo.

# Alternatives

| Alternative | Reason to retain the proposed design |
| --- | --- |
| Use `-r` references | References expose types to source and can flow to runtime output |
| Read undeclared files | The host cannot track inputs or validate edit targets |
| Translate EditorConfig to compiler flags | Flags lose file severities, rule options and generated-code settings |
| Give each analyzer source and compiler arguments | Each semantic analyzer repeats the check |
| Expose raw compiler trees | Analyzers inherit binary breaks in the tree types |
| Use Roslyn to parse analyzer configuration | Adds a Roslyn version dependency to compiler-service hosts |
| Export Roslyn fix providers | Authors need Roslyn. Visual Studio needs analyzer reference support |
| Add dynamic fix lookup to Roslyn | Needs Roslyn changes and a Visual Studio release |

# Prior art

- The 2020 draft proposed a separate assembly for stable syntax, expression and symbol interfaces.
- [dotnet/fsharp#11057](https://github.com/dotnet/fsharp/pull/11057) prototyped analyzers using raw compiler types. It closed unmerged.
- [Ionide's FSharp.Analyzers.SDK](https://github.com/ionide/FSharp.Analyzers.SDK) supports F# rules with diagnostics and fixes.
- [dotnet/fsharp#16219](https://github.com/dotnet/fsharp/issues/16219) lists uses for analyzers.
- [Roslyn analyzers](https://learn.microsoft.com/en-us/visualstudio/code-quality/roslyn-analyzers-overview) share package assets and warning settings across build and editor.

# Compatibility

- Older compilers do not run these analyzers. Older SDKs need explicit analyzer items and a compatible compiler and targets.
- The compiler flags have no language version gate.
- Some invalid directive arguments become analyzer identifiers.
- Builds now pass `.editorconfig` and `.globalconfig` files to the compiler.
- An existing entry such as `dotnet_diagnostic.FS1182.severity = warning` now applies and can turn on a warning that is off by default. Setting both discovery properties to `false` restores the earlier behavior.
- Contracts targets `netstandard2.0`. Its only package dependency is FSharp.Core `11.0.100` or later.
- Contracts `0.9` is a preview and uses assembly version `0.9.0.0`. It can break binary compatibility.
- Contracts `1.x` only adds API and uses assembly version `1.0.0.0`.
- A newer `1.x` host runs older `1.x` analyzers without a rebuild. An older host has no later API additions.
- `1.x` preserves signatures, layouts and kind values. It adds no required members to interfaces that analyzers implement.
- New hosts can add kinds and views. Rules must accept unknown kind values.
- A breaking release needs a new package and assembly identity. Hosts can support both side by side.

# Interop

- F# rules inspect imported .NET symbols and metadata. They do not analyze C# or Visual Basic source.
- A managed assembly can export an `IAnalyzerRegistration`. Roslyn analyzers cannot run on F# source.
- A package can carry F# and C# analyzer assets. Each compiler uses its own language's assets.

# Pragmatics

## Diagnostics

| Code | Severity | Condition |
| --- | --- | --- |
| `FS3932` | Warning | Analyzer load or registration fails |
| `AD0001` | Warning | A rule throws or returns an invalid fix during analysis |
| `FS3926` | Error | Cannot read a configuration file |
| `FS3927` | Warning | Invalid per-diagnostic severity |
| `FS3928` | Warning | A global configuration section lacks an absolute file path |
| `FS3929` | Warning | A global key ties at the highest `global_level` |

- `FS3932` reports `Unable to load analyzer '<path>': <reason>`. No rule from that assembly runs for the check.
- Invalid, reserved or undeclared identifiers cause `FS3932`, even from a factory.
- `FS3932` and `AD0001` accept `dotnet_diagnostic.<id>.severity`.
- `FS3932` obeys `--warn`. The [per-diagnostic switches](#set-severity-and-rule-options) use warning number `3932`.
- The enablement and severity steps for analyzer findings apply to `AD0001`.
- `AD0001` uses the span of the node that the failing callback received. Signature and project nodes have no file location, so project-wide settings apply.
- `Emit` throws `InvalidOperationException` for a finding with an invalid fix, and the host drops that finding.
- It stops calling a failed callback for that check. Other callbacks continue.
- With `FS3928`, the host ignores only the invalid section.

## Tooling

```fsharp
let syntax = parseResults.GetSyntaxView sourceText
let typed = checkResults.GetTypedView(parseResults, sourceText)
let declarations = checkResults.GetDeclarationView(parseResults, sourceText)
```

- `GetDeclarationView` does not require `keepAssemblyContents`.
- Without `keepAssemblyContents`, `GetTypedView` returns `None` for an implementation file. It can still return a view for a checked signature file.
- Neither the default background checker nor the transparent compiler uses `keepAssemblyContents` to select callbacks.
- `GetTypedView` contains no nodes from the file declaration view.

| `FSharpChecker` call | Rule findings |
| --- | --- |
| `ParseAndCheckFileInProject`, `CheckFileInProject` | In the file check result |
| `CheckFileInProjectAllowingStaleCachedResults` | In the file check result, if available |
| `ParseAndCheckProject` | In the project check result |
| `GetBackgroundCheckResultsForFileInProject` | With `FSharpChecker.Create(useTransparentCompiler = true)` only |
| `TryGetRecentCheckResultsForFile` | From a cached file check result, if available |
| `ParseFile`, `GetBackgroundParseResultsForFileInProject` | No rule findings |

- A file check runs file callbacks for the requested file and enabled `onSignature` callbacks once. It omits `onProject`.
- The signature includes checked declarations through that file. `SourceFiles` lists only that file.
- With the transparent compiler, `checkDependenciesOnly = true` can omit unrelated earlier declarations. It does not populate the file check cache.
- `TryGetRecentCheckResultsForFile` with `FSharpProjectSnapshot` reads cached results from that checker.
- A file check omits findings in other files. A signature rule can repeat a finding at each requested file.
- A project check runs file callbacks per file and enabled `onSignature` and `onProject` callbacks once.
- File callbacks for opt-in rules run only in files that enable them.
- Per-diagnostic `none` skips file callbacks even for rules enabled by default.
- `--warnaserror:ID` overrides `none`.
- A signature or project callback runs if any file in the check, or the project-wide settings, enable its rule.
- Project-wide severity applies without a file. There, a rule on by default stays enabled even if every file sets `none`.
- Findings use enablement and severity at their own locations, or project-wide settings without a file. `fsc` and `fsharp-analyze` check the project.

| Check condition | Available callbacks and views |
| --- | --- |
| Compiler-service check recovers from parse or type errors | Syntax callbacks use the recovered tree. Others use available checked data. |
| `.fs` file check returns no checked implementation | Syntax and enabled `onSignature` callbacks only |
| `.fsi` file check recovers | Syntax, typed and signature callbacks. Declaration callbacks need a checked signature. |
| Project check completes with errors | Project and signature callbacks can see a partial assembly signature |
| Parse-only call or check stops before analysis, including parse errors in `fsc` | No callbacks |
| `fsc` type checking returns a result with errors | Analysis runs |

Recovered views can omit data or contain incomplete type information.
An editor can read findings and fixes without rerunning the rule.

| Diagnostic property | Data |
| --- | --- |
| `AnalyzerDescriptor` | Title, category, description, help link |
| `ExtendedData` | Fix titles and their edits in `AnalyzerFixesExtendedData` |
| Each edit | `Range`, `OldText`, `NewText`, `ContentHash`, `IsNewFile`, `MergeLines` |

`ExtendedData` is an experimental FCS API.

### Visual Studio

- Visual Studio gets analyzer inputs from the design-time build and shows their findings with compiler diagnostics.
- The F# light bulb offers fixes with preview and undo.
- Fix All works within the file, project or solution. It matches diagnostic identifier and fix title.
- It counts only the chosen kind of fix: line insertion or replacement. Every other fix is a replacement, even with empty spans.
- Fix All skips a finding unless exactly one fix matches.
- It visits projects in the order the solution lists them, and documents in the order each project lists them.
- In each document, it takes findings by start position. Equal positions have no guaranteed order.
- It can edit source and additional files, even outside the workspace.
- Fix All stops without edits if a conflicting fix shares a file with a fix from another project.

### Command line

```sh
dotnet tool install --global FSharp.Analyzers.Cli
fsharp-analyze App.fsproj --format json
fsharp-analyze App.fsproj --fix
fsharp-analyze App.fsproj --fix:APP0001,RS0016 --severity warning
```

- The tool restores the project and builds its project references. It gets compiler arguments from a design-time build.
- A single target needs no `--framework`. With several targets and no `--framework`, the tool exits with status `2`.
- Only `--fix` writes edits. It uses the selected framework's source and additional files.
- By default, frameworks share `PublicAPI.Shipped.txt` and `PublicAPI.Unshipped.txt`.
- The `--fix` list matches identifiers by case.
- Hidden diagnostics do not appear in reports or fix selection.
- `--severity` takes `info`, `warning` or `error`. It sets the minimum for fixes on every pass and defaults to `warning`.
- The first check selects the identifiers of findings at or above `--severity` whose first fix has edits.
- Each selected identifier gets one pass in ordinal order. The tool tries the first fix of each such finding, in the order that the pass's check returns them.
- In an overlap, the earlier fix applies and the tool refuses the later one.
- After writing edits, the tool checks again. A new finding can get a fix only if its identifier has a pass pending.

Text is the default. Diagnostics precede fix results.
The report uses the last completed project check. `--severity` does not filter its diagnostics.
Text columns start at one.

```text
C:\App\Program.fs(2,19,2,52): warning APP0001: Return the condition instead of a Boolean if expression.
```

Both formats use `info`, `warning` and `error`. With `--format json`, lines start at one and columns start at zero.
The tool prints the compiler's range even without a source location. For `FS3932`, `file` is `commandLineArgs` and coordinates are zero.

```json
{
  "diagnostics": [
    {
      "id": "APP0001", "severity": "warning", "message": "Return the condition instead of a Boolean if expression.",
      "title": "Simplify a Boolean if", "category": "Style", "description": "", "helpLink": "",
      "file": "C:\\App\\Program.fs",
      "startLine": 2, "startColumn": 18, "endLine": 2, "endColumn": 51,
      "fixes": [{
        "title": "Use the condition",
        "edits": [{
          "file": "C:\\App\\Program.fs",
          "startLine": 2, "startColumn": 18, "endLine": 2, "endColumn": 51,
          "oldText": "if first > 0 then true else false", "newText": "(first > 0 : global.System.Boolean)",
          "contentHash": "hvN85JaXxb3/WDzd76cb6MjFkM8OgOsKaKGXI/rd6Rc=", "isNewFile": false
        }]
      }]
    }
  ],
  "applied": [],
  "refused": []
}
```

The tool omits all four descriptor fields only if the diagnostic has no descriptor.
A rule's description and help link default to empty strings.
A finding without fixes has an empty `fixes` array.
For each accepted fix, `applied` gives one entry per target the pass wrote. `file` names that target.
In `refused`, `file` names the first target in `edits`. The tool sorts edits by path, then by start and end position.
Both arrays give `id` and `title`. Only `refused` adds `reason`.
Both arrays omit unselected fixes. A pass that needs no writes adds no entries for accepted fixes.

| Why a selected fix did not apply | `reason` |
| --- | --- |
| Edit conflicts | `it overlaps another fix` |
| Target text or existence no longer matches | `the source changed since it was checked` |
| Additional input changed during check | `an analyzer input changed while the project was checked` |
| First edit target changed or was unreadable during check | `the source changed while it was checked or is not UTF-8 text` |
| Another target failed that check and the first passed | `a fix target changed while checked` |
| Write failed or target changed before write | `a fix target changed or could not be written` |

If the tool finds a change before a later write, it tries to undo the earlier writes of the pass.
It does the same if a write throws `IOException` or `UnauthorizedAccessException`, or if a target is no longer text.

It restores the original bytes of targets that still match its writes. A failed restore does not stop the other restores.
`applied` omits the failed pass, even if writes remain. `refused` lists its fixes.
The tool then checks the project again, so the diagnostics agree with the files.
A refused fix does not change the exit status. Later passes still run.

After argument processing, a tool failure or cancellation ends the report with its message.
The text format prints a last `error:` line. `--format json` adds a top-level `error` string.

| Exit status | Meaning |
| --- | --- |
| `0` | No error diagnostics |
| `1` | Error diagnostics remain |
| `2` | Invalid arguments or tool failure |
| `130` | Cancellation |

## Performance

- With no analyzers, a check does no extra analyzer work.
- A typed callback runs only for its registered kinds. A callback for quoted expressions does not run inside this binding:

```fsharp
let n () : int = (1 + 2) * (3 + 4)
```

- In an optimized build of the compiler, a skipped binding adds no allocation.
- The host checks cancellation before each callback.
- A callback that ignores cancellation finishes. The host then runs no further callbacks for that check.
- If the token requests cancellation, an `OperationCanceledException` ends the check without producing `AD0001`.
- MSBuild tracks changes to analyzer inputs and their item lists.
- The compiler service tracks analyzer assemblies, their directories and all `.dll` files there by timestamp.
- It tracks additional and configuration files the same way.
- After an `.editorconfig` edit, `FSharpChecker.Create(useTransparentCompiler = true)` can reuse parsed sources. The default checker parses them again.
- The compiler service detects changes on disk to analyzer inputs only through these timestamps.

## Scaling

- More matching callbacks increase analysis time.
- `IFSharpProject` can retain checked file contents.
- The design adds no fixed limit on file size or number of analyzers.

## Culture-aware formatting/parsing

Configuration keywords and command-line fix ordering do not depend on the current culture. Analyzers supply their own message text.

# Unresolved questions

- Which preview API members need changes before the first binary-compatible release?
- How does a `1.x` host keep a kind whose compiler shape F# removes, so that old registrations still load?
- Should every `1.x` Contracts package retain the FSharp.Core dependency floor of the first release?
- What must match before a project check can reuse file findings made with a partial signature?
