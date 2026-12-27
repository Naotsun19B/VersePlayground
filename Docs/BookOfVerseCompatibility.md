# Book of Verse compatibility with VerseCmd

Windows x64 · required patches only · [Reproduction](#reproduction) · [Source evidence](#source-evidence) · [API index](#api-index)

On 2026-12-27, [A](../Versions/ue6-main-f9f48a4bf1b9/version.json) and
[B](../Versions/ue6-main-7dc0dff55638/version.json) successfully compiled and ran examples
from five module paths, including Random and SpatialMath. Text and Math share the Verse path.
Five other paths failed at import.
These results apply only to the expressions below. The [index](#api-index) covers the broader book.

| Probe | Module | Representative | Declaration | Import | Name | Compile | Output A / B | Dependency and next step |
|---|---|---|---|---|---|---|---|---|
| Hello | implicit | Main, Print | sample | – | yes | passed | Hello, World! | Run [HelloWorld](../Samples/HelloWorld/HelloWorld.verse) first |
| Missing | implicit | MissingBookSymbol | absent by design | – | V3506 | failed | blocked | Check diagnostic reporting |
| Sum | intrinsic | int + int | compiler | – | yes | passed | 7 | Keep as language control |
| Text | /Verse.org/Verse | ToString(int) | input | yes | yes | passed | 7 | Keep the int overload as a control |
| Math | /Verse.org/Verse | Clamp(int), Sqrt | input | yes | yes | passed | 4 3.000000 | Use existing math bindings |
| Task | /Verse.org/Concurrency | task.Await | input | yes | yes | passed | 7 | Keep the spawn and Await control |
| Clock | /Verse.org/Simulation | Sleep, GetSimulationElapsedTime | input | yes | yes | passed | 0.049280 / 0.049945 | Keep timer overrides |
| Dice | /Verse.org/Random | GetRandomInt | input | yes | yes | passed | 1 / 3 | Use native random, check bounds |
| Rotation | /Verse.org/SpatialMath | IdentityRotation | input | yes | yes | passed | 0.000000 | Use standard rotation |
| Texture | /Verse.org/Assets | texture | outside | V3587 | blocked | failed | blocked | Test type visibility before asset loading |
| Group | /Verse.org/AgentGroup | member_info_interface | outside (file changed in B) | V3587 | blocked | failed | blocked | Check type only, isolate from team services |
| Children | /Verse.org/SceneGraph | entity.GetEntities | outside | V3587 | blocked | failed | blocked | Separate construction from live scene use |
| Number | /UnrealEngine.com/JSON | Parse, value.AsInt | outside | V3587 | blocked | failed | blocked | Investigate package registration |
| Legacy | /UnrealEngine.com/Temporary/SpatialMath | IdentityRotation | outside | V3587 | blocked | failed | blocked | Prefer standard path for new code |

One result covers both builds unless two values are shown. Clock and Dice are single observations. A dash means no import was needed.
**Input** and **outside** describe source evidence. The former identifies a declaration in a
package input directory. For the latter, both sparse checkouts omit the corresponding plugin
and neither VNI graph includes its package. **Blocked** means the preceding error prevented
an independent name check or execution. Host behavior beyond that point remains untested.

### Measured results

For each build, the final comparison covers 36 folders, each tested with both commands in
[Reproduction](#reproduction).
In that set, all check requests returned protocol 1, `ok: true` and exit 0. Read the diagnostics as well.

| Folders per build | Check and compiler diagnostics | Normal exit | Standard output |
|---|---|---|---|
| Hello | none | 0 | Hello, World! |
| Sum and the six successful full bodies | none | 0 | begin, value above, end |
| Import and Name variants of those six probes | none | 0 | begin, end |
| Missing | V3506, unknown MissingBookSymbol | 1 | empty |
| Texture, Group, Children, Number and Legacy, Import variant | V3587, unknown logical scope | 1 | empty |
| Same five, Name and full body | V3587 then V3506 for the unresolved symbol. LegacyName reports V3506 twice (rotation and IdentityRotation). | 1 | empty |

The first rejected segment was Assets, AgentGroup or SceneGraph under Verse.org, or
UnrealEngine.com itself for Number and Legacy. All 16 negative cases per build reported a
compile failure on stderr before Main. They provide no evidence of a missing native binding
or a world requirement at runtime. The other 20 launched successfully.
As a separate scheduler control, [Timers](../Samples/Timers/Timers.verse) passed check and
ran to the end of Main with exit 0 on each build.

## Source evidence

| Build | ue6-main commit | Evidence |
|---|---|---|
| A | `f9f48a4bf1b9c76013ccb9c42cd08b1879339b9d` | VNI 13:00:16, verse.exe 13:03:56 JST |
| B | `7dc0dff55638417c9cbc3853fe8084d80095fd50` | VNI 12:52:32, verse.exe 12:58:25 JST |

Both Win64 Development builds started with separate working copies of `7b10b716074a` and
empty installation directories on 2026-12-27. HEAD, manifest and Setup state agreed for each
engine. Each reverse patch check passed. No optional patches were enabled. Both require
[debugger-constructor-self](../Patches/debugger-constructor-self.patch),
[verse-simulation-sleep](../Patches/verse-simulation-sleep.patch) and
[verse-ide-analysis](../Patches/verse-ide-analysis.patch). Compare the
[A](../Versions/ue6-main-f9f48a4bf1b9/sparse-paths.txt) and
[B](../Versions/ue6-main-7dc0dff55638/sparse-paths.txt) checkout lists separately from the Git trees.

### Package graph and public visibility

Paths below start at `Engine/`. Both generated `Intermediate/Build/Win64/verse/VNI.vproject` files give these
`packages[].desc.settings.dependencyPackages`. Short names refer to the keys in this table.

| Key | Package | Direct dependencies |
|---|---|---|
| Cmd | Engine/VerseCmd | Native, Predicts, Verse, Simulation, Spatial |
| Native | Solaris/VerseNative | none |
| Predicts | Solaris/VersePredicts | Native |
| Verse | Verse/Verse | Native, Predicts |
| Simulation | VerseSimulation/VerseSimulation | Native, Predicts, Verse, Metadata |
| Spatial | VerseSpatialMath/VerseSpatialMath | Native, Predicts, Verse, Metadata, Restricted |
| Metadata | VerseSimulationMetadata/VerseSimulationMetadata | Native, Predicts, Verse |
| Restricted | EpicGamesEngineRestricted/EpicGamesEngineRestricted | Native, Predicts, Verse |

Metadata and Restricted are transitive from Cmd. Spatial is direct. Restricted uses
`/Verse.org/Temporary`, a different root from the Legacy probe. Of 67 tracked files under A's
eight input directories, the only A-to-B change was a comment in
`Plugins/Solaris/Source/VerseNative/Verse/Native/ValidatorIgnoreAccessSpecifiersAttribute.native.verse`.
The VerseCmd tree and relevant Solaris selection logic agree. The table compares dependencies as sets.

1. `Source/Programs/VerseCmd/Private/Script.cpp` creates a PublicUser project in
   `MakeScriptIde`. In `Plugins/Solaris/Source/Solaris/Private/SolarisIde.cpp`,
   `EnsureDataSourcePackageExists` can add all other source packages when dependencies are empty.
2. In that same Solaris directory, `SolarisModule.cpp` links `CreateProjectSource`,
   `GatherAllVniPackages` and `ConvertVniPackage`. In `FindDigestsForPackage`,
   `GetDigestCodeForPackage` supplies PublicOnly and PublicAndEpicInternal separately.
   A public digest can replace the regular one when the latter is missing or when implicit modules
   need no internal API. On both builds, CDB stopped in this function for all eight
   packages during a fresh HelloWorld launch. At entry and return, both `_PublicDigest` and
   `_Digest` were unset for every package (optional result 0xff). No digest variant was
   selected, so there was no digest version or digest dependency list to report.
3. To reproduce, load the matching verse.pdb, break at `FSolarisModule::FindDigestsForPackage`
   and inspect the same `uLang::CSourcePackage` by address before and after each call. Check
   `_Name` and both optional results before reading any payload. The external digest path in
   `Source/Runtime/VerseCompiler/Private/uLang/Toolchain/Toolchain.cpp` requires a populated
   digest. Source packages explain why a missing digest can coexist with successful imports.
   This observation covers the initial launch only. Keep digest contents local.

### Probe dependencies

- **Sum, Text, Math, Dice.** The compiler synthesizes integer addition. Under
  `Plugins/Verse/Verse/Source/Verse/`, see `Verse/Verse/int_util.native.verse` for ToString(int),
  `Verse/Verse/Math.native.verse` for Clamp and Sqrt,
  `Verse/Random/Random.native.verse` and `Private/Random/RandomModuleVni.cpp` for GetRandomInt,
  and `Private/Random/Random.cpp` for ThreadRandomState. The repository's Random sample uses its own generator.
- **Task, Clock.** See `Plugins/Solaris/Source/VerseNative/Verse/Concurrency/Task.native.verse`
  for Await. The book uses an older directory layout for this file.
  `Plugins/Verse/VerseSimulation/Source/VerseSimulation/Private/Simulation.cpp` normally uses world timers.
  The Sleep patch installs GSleepOverride and GGetSimulationElapsedTimeOverride during BeginFrame.
  Compare [Timers](../Samples/Timers/Timers.verse).
- **Rotation, Legacy.** Under `Plugins/Verse/`, compare
  `VerseSpatialMath/Source/VerseSpatialMath/Verse/SpatialMath/Rotation.native.verse` and
  `EpicGamesTemporary/Source/EpicGamesTemporary/Verse/Rotation_Deprecated.native.verse`.
  Each defines IdentityRotation for its own rotation type. The book groups the latter under Temporary.
- **Texture, Group, Children.** `Source/Programs/VerseCmd/VerseCmd.Target.cs` disables
  bCompileAgainstEngine. RunScript supplies a placeholder content scope.
  `Plugins/Verse/VerseEngine/Source/VerseAssets/Verse/Assets/AssetTypes.native.verse` restricts texture
  construction. Under `Plugins/EntityFramework/Source/`, see `AgentGroup/Verse/agent_group.native.verse`
  and `Entity/Verse/Entity.native.verse`. AgentGroup.Build.cs brings in EntitySimulation and VerseEngine
  in A. Entity.Build.cs depends on Engine, VerseAssets and VerseEngine. A live scene or group service
  needs a host. Whether a detached entity alone needs a world is unconfirmed.
  B also has team_collection and team_ownership_component native files absent at those paths in A.
- **Number.** Under `Plugins/Verse/VerseJSON/Source/VerseJSON/`, see `Verse/JSON.native.verse`,
  `Private/JSON/VerseJSON.cpp` and `VerseJSON.Build.cs`. Parse uses RapidJSON. SetupVerse disables
  VerseVNI here, so confirm how declarations and native bindings get registered before adding a dependency.

## Reproduction

Use two fresh copies of the same repository revision, one per build. Run from each copy's root
in PowerShell. Choose the matching version line. Setup writes local state into that copy even
when InstallDir points elsewhere. Keep the installation directory fresh for each build.

```powershell
$version = 'ue6-main-f9f48a4bf1b9'
# $version = 'ue6-main-7dc0dff55638'
$engine = Join-Path $PWD 'UnrealEngine'
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Scripts\Setup.ps1 `
    -Version $version -InstallDir $engine -Patches none -InstallExtension No -InstallBuildTools No
if ($LASTEXITCODE) { throw 'Setup failed' }
$state = Get-Content -Encoding utf8 .\VersePlayground.local.json | ConvertFrom-Json
$manifest = Get-Content -Encoding utf8 ".\Versions\$version\version.json" | ConvertFrom-Json
$head = git -C $engine rev-parse HEAD
if ($head -ne $manifest.commit -or $head -ne $state.commit) { throw 'Version mismatch' }
foreach ($patch in $manifest.patches) {
    git -C $engine apply --reverse --check "$PWD/Patches/$patch.patch"
    if ($LASTEXITCODE) { throw $patch }
}
$exe = $state.versePath
Get-Item $exe, "$engine/Engine/Intermediate/Build/Win64/verse/VNI.vproject" |
    Select-Object FullName, LastWriteTime, Length
& $exe "$PWD/Samples/HelloWorld/HelloWorld.verse"
"exit=$LASTEXITCODE"
```

Expect `Hello, World!` and exit 0. For each remaining probe, create a new folder with just
`Main.verse`. Start with this template. Insert the table's module path in the using line.
Remove that line for implicit and intrinsic probes. Replace the indented example with the
body below, preserving indentation.

```verse
using { /Verse.org/Random }

Main(Args:[]string, Env:[string]string)<suspends>:void =
    Print("begin")
    Print("{GetRandomInt(1, 6)}")
    Print("end")
```

| Probe | Body between markers | Expected if available |
|---|---|---|
| Missing | `MissingBookSymbol()` | Unknown name diagnostic, no begin |
| Sum | `Print("{2 + 5}")` | 7 |
| Text | `Print(ToString(7))` | 7 |
| Math | `Print("{Clamp(9, 1, 4)} {Sqrt(9.0)}")` | 4 then 3 numerically |
| Task | See below | 7 |
| Clock | See below | Elapsed time advances |
| Dice | `Print("{GetRandomInt(1, 6)}")` | Integer from 1 through 6 |
| Rotation | `Print("{IdentityRotation().GetAngleRadians()}")` | Numerically zero |
| Texture | `Value:?texture = false` | Reaches end without creating an asset |
| Group | `Value:?member_info_interface = false` | Reaches end without creating a group |
| Children | `Print("{entity{}.GetEntities().Length}")` | Zero children on a new detached entity |
| Number | See below | 7 |
| Legacy | `Print("{IdentityRotation().GetAngle()}")` | Numerically zero |

For Task, add this helper at file scope.

```verse
ReturnSeven()<suspends>:int =
    7
```

Use these three lines inside Main.

```verse
    Pending:task(int) = spawn{ReturnSeven()}
    Result := Pending.Await()
    Print("{Result}")
```

Clock body

```verse
    Before := GetSimulationElapsedTime()
    Sleep(0.05)
    Print("{GetSimulationElapsedTime() - Before}")
```

Number body

```verse
    if (Parsed := Parse["7"], Number := Parsed.AsInt[]):
        Print("{Number}")
    else:
        Print("parse failed")
```

### Record each stage

Use `probes/<Probe>/Main.verse` for each full example. Copy the HelloWorld sample to
`probes/Hello/Main.verse` unchanged. For each explicit import, also create two sibling folders
by appending `Import` and `Name` to the probe name. In the first, keep just the import and Main
with both markers. In the second, use that same file with the following addition. File-level
helpers go before Main and are never called. Put each expression on its own indented line.

| Name probe | Addition |
|---|---|
| Text | `Probe(N:int):string = ToString(N)` |
| Math | `Probe(N:int, X:float):void =` with `Clamp(N, 1, 4)` then `Sqrt(X)` |
| Task | `Probe(Pending:task(int))<suspends>:int = Pending.Await()` |
| Clock | `Probe()<suspends>:void =` with `Sleep(0.05)` then `GetSimulationElapsedTime()` |
| Dice | Inside Main use `Roll := GetRandomInt` |
| Rotation, Legacy | `Probe(R:rotation):void =` with `IdentityRotation()` then `R.GetAngleRadians()` or `R.GetAngle()` respectively |
| Texture, Group | Use the full optional binding inside Main. These probes only test the type. |
| Children | `Probe(E:entity):void = E.GetEntities()` |
| Number | `Probe(S:string)<suspends>:void =` with the Number body through its first Print. Replace `Parse["7"]` with `Parse[S]` and omit the else branch. |

Run both commands for each folder, starting with Hello and Missing, then import, name and
full examples in that order. Substitute the folder name for Dice.

```powershell
$folder = (Resolve-Path '.\probes\Dice').Path.Replace('\', '/')
$OutputEncoding = [Text.UTF8Encoding]::new($false)
$request = @{protocol=1; kind='check'; folder=$folder; overrides=@()} | ConvertTo-Json -Compress
$reply = $request | & $exe --ide-request
"check exit=$LASTEXITCODE"
$reply
& $exe "$folder/Main.verse"
"run exit=$LASTEXITCODE"
```

Read the `@verse-ide` JSON line, ok, severity and diagnostic numbers as in
[Setup](../Scripts/Setup.ps1) Test-VerseIdeRequest. A missing response is a protocol failure.
Use normal launch for compilation. In `Source/Programs/VerseCmd/Private/`, follow
`VerseCmd.cpp` into `Script.cpp` BuildScript (BuildAll with RequireComplete) and RunScript.
A compile diagnostic prevents execution. Missing Main is a distinct startup failure.
`EventLoop.h` FEventLoopExit distinguishes successful completion (0) from error (1).
Exit 1 alone cannot identify the stage.

Record one line per build and variant with the commit, folder, import, name, compile, begin,
value or diagnostic, end, and both exit codes. Require both markers, expected value and exit 0
for a positive call. Report the earliest confirmed failure and mark later stages unreached
with that reason. If evidence cannot separate two stages, leave them unknown.

## Editor-free options

All five import failures coincide with omitted packages. Start by checking the sparse paths,
VNI registration and public visibility. The six working examples show that the lack of a
prebuilt digest alone cannot explain the failures. A visible
declaration may still lack a linked implementation. Investigate host services only after the
call is reached. Check version gates and changed signatures before labeling an API unimplemented.
Keep unexplained failures unclassified.

| Priority | Candidate | Compatibility and maintenance | Distribution considerations |
|---|---|---|---|
| 1 | Reuse an existing module, starting with JSON | Useful for deterministic data examples. Preserve upstream semantics. Recheck registration, sparse inputs and native dependencies per version. | Fetch through the user's engine checkout. Keep binaries and generated digests local. |
| 2 | Small hook for a specific host service | A clock-like override is reproducible when semantics are narrow. Test cancellation and lifetime on updates. | Distribute only original glue and minimal patch context. Review quotation limits. |
| 3 | Standalone scene or asset host | Broadest reach, but world lifetime, content and simulation behavior may diverge. Require a concrete use case first. | Review engine and asset redistribution separately before shipping anything. |

On a version switch repeat Hello (greeting), Missing (V3506), Dice (1–6), Clock (positive
delta) and NumberImport (V3587 at UnrealEngine.com). Add GroupImport (V3587 at AgentGroup)
when its declarations change. If a blocked import succeeds, run its Name and full probes
before claiming support. For Number, require the parsed integer 7.

## API index

Snapshot reviewed 2026-12-27. The [Runtime API Reference](https://verselang.github.io/book/api/verse_runtime_api.html)
matched the [book snapshot](https://github.com/verselang/book/blob/26ccf4911f1ef5f8ec8b458c9522066ec0103483/docs/api/verse_runtime_api.html)
by Git blob ID `4fc4e7c35ab735a6c0626df661e3d91ac37a62a4`.
[bin/verse_api](https://github.com/verselang/book/blob/26ccf4911f1ef5f8ec8b458c9522066ec0103483/bin/verse_api)
extracts compiler intrinsics from PopulateCoreAPI in SemanticProgram.cpp and scans native Verse files.
The page identifies fortniteMain, UE 6.0.0. Neither its metadata nor the generator and
[build wrapper](https://github.com/verselang/book/blob/26ccf4911f1ef5f8ec8b458c9522066ec0103483/bin/build_api)
pin the engine revision. The book SHA identifies only the documentation.

- All 215 navigation targets match the headings in order. There are 26 sections (intrinsics and 25 module paths)
  and 189 groups (12 intrinsic categories and 177 source files). Nested modules appear under their parent.
- The 25 module summaries total 579 native declarations across access levels. The generator's
  moduleSummary counts native declarations per file. For the visible index, exclude nodes with
  data-access and their hidden owners. The generator leaves unresolved inherited access visible.
  This convention cannot guarantee access from a particular project.
- Of 390 definition heads, 2,091 member rows and 1,607 individual entries, 182, 509 and 698
  respectively remain visible. Of the 698, 202 are standalone (65 intrinsic), 469 repeat
  members and 27 describe inline enum values. Counting each member once gives **920 entries**
  across file groups. Reopened modules count once per occurrence. Zero means no visible entry in that group.
- Read each item under its section and linked file group. An owner precedes its members.
  Parameter types distinguish overloads. Labels omit effects, defaults and return types.
  Follow the links for full contracts. Index membership alone carries no runtime claim.
- File labels compare the book's exact source paths in the two Git trees. **same** means identical
  blobs in A and B (154), **changed** means different blobs (8), **B only** means absent in A (4),
  and **neither** means absent at that path in both (11). A path can move, as Task did.
  These labels do not compare blob contents to fortniteMain.


### Intrinsic functions (65)

**[Comparison](https://verselang.github.io/book/api/verse_runtime_api.html#comparison)** · 2

- `operator'='(t, comparable where t:subtype(comparable))`, `operator'<>'(t, comparable where t:subtype(comparable))`

**[int](https://verselang.github.io/book/api/verse_runtime_api.html#int)** · 21

- `prefix'-'(int)`, `operator'+'(int, int)`, `operator'-'(int, int)`, `operator'*'(int, int)`
- `operator'/'(int, int)`, `operator'+='(ref(int), int)`, `operator'-='(ref(int), int)`, `operator'*='(ref(int), int)`
- `Abs(int)`, `BitAnd(int, int)`, `BitOr(int, int)`, `BitXor(int, int)`
- `BitNot(int)`, `BitShiftLeft(int, int)`, `BitShiftRight(int, int)`, `operator'>'(int, int)`
- `operator'>='(int, int)`, `operator'<'(int, int)`, `operator'<='(int, int)`, `operator'*'(int, float)`
- `(int).BitsToFloat()`

**[float](https://verselang.github.io/book/api/verse_runtime_api.html#float)** · 16

- `prefix'-'(float)`, `operator'+'(float, float)`, `operator'-'(float, float)`, `operator'*'(float, float)`
- `operator'/'(float, float)`, `operator'+='(ref(float), float)`, `operator'-='(ref(float), float)`, `operator'*='(ref(float), float)`
- `operator'/='(ref(float), float)`, `Abs(float)`, `operator'*'(float, int)`, `operator'>'(float, float)`
- `operator'>='(float, float)`, `operator'<'(float, float)`, `operator'<='(float, float)`, `(float).ToBits()`

**[rational](https://verselang.github.io/book/api/verse_runtime_api.html#rational)** · 2

- `Ceil(rational)`, `Floor(rational)`

**[logic](https://verselang.github.io/book/api/verse_runtime_api.html#logic)** · 1

- `operator'?'(logic)`

**[char and char32](https://verselang.github.io/book/api/verse_runtime_api.html#char-and-char32)** · 6

- `(char).ToCodeUnit()`, `(char32).ToCodePoint()`, `(char).ToAsciiChar32()`, `(char32).ToChars()`
- `(int).ToChar()`, `(int).ToChar32()`

**[Arrays](https://verselang.github.io/book/api/verse_runtime_api.html#arrays)** · 6

- `operator'+'([]t, []t where t:type)`, `operator'+='(ref([]t), []t where t:type)`, `(:array).Length`, `operator'()'([]t, int where t:type)`
- `operator'()'(ref([]t, []u), int where t:type, type)`, `operator'()'(ref(false, []u), int where u:type)`

**[Maps](https://verselang.github.io/book/api/verse_runtime_api.html#maps)** · 3

- `operator'()'(ref([t]u, [t]v), t where t:subtype(comparable), type, type)`, `(:map).Length`, `ConcatenateMaps([t]u, [t]u where t:subtype(comparable), type)`

**[weak_map](https://verselang.github.io/book/api/verse_runtime_api.html#weak-map)** · 4

- `operator'()'(weak_map(t, u), t where t:subtype(comparable), type)`, `operator'()'(ref(weak_map(t, u), weak_map(t, v)), t where t:subtype(comparable), type, type)`, `operator'()'(ref(false, weak_map(comparable, v)), comparable where v:type)`, `weak_map(subtype(comparable), type)`

**[Optionals](https://verselang.github.io/book/api/verse_runtime_api.html#optionals)** · 1

- `operator'?'(?t where t:type)`

**[Other](https://verselang.github.io/book/api/verse_runtime_api.html#other)** · 1

- `FitsInPlayerMap(t where t:subtype(persistable))`

**[Constants](https://verselang.github.io/book/api/verse_runtime_api.html#constants)** · 2

- `Inf`, `NaN`

### /UnrealEngine.com (6)

**[Awareness](https://verselang.github.io/book/api/verse_runtime_api.html#awareness)** · neither · 1

- `Perception [module]`

**[Blackboard](https://verselang.github.io/book/api/verse_runtime_api.html#blackboard)** · neither · 1

- `AI [module]`

**[DrivingVehicleComponent](https://verselang.github.io/book/api/verse_runtime_api.html#drivingvehiclecomponent)** · same · 1

- `Vehicles [module]`

**[VehicleComponent](https://verselang.github.io/book/api/verse_runtime_api.html#vehiclecomponent)** · same · 1

- `Vehicles [module]`

**[VehicleSuspensionComponent](https://verselang.github.io/book/api/verse_runtime_api.html#vehiclesuspensioncomponent)** · same · 1

- `Vehicles [module]`

**[VehicleWheelComponent](https://verselang.github.io/book/api/verse_runtime_api.html#vehiclewheelcomponent)** · same · 1

- `Vehicles [module]`

**[GridSampleGrassComponent](https://verselang.github.io/book/api/verse_runtime_api.html#gridsamplegrasscomponent)** · B only · 0

No visible entries.

**[GridSampleGrassExclusionComponent](https://verselang.github.io/book/api/verse_runtime_api.html#gridsamplegrassexclusioncomponent)** · B only · 0

No visible entries.

### /UnrealEngine.com/Cadence (0)

**[PredictsVars](https://verselang.github.io/book/api/verse_runtime_api.html#predictsvars)** · same · 0

No visible entries.

### /UnrealEngine.com/ControlInput (11)

**[PlayerInput](https://verselang.github.io/book/api/verse_runtime_api.html#playerinput)** · same · 11

- `GetPlayerInput(player)`, `input_events`, `player_input`
- `input_events` · `ActivationTriggeredEvent`, `ActivationCanceledEvent`, `DetectionBeginEvent`, `DetectionOngoingEvent`
- `input_events` · `DetectionEndEvent`
- `player_input` · `AddInputMapping(input_mapping)`, `RemoveInputMapping(input_mapping)`, `GetInputEvents(input_action(t) where t:type)`

### /UnrealEngine.com/EntityDataLayers (0)

**[EntityDataLayers](https://verselang.github.io/book/api/verse_runtime_api.html#entitydatalayers)** · neither · 0

No visible entries.

### /UnrealEngine.com/JSON (9)

**[JSON](https://verselang.github.io/book/api/verse_runtime_api.html#json)** · same · 9

- `Parse(string)`, `value`
- `value` · `AsObject()`, `AsArray()`, `AsInt()`, `AsFloat()`
- `value` · `AsString()`, `AsBool()`, `AsNull()`

### /UnrealEngine.com/ModularTestVerse (0)

**[ModularTest](https://verselang.github.io/book/api/verse_runtime_api.html#modulartest)** · same · 0

No visible entries.

**[VerseTaskHandler](https://verselang.github.io/book/api/verse_runtime_api.html#versetaskhandler)** · same · 0

No visible entries.

### /UnrealEngine.com/Social (2)

**[Social](https://verselang.github.io/book/api/verse_runtime_api.html#social)** · same · 2

- `(player).GetLocalParty()`, `party_member_info`

### /UnrealEngine.com/Telemetry (0)

**[Telemetry](https://verselang.github.io/book/api/verse_runtime_api.html#telemetry)** · neither · 0

No visible entries.

### /UnrealEngine.com/Temporary (46)

**[Rotation_Deprecated](https://verselang.github.io/book/api/verse_runtime_api.html#rotation-deprecated)** · same · 26

- `SpatialMath [module]`, `SpatialMath.rotation`
- `SpatialMath` · `MakeRotation(vector3, float)`, `MakeRotationFromYawPitchRollDegrees(float, float, float)`, `IdentityRotation()`, `Distance(rotation, rotation)`
- `SpatialMath` · `AngularDistance(rotation, rotation)`, `(rotation).ApplyPitch(float)`, `(rotation).ApplyRoll(float)`, `(rotation).ApplyYaw(float)`
- `SpatialMath` · `(rotation).ApplyWorldRotationX(float)`, `(rotation).ApplyWorldRotationY(float)`, `(rotation).ApplyWorldRotationZ(float)`, `(rotation).RotateBy(rotation)`
- `SpatialMath` · `(rotation).UnrotateBy(rotation)`, `(rotation).GetYawPitchRollDegrees()`, `(rotation).GetAxis()`, `(rotation).GetAngle()`
- `SpatialMath` · `MakeShortestRotationBetween(rotation, rotation)`, `MakeShortestRotationBetween(vector3, vector3)`, `MakeComponentWiseDeltaRotation(rotation, rotation)`, `Slerp(rotation, rotation, float)`
- `SpatialMath` · `(rotation).RotateVector(vector3)`, `(rotation).UnrotateVector(vector3)`, `(rotation).Invert()`, `(rotation).IsFinite()`

**[SortBy](https://verselang.github.io/book/api/verse_runtime_api.html#sortby)** · same · 1

- `SortBy([]t, Less(t, t):void where t:type)`

**[SpatialMath](https://verselang.github.io/book/api/verse_runtime_api.html#spatialmath-2)** · same · 1

- `SpatialMath [module]`

**[Transform_Deprecated](https://verselang.github.io/book/api/verse_runtime_api.html#transform-deprecated)** · same · 5

- `SpatialMath [module]`, `SpatialMath.transform`
- `SpatialMath.transform` · `Scale`, `Rotation`, `Translation`

**[Vector2](https://verselang.github.io/book/api/verse_runtime_api.html#vector2)** · same · 4

- `UI [module]`, `UI.vector2`
- `UI.vector2` · `X`, `Y`

**[Vector2i](https://verselang.github.io/book/api/verse_runtime_api.html#vector2i)** · same · 4

- `UI [module]`, `UI.vector2i`
- `UI.vector2i` · `X`, `Y`

**[Vector3_Deprecated](https://verselang.github.io/book/api/verse_runtime_api.html#vector3-deprecated)** · same · 5

- `SpatialMath [module]`, `SpatialMath.vector3`
- `SpatialMath.vector3` · `X`, `Y`, `Z`

### /UnrealEngine.com/Temporary/Curves (2)

**[EditableCurve](https://verselang.github.io/book/api/verse_runtime_api.html#editablecurve)** · same · 2

- `editable_curve`
- `editable_curve` · `Evaluate(float)`

### /UnrealEngine.com/Temporary/Diagnostics (53)

**[ConsoleVariables](https://verselang.github.io/book/api/verse_runtime_api.html#consolevariables)** · same · 0

No visible entries.

**[DebugDraw](https://verselang.github.io/book/api/verse_runtime_api.html#debugdraw)** · same · 38

- `debug_draw_duration_policy`, `debug_draw_channel`, `debug_draw`
- `debug_draw_duration_policy` · `SingleFrame`, `FiniteDuration`, `Persistent`
- `debug_draw` · `Channel`, `ShowChannel()`, `HideChannel()`, `ClearChannel()`
- `debug_draw` · `Clear()`, `DrawSphere(vector3, ?float, ?color, ?int, ?float, ?debug_draw_duration_policy, ?float)`, `DrawSphere(comparable, vector3, ?float, ?color, ?int, ?float, ?debug_draw_duration_policy, ?float)`, `DrawSphere(SpatialMath.vector3, ?float, ?color, ?int, ?float, ?debug_draw_duration_policy, ?float)`
- `debug_draw` · `DrawBox(vector3, rotation, ?vector3, ?color, ?float, ?debug_draw_duration_policy, ?float)`, `DrawBox(comparable, vector3, rotation, ?vector3, ?color, ?float, ?debug_draw_duration_policy, ?float)`, `DrawBox(SpatialMath.vector3, SpatialMath.rotation, ?SpatialMath.vector3, ?color, ?float, ?debug_draw_duration_policy, ?float)`, `DrawCapsule(vector3, rotation, ?float, ?float, ?color, ?float, ?debug_draw_duration_policy, ?float)`
- `debug_draw` · `DrawCapsule(comparable, vector3, rotation, ?float, ?float, ?color, ?float, ?debug_draw_duration_policy, ?float)`, `DrawCapsule(SpatialMath.vector3, SpatialMath.rotation, ?float, ?float, ?color, ?float, ?debug_draw_duration_policy, ?float)`, `DrawCone(vector3, vector3, ?float, ?int, ?float, ?float, ?color, ?float, ?debug_draw_duration_policy, ?float)`, `DrawCone(comparable, vector3, vector3, ?float, ?int, ?float, ?float, ?color, ?float, ?debug_draw_duration_policy, ?float)`
- `debug_draw` · `DrawCone(SpatialMath.vector3, SpatialMath.vector3, ?float, ?int, ?float, ?float, ?color, ?float, ?debug_draw_duration_policy, ?float)`, `DrawCylinder(vector3, vector3, ?int, ?float, ?color, ?float, ?debug_draw_duration_policy, ?float)`, `DrawCylinder(comparable, vector3, vector3, ?int, ?float, ?color, ?float, ?debug_draw_duration_policy, ?float)`, `DrawCylinder(SpatialMath.vector3, SpatialMath.vector3, ?int, ?float, ?color, ?float, ?debug_draw_duration_policy, ?float)`
- `debug_draw` · `DrawLine(vector3, vector3, ?color, ?float, ?debug_draw_duration_policy, ?float)`, `DrawLine(comparable, vector3, vector3, ?color, ?float, ?debug_draw_duration_policy, ?float)`, `DrawLine(SpatialMath.vector3, SpatialMath.vector3, ?color, ?float, ?debug_draw_duration_policy, ?float)`, `DrawPoint(vector3, ?color, ?float, ?debug_draw_duration_policy, ?float)`
- `debug_draw` · `DrawPoint(comparable, vector3, ?color, ?float, ?debug_draw_duration_policy, ?float)`, `DrawPoint(SpatialMath.vector3, ?color, ?float, ?debug_draw_duration_policy, ?float)`, `DrawArrow(vector3, vector3, ?float, ?color, ?float, ?debug_draw_duration_policy, ?float)`, `DrawArrow(comparable, vector3, vector3, ?float, ?color, ?float, ?debug_draw_duration_policy, ?float)`
- `debug_draw` · `DrawArrow(SpatialMath.vector3, SpatialMath.vector3, ?float, ?color, ?float, ?debug_draw_duration_policy, ?float)`, `DrawText(string, vector3, ?color, ?debug_draw_duration_policy, ?float, ?float, ?logic)`, `DrawText(comparable, string, vector3, ?color, ?debug_draw_duration_policy, ?float, ?float, ?logic)`, `DrawText(string, SpatialMath.vector3, ?color, ?debug_draw_duration_policy, ?float, ?float, ?logic)`

**[Log](https://verselang.github.io/book/api/verse_runtime_api.html#log)** · same · 15

- `log_level`, `log_channel`, `log`
- `log_level` · `Debug`, `Verbose`, `Normal`, `Warning`
- `log_level` · `Error`
- `log` · `Channel`, `DefaultLevel`, `()Print(string, ?log_level)`, `()Print(comparable, string, ?log_level)`
- `log` · `()Print(diagnostic, ?log_level)`, `()Print(comparable, diagnostic, ?log_level)`, `PrintCallStack(?log_level)`

### /UnrealEngine.com/Temporary/Testing (0)

**[TestReporter](https://verselang.github.io/book/api/verse_runtime_api.html#testreporter)** · same · 0

No visible entries.

### /Verse.org (101)

**[CoreSense](https://verselang.github.io/book/api/verse_runtime_api.html#coresense)** · changed · 5

- `Perception [module]`, `Perception.sense_detection_state`
- `Perception.sense_detection_state` · `Active`, `Inactive`, `Instant`

**[Hearing](https://verselang.github.io/book/api/verse_runtime_api.html#hearing)** · changed · 18

- `Perception [module]`, `Perception.hearing_emitter_component`, `Perception.hearing_detector_component`
- `Perception.hearing_emitter_component` · `PassiveEmissionEnabled`, `PassiveEmissionLoudness`, `PassiveEmissionSoundTags`, `OnBeginSimulation()`
- `Perception.hearing_emitter_component` · `OnEndSimulation()`, `GetRepresentedEntity()`, `GetPassiveHearingData()`, `Emit(hearing_data)`
- `Perception.hearing_detector_component` · `EmitterType`, `OnSimulate()`, `OnEndSimulation()`, `OnBeginSimulation()`
- `Perception.hearing_detector_component` · `Subscribe(entity, hearing_filter)`, `OnSpatialChange(spatial_sense_emitter, sense_detection_state)`, `RemoveSubscriptionById(int)`

**[Sight](https://verselang.github.io/book/api/verse_runtime_api.html#sight)** · changed · 19

- `Perception [module]`, `Perception.sight_emitter_component`, `Perception.sight_detector_component`
- `Perception.sight_emitter_component` · `VisibilityPoints`, `PassiveEmissionEnabled`, `OnBeginSimulation()`, `OnEndSimulation()`
- `Perception.sight_emitter_component` · `GetRepresentedEntity()`, `GetSightData(vector3)`
- `Perception.sight_detector_component` · `HalfAngle`, `Range`, `HysteresisAngle`, `HysteresisRange`
- `Perception.sight_detector_component` · `NearClipRadius`, `OnBeginSimulation()`, `OnSimulate()`, `OnEndSimulation()`
- `Perception.sight_detector_component` · `Subscribe(entity, sight_filter)`, `RemoveSubscriptionById(int)`

**[SpatialSense](https://verselang.github.io/book/api/verse_runtime_api.html#spatialsense)** · same · 6

- `Perception [module]`, `Perception.spatial_sense_emitter`, `Perception.spatial_sense_detector`
- `Perception.spatial_sense_emitter` · `RegisterEmitter()`
- `Perception.spatial_sense_detector` · `EmitterType`, `RegisterDetector()`

**[Predicts](https://verselang.github.io/book/api/verse_runtime_api.html#predicts)** · same · 0

No visible entries.

**[PlayerInput](https://verselang.github.io/book/api/verse_runtime_api.html#playerinput-2)** · same · 43

- `Input [module]`, `Input.input_method`, `Input.available_input_devices`, `Input.input_events`
- `Input.input_evaluation_phase`, `Input.input_event`, `Input.logic_input_event`, `Input.float_input_event`
- `Input.vector_input_event`, `Input.player_input`, `Input.deproject_results`
- `Input` · `GetPlayerInput(player)`, `(player).ProjectWorldToViewport(vector3)`, `(player).DeprojectViewportToWorld(vector3)`
- `Input.input_method` · `KeyboardAndMouse`, `Gamepad`, `Touch`
- `Input.available_input_devices` · `Gamepad`, `Keyboard`, `Mouse`, `Touch`
- `Input.input_events` · `TriggerActivationEvent`, `CancelActivationEvent`, `BeginDetectEvent`, `DetectionOngoingEvent`
- `Input.input_events` · `EndDetectEvent`
- `Input.input_evaluation_phase` · `BeginDetect`, `DetectionOngoing`, `TriggerActivation`, `CancelActivation`
- `Input.input_evaluation_phase` · `EndDetect`
- `Input.input_event` · `Player`, `Action`, `Value`, `Phase`
- `Input.input_event` · `ElapsedSeconds`
- `Input.player_input` · `AddInputMapping(input_mapping)`, `RemoveInputMapping(input_mapping)`, `GetInputEvents(input_action(t) where t:type)`, `PreferredInputMethod`
- `Input.player_input` · `AvailableInputDevices`, `Subscribe(entity, rational)`, `AddMapping(input_mapping)`

**[ModifierStack](https://verselang.github.io/book/api/verse_runtime_api.html#modifierstack)** · same · 5

- `modifier`, `modifier_stack`
- `modifier` · `Evaluate(t)`
- `modifier_stack` · `Evaluate(t)`, `AddModifier(modifier(t))`

**[StickyEvent](https://verselang.github.io/book/api/verse_runtime_api.html#stickyevent)** · same · 5

- `sticky_event`
- `sticky_event` · `IsSignaled()`, `ClearSignal()`, `Await()`, `Signal(:t)`

**[Persona](https://verselang.github.io/book/api/verse_runtime_api.html#persona)** · neither · 0

No visible entries.

### /Verse.org/AgentGroup (35)

**[agent_group](https://verselang.github.io/book/api/verse_runtime_api.html#agent-group)** · changed · 15

- `member_info_interface`, `agent_group_interface`, `agent_group`, `add_member_error`
- `remove_member_error`
- `agent_group_interface` · `GetMemberMap()`, `AddMemberEvent`, `RemoveMemberEvent`, `MemberInfoChangeEvent`
- `agent_group` · `GetMemberMap()`, `AddMember(agent, member_info)`, `RemoveMember(agent)`, `AddMemberEvent`
- `agent_group` · `RemoveMemberEvent`, `MemberInfoChangeEvent`

**[team_collection](https://verselang.github.io/book/api/verse_runtime_api.html#team-collection)** · B only · 9

- `team_collection`, `team_collection_component`
- `team_collection` · `GetTeams()`
- `team_collection_component` · `GetTeams()`, `AddTeamEvent`, `RemoveTeamEvent`, `AddTeam(agent_group_interface(member_info_interface))`
- `team_collection_component` · `RemoveTeam(agent_group_interface(member_info_interface))`, `OnReceive(scene_event)`

**[team_ownership_component](https://verselang.github.io/book/api/verse_runtime_api.html#team-ownership-component)** · B only · 11

- `find_owning_teams_event`, `owning_team_changed_event`, `team_ownership_component`
- `find_owning_teams_event` · `OwningTeams`, `Add(agent_group_interface(member_info_interface))`
- `team_ownership_component` · `OnAddedToSceneInternal()`, `OnRemovingFromSceneInternal()`, `Teams`, `AddTeam(agent_group_interface(member_info_interface))`
- `team_ownership_component` · `RemoveTeam(agent_group_interface(member_info_interface))`, `OnReceive(scene_event)`

### /Verse.org/Assets (13)

**[PackedMesh](https://verselang.github.io/book/api/verse_runtime_api.html#packedmesh)** · neither · 0

No visible entries.

**[AssetTypes](https://verselang.github.io/book/api/verse_runtime_api.html#assettypes)** · same · 11

- `animation_sequence`, `material`, `particle_system`, `mesh`
- `sound_wave`, `texture`, `input_action`, `input_mapping`
- `material` · `OnPropertyChangedFromVerse(string)`
- `texture` · `Height`, `Width`

**[HasIcon](https://verselang.github.io/book/api/verse_runtime_api.html#hasicon)** · same · 2

- `has_icon`
- `has_icon` · `Icon`

**[PropertyInterface](https://verselang.github.io/book/api/verse_runtime_api.html#propertyinterface)** · same · 0

No visible entries.

**[ReplicatedPropertyBundle](https://verselang.github.io/book/api/verse_runtime_api.html#replicatedpropertybundle)** · same · 0

No visible entries.

### /Verse.org/Colors (23)

**[Colors](https://verselang.github.io/book/api/verse_runtime_api.html#colors)** · same · 23

- `operator'+'(color, color)`, `operator'-'(color, color)`, `operator'*'(color, color)`, `operator'*'(color, float)`
- `operator'*'(color, int)`, `operator'*'(float, color)`, `operator'*'(int, color)`, `operator'/'(color, float)`
- `operator'/'(color, int)`, `MakeColorFromSRGB(float, float, float)`, `MakeSRGBFromColor(color)`, `MakeColorFromSRGBValues(int, int, int)`
- `MakeColorFromHex(string)`, `MakeColorFromHSV(float, float, float)`, `MakeHSVFromColor(color)`, `MakeColorFromTemperature(float)`
- `color`, `color_alpha`
- `color` · `R`, `G`, `B`
- `color_alpha` · `Color`, `A`

### /Verse.org/Concurrency (2)

**[Task](https://verselang.github.io/book/api/verse_runtime_api.html#task)** · neither · 2

- `task`
- `task` · `Await()`

### /Verse.org/Native (0)

**[PropertyChangedInterface](https://verselang.github.io/book/api/verse_runtime_api.html#propertychangedinterface)** · neither · 0

No visible entries.

### /Verse.org/Random (2)

**[Random](https://verselang.github.io/book/api/verse_runtime_api.html#random)** · same · 2

- `GetRandomFloat(float, float)`, `GetRandomInt(int, int)`

### /Verse.org/SceneGraph (338)

**[TransformBridgeOffsetInterface](https://verselang.github.io/book/api/verse_runtime_api.html#transformbridgeoffsetinterface)** · same · 0

No visible entries.

**[CapsuleLightComponent](https://verselang.github.io/book/api/verse_runtime_api.html#capsulelightcomponent)** · same · 7

- `capsule_light_component`
- `capsule_light_component` · `Intensity`, `AttenuationRadius`, `SourceRadius`, `SourceLength`
- `capsule_light_component` · `GetBoundedGlobalBox()`, `GetBoundedLocalBox()`

**[CapsuleMeshComponent](https://verselang.github.io/book/api/verse_runtime_api.html#capsulemeshcomponent)** · same · 0

No visible entries.

**[CascadingStyle](https://verselang.github.io/book/api/verse_runtime_api.html#cascadingstyle)** · neither · 0

No visible entries.

**[CollisionChannel](https://verselang.github.io/book/api/verse_runtime_api.html#collisionchannel)** · same · 15

- `collision_interaction`, `collision_channel`, `collision_profile`, `CollisionChannels [module]`
- `CollisionChannels.stationary`, `CollisionChannels.dynamic`, `CollisionChannels.avatar`, `CollisionChannels.visibility`
- `CollisionChannels.camera`, `CollisionChannels.physics`
- `collision_interaction` · `Ignore`, `Overlap`, `Block`
- `collision_profile` · `Channel`, `GetChannelInteraction`

**[CollisionMaterial](https://verselang.github.io/book/api/verse_runtime_api.html#collisionmaterial)** · same · 0

No visible entries.

**[CollisionQuery](https://verselang.github.io/book/api/verse_runtime_api.html#collisionquery)** · same · 30

- `overlap_hit`, `sweep_hit`, `contact_point`, `collision_hit`
- `overlap_hit` · `SourceComponent`, `SourceVolume`, `SourceGlobalTransform`, `TargetComponent`
- `overlap_hit` · `TargetVolume`, `SourceMeshHandle`, `TargetMeshHandle`
- `sweep_hit` · `SourceComponent`, `SourceVolume`, `SourceStartGlobalTransform`, `SourceHitTranslation`
- `sweep_hit` · `TargetComponent`, `TargetVolume`, `SourceMeshHandle`, `TargetMeshHandle`
- `sweep_hit` · `SourceHitDistance`, `ContactPosition`, `ContactNormal`, `ContactFaceNormal`
- `contact_point` · `ContactPosition`, `ContactNormal`, `ContactImpulse`, `ContactDepth`
- `collision_hit` · `SourceMeshHandle`, `TargetMeshHandle`, `ContactPoints`

**[CollisionVolume](https://verselang.github.io/book/api/verse_runtime_api.html#collisionvolume)** · changed · 15

- `collision_volume`, `collision_element`, `collision_capsule`, `collision_sphere`
- `collision_point`, `collision_box`
- `collision_volume` · `Collidable`, `Queryable`, `GetLocalTransform()`, `SetLocalTransform(transform)`
- `collision_element` · `CollisionProfile`
- `collision_capsule` · `Radius`, `Length`
- `collision_sphere` · `Radius`
- `collision_box` · `Extents`

**[ComponentHandle](https://verselang.github.io/book/api/verse_runtime_api.html#componenthandle)** · same · 0

No visible entries.

**[DamageableComponent](https://verselang.github.io/book/api/verse_runtime_api.html#damageablecomponent)** · same · 0

No visible entries.

**[DecalComponent](https://verselang.github.io/book/api/verse_runtime_api.html#decalcomponent)** · same · 0

No visible entries.

**[Deformer](https://verselang.github.io/book/api/verse_runtime_api.html#deformer)** · neither · 0

No visible entries.

**[DirectionalLightComponent](https://verselang.github.io/book/api/verse_runtime_api.html#directionallightcomponent)** · same · 4

- `directional_light_component`
- `directional_light_component` · `OnAddedToSceneInternal()`, `Illuminance`, `SourceAngleDegrees`

**[HasCollision](https://verselang.github.io/book/api/verse_runtime_api.html#hascollision)** · same · 0

No visible entries.

**[HasDynamics](https://verselang.github.io/book/api/verse_runtime_api.html#hasdynamics)** · same · 0

No visible entries.

**[HasOrigin](https://verselang.github.io/book/api/verse_runtime_api.html#hasorigin)** · same · 0

No visible entries.

**[HasUEPhysicsProperties](https://verselang.github.io/book/api/verse_runtime_api.html#hasuephysicsproperties)** · same · 0

No visible entries.

**[KeyframedMovementComponent](https://verselang.github.io/book/api/verse_runtime_api.html#keyframedmovementcomponent)** · same · 59

- `KeyframedMovement [module]`, `KeyframedMovement.easing_function`, `KeyframedMovement.cubic_bezier_easing_function`, `KeyframedMovement.linear_easing_function`
- `KeyframedMovement.ease_cubic_bezier_easing_function`, `KeyframedMovement.ease_in_cubic_bezier_easing_function`, `KeyframedMovement.ease_out_cubic_bezier_easing_function`, `KeyframedMovement.ease_in_out_cubic_bezier_easing_function`
- `KeyframedMovement.keyframed_movement_playback_mode`, `KeyframedMovement.oneshot_keyframed_movement_playback_mode`, `KeyframedMovement.loop_keyframed_movement_playback_mode`, `KeyframedMovement.pingpong_keyframed_movement_playback_mode`
- `KeyframedMovement.keyframed_movement_delta`, `KeyframedMovement.keyframed_movement_component`
- `KeyframedMovement.easing_function` · `Evaluate(float)`
- `KeyframedMovement.cubic_bezier_easing_function` · `X0`, `Y0`, `X1`, `Y1`
- `KeyframedMovement.cubic_bezier_easing_function` · `Evaluate(float)`
- `KeyframedMovement.linear_easing_function` · `X0`, `Y0`, `X1`, `Y1`
- `KeyframedMovement.ease_cubic_bezier_easing_function` · `X0`, `Y0`, `X1`, `Y1`
- `KeyframedMovement.ease_in_cubic_bezier_easing_function` · `X0`, `Y0`, `X1`, `Y1`
- `KeyframedMovement.ease_out_cubic_bezier_easing_function` · `X0`, `Y0`, `X1`, `Y1`
- `KeyframedMovement.ease_in_out_cubic_bezier_easing_function` · `X0`, `Y0`, `X1`, `Y1`
- `KeyframedMovement.keyframed_movement_delta` · `Transform`, `Duration`, `()Easing`
- `KeyframedMovement.keyframed_movement_component` · `Pause()`, `Play()`, `Stop()`, `Stop(float)`
- `KeyframedMovement.keyframed_movement_component` · `StoppedEvent`, `PlayedEvent`, `PausedEvent`, `IsPlaying()`
- `KeyframedMovement.keyframed_movement_component` · `IsPaused()`, `Duration`, `FinishedEvent`, `SetKeyframes([]keyframed_movement_delta, keyframed_movement_playback_mode)`
- `KeyframedMovement.keyframed_movement_component` · `HasValidAnimation()`, `KeyframeReachedEvent`, `OnInitializedInternal()`, `OnEndSimulationInternal()`

**[LightComponent](https://verselang.github.io/book/api/verse_runtime_api.html#lightcomponent)** · same · 12

- `light_component`
- `light_component` · `OnInitializedInternal()`, `OnUninitializingInternal()`, `OnAddedToSceneInternal()`, `OnRemovingFromSceneInternal()`
- `light_component` · `CastShadows`, `ColorFilter`, `SpecularScale`, `DiffuseScale`
- `light_component` · `Enable()`, `Disable()`, `IsEnabled()`

**[MapReadyComponent](https://verselang.github.io/book/api/verse_runtime_api.html#mapreadycomponent)** · same · 0

No visible entries.

**[MeshComponent](https://verselang.github.io/book/api/verse_runtime_api.html#meshcomponent)** · same · 19

- `mesh_component`
- `mesh_component` · `OnInitializedInternal()`, `OnUninitializingInternal()`, `OnAddedToSceneInternal()`, `OnRemovingFromSceneInternal()`
- `mesh_component` · `OnBeginSimulationInternal()`, `OnEndSimulationInternal()`, `Enable()`, `Disable()`
- `mesh_component` · `IsEnabled()`, `Collidable`, `Queryable`, `Visible`
- `mesh_component` · `CanAffectNavigation`, `EntityEnteredEvent`, `EntityExitedEvent`, `OnPropertyChangedFromVerse(string)`
- `mesh_component` · `GetBoundedGlobalBox()`, `GetBoundedLocalBox()`

**[MeshPart](https://verselang.github.io/book/api/verse_runtime_api.html#meshpart)** · same · 0

No visible entries.

**[MeshPartHandle](https://verselang.github.io/book/api/verse_runtime_api.html#meshparthandle)** · same · 0

No visible entries.

**[NetworkPhysicsSettingsComponent](https://verselang.github.io/book/api/verse_runtime_api.html#networkphysicssettingscomponent)** · same · 0

No visible entries.

**[OccupancyComponent](https://verselang.github.io/book/api/verse_runtime_api.html#occupancycomponent)** · same · 10

- `occupancy_component`
- `occupancy_component` · `Enable()`, `Disable()`, `IsEnabled()`, `Occupant`
- `occupancy_component` · `Vacate()`, `Occupy(entity)`, `CanOccupy(entity)`, `OccupiedEvent`
- `occupancy_component` · `VacatedEvent`

**[ParticleSystemComponent](https://verselang.github.io/book/api/verse_runtime_api.html#particlesystemcomponent)** · same · 14

- `particle_system_component`
- `particle_system_component` · `OnInitializedInternal()`, `OnUninitializingInternal()`, `OnAddedToSceneInternal()`, `OnRemovingFromSceneInternal()`
- `particle_system_component` · `OnBeginSimulationInternal()`, `Enable()`, `Disable()`, `IsEnabled()`
- `particle_system_component` · `Enabled`, `Play()`, `Stop()`, `AutoPlay`
- `particle_system_component` · `OnPropertyChangedFromVerse(string)`

**[PhysicsComponent](https://verselang.github.io/book/api/verse_runtime_api.html#physicscomponent)** · same · 0

No visible entries.

**[PhysicsReplicationComponent](https://verselang.github.io/book/api/verse_runtime_api.html#physicsreplicationcomponent)** · same · 0

No visible entries.

**[PhysicsSceneComponent](https://verselang.github.io/book/api/verse_runtime_api.html#physicsscenecomponent)** · same · 0

No visible entries.

**[PlayerPrimitiveDataComponent](https://verselang.github.io/book/api/verse_runtime_api.html#playerprimitivedatacomponent)** · same · 0

No visible entries.

**[PossessableComponent](https://verselang.github.io/book/api/verse_runtime_api.html#possessablecomponent)** · changed · 3

- `possessable_component`
- `possessable_component` · `Agent`, `OnEndSimulation()`

**[PossessorComponent](https://verselang.github.io/book/api/verse_runtime_api.html#possessorcomponent)** · same · 0

No visible entries.

**[PresentationComponent](https://verselang.github.io/book/api/verse_runtime_api.html#presentationcomponent)** · same · 2

- `(entity).SetPresentableToPlayers(?[]player)`, `(entity).GetPresentableToPlayers()`

**[PresentationOrigin](https://verselang.github.io/book/api/verse_runtime_api.html#presentationorigin)** · same · 0

No visible entries.

**[RectLightComponent](https://verselang.github.io/book/api/verse_runtime_api.html#rectlightcomponent)** · same · 9

- `rect_light_component`
- `rect_light_component` · `Intensity`, `AttenuationRadius`, `SourceWidth`, `SourceHeight`
- `rect_light_component` · `BarnDoorAngleDegrees`, `BarnDoorLength`, `GetBoundedGlobalBox()`, `GetBoundedLocalBox()`

**[RigidBody](https://verselang.github.io/book/api/verse_runtime_api.html#rigidbody)** · same · 0

No visible entries.

**[RigidBodyComponent](https://verselang.github.io/book/api/verse_runtime_api.html#rigidbodycomponent)** · same · 0

No visible entries.

**[SoundComponent](https://verselang.github.io/book/api/verse_runtime_api.html#soundcomponent)** · same · 14

- `sound_component`
- `sound_component` · `OnInitializedInternal()`, `OnUninitializingInternal()`, `OnAddedToSceneInternal()`, `OnRemovingFromSceneInternal()`
- `sound_component` · `OnBeginSimulationInternal()`, `AutoPlay`, `Play()`, `Stop()`
- `sound_component` · `Enable()`, `Disable()`, `IsEnabled()`, `Enabled`
- `sound_component` · `OnPropertyChangedFromVerse(string)`

**[SoundComponentParameters](https://verselang.github.io/book/api/verse_runtime_api.html#soundcomponentparameters)** · same · 0

No visible entries.

**[SphereLightComponent](https://verselang.github.io/book/api/verse_runtime_api.html#spherelightcomponent)** · same · 6

- `sphere_light_component`
- `sphere_light_component` · `Intensity`, `AttenuationRadius`, `SourceRadius`, `GetBoundedGlobalBox()`
- `sphere_light_component` · `GetBoundedLocalBox()`

**[SpotLightComponent](https://verselang.github.io/book/api/verse_runtime_api.html#spotlightcomponent)** · same · 8

- `spot_light_component`
- `spot_light_component` · `Intensity`, `AttenuationRadius`, `SourceRadius`, `InnerConeAngleDegrees`
- `spot_light_component` · `OuterConeAngleDegrees`, `GetBoundedGlobalBox()`, `GetBoundedLocalBox()`

**[TextDisplayComponent](https://verselang.github.io/book/api/verse_runtime_api.html#textdisplaycomponent)** · same · 3

- `float_range`
- `float_range` · `Minimum`, `Maximum`

**[LevelEntity](https://verselang.github.io/book/api/verse_runtime_api.html#levelentity)** · same · 0

No visible entries.

**[EasingModifier](https://verselang.github.io/book/api/verse_runtime_api.html#easingmodifier)** · same · 1

- `easing_window`

**[ComponentQueryIterator](https://verselang.github.io/book/api/verse_runtime_api.html#componentqueryiterator)** · same · 0

No visible entries.

**[EntityQueryIterator](https://verselang.github.io/book/api/verse_runtime_api.html#entityqueryiterator)** · same · 0

No visible entries.

**[EntityRegistry](https://verselang.github.io/book/api/verse_runtime_api.html#entityregistry)** · same · 6

- `(entity).FindDescendantEntities(castable_subtype(entity))`, `(entity).FindDescendantEntitiesWithComponent(castable_subtype(component))`, `(entity).FindDescendantComponents(castable_subtype(component))`, `(entity).FindAncestorEntities(castable_subtype(entity))`
- `(entity).FindAncestorEntitiesWithComponent(castable_subtype(component))`, `(entity).FindAncestorComponents(castable_subtype(component))`

**[EntityRegistryComponent](https://verselang.github.io/book/api/verse_runtime_api.html#entityregistrycomponent)** · same · 0

No visible entries.

**[HasSkeletalAnimation](https://verselang.github.io/book/api/verse_runtime_api.html#hasskeletalanimation)** · same · 0

No visible entries.

**[HasUAFSharedVariables](https://verselang.github.io/book/api/verse_runtime_api.html#hasuafsharedvariables)** · same · 0

No visible entries.

**[ProxySkeletonModifier](https://verselang.github.io/book/api/verse_runtime_api.html#proxyskeletonmodifier)** · same · 0

No visible entries.

**[SkeletalAnimation](https://verselang.github.io/book/api/verse_runtime_api.html#skeletalanimation)** · same · 2

- `skeletal_animation`
- `skeletal_animation` · `Evaluate(skeleton)`

**[SkeletalAnimationRetargetMethod](https://verselang.github.io/book/api/verse_runtime_api.html#skeletalanimationretargetmethod)** · same · 0

No visible entries.

**[Skeleton](https://verselang.github.io/book/api/verse_runtime_api.html#skeleton)** · same · 1

- `skeleton`

**[StreamingComponent](https://verselang.github.io/book/api/verse_runtime_api.html#streamingcomponent)** · same · 7

- `entity_streaming_policy`, `children_streaming_policy`
- `entity_streaming_policy` · `Spatial`, `NonSpatial`, `Persistent`
- `children_streaming_policy` · `Atomic`, `Discrete`

**[StreamingFilter](https://verselang.github.io/book/api/verse_runtime_api.html#streamingfilter)** · neither · 0

No visible entries.

**[Bounded](https://verselang.github.io/book/api/verse_runtime_api.html#bounded)** · same · 0

No visible entries.

**[Component](https://verselang.github.io/book/api/verse_runtime_api.html#component)** · same · 7

- `component`
- `component` · `Entity`, `RemoveFromEntity()`, `IsInScene()`, `IsSimulating()`
- `component` · `SendDown(scene_event)`, `GetDiagnostic()`

**[ContentScopeComponent](https://verselang.github.io/book/api/verse_runtime_api.html#contentscopecomponent)** · same · 0

No visible entries.

**[Entity](https://verselang.github.io/book/api/verse_runtime_api.html#entity)** · same · 22

- `(entity).IsInScene()`, `scene_event`, `entity`
- `entity` · `GetParent()`, `RemoveFromParent()`, `AddEntities([]entity)`, `GetEntities()`
- `entity` · `GetComponent(castable_subtype(component))`, `GetComponents()`, `AddComponents([]component)`, `GetTransform()`
- `entity` · `GetDiagnostic()`, `SendUp(scene_event)`, `SendDown(scene_event)`, `AddTag(tag)`
- `entity` · `RemoveTag(tag_key)`, `RemoveAllTags(castable_subtype(tag))`, `RemoveAllTagsExcept(castable_subtype(tag))`, `RemoveAllTagsExcept([]castable_subtype(tag))`
- `entity` · `ContainsTag(castable_subtype(tag))`, `ContainsAllTags([]castable_subtype(tag))`, `ContainsAnyTag([]castable_subtype(tag))`

**[EntityFrameworkAssetTypes](https://verselang.github.io/book/api/verse_runtime_api.html#entityframeworkassettypes)** · same · 1

- `entity_prefab`

**[EntityHandle](https://verselang.github.io/book/api/verse_runtime_api.html#entityhandle)** · changed · 0

No visible entries.

**[EntityTagFunctions](https://verselang.github.io/book/api/verse_runtime_api.html#entitytagfunctions)** · same · 2

- `(entity).FindDescendantEntitiesWithTag(castable_subtype(tag))`, `(entity).FindAncestorEntitiesWithTag(castable_subtype(tag))`

**[IconComponent](https://verselang.github.io/book/api/verse_runtime_api.html#iconcomponent)** · same · 4

- `icon_component`
- `icon_component` · `Icon`, `OnBeginSimulation()`, `OnEndSimulation()`

**[Rarity](https://verselang.github.io/book/api/verse_runtime_api.html#rarity)** · same · 2

- `rarity`
- `rarity` · `Color`

**[RarityComponent](https://verselang.github.io/book/api/verse_runtime_api.html#raritycomponent)** · same · 4

- `rarity_component`
- `rarity_component` · `Rarity`, `OnBeginSimulation()`, `OnEndSimulation()`

**[ReplicationComponent](https://verselang.github.io/book/api/verse_runtime_api.html#replicationcomponent)** · same · 0

No visible entries.

**[SimulationEntity](https://verselang.github.io/book/api/verse_runtime_api.html#simulationentity)** · same · 1

- `(entity).GetSimulationEntity()`

**[StackableComponent](https://verselang.github.io/book/api/verse_runtime_api.html#stackablecomponent)** · same · 24

- `stackable_component`, `change_stack_size_result`, `change_max_stack_size_result`, `basic_stackable_component`
- `stackable_component` · `StackSize`, `MaxStackSize`, `SetStackSize(int)`, `SetMaxStackSize(?int, ?logic)`
- `stackable_component` · `Split(int)`, `CanMergeInto(entity)`, `MergeInto(entity, ??int)`, `ChangeStackSizeEvent`
- `stackable_component` · `ChangeMaxStackSizeEvent`, `OnBeginSimulation()`, `OnEndSimulation()`
- `change_stack_size_result` · `StackableComponent`, `PreviousStackSize`, `CurrentStackSize`
- `change_max_stack_size_result` · `StackableComponent`, `PreviousMaxStackSize`, `CurrentMaxStackSize`
- `basic_stackable_component` · `split_prefab_type`, `Split(int)`, `CanMergeInto(entity)`

**[TagComponent](https://verselang.github.io/book/api/verse_runtime_api.html#tagcomponent)** · same · 0

No visible entries.

**[TagQueryManagerComponent](https://verselang.github.io/book/api/verse_runtime_api.html#tagquerymanagercomponent)** · same · 0

No visible entries.

**[TickEvents](https://verselang.github.io/book/api/verse_runtime_api.html#tickevents)** · same · 3

- `tick_events`
- `tick_events` · `PrePhysics`, `PostPhysics`

**[TransformComponent](https://verselang.github.io/book/api/verse_runtime_api.html#transformcomponent)** · changed · 13

- `(entity).GetGlobalTransform()`, `(entity).GetLocalTransform()`, `(entity).GetOrigin()`, `(entity).SetGlobalTransform(transform)`
- `(entity).SetLocalTransform(transform)`, `(entity).SetOrigin(origin)`, `(entity).ResetOrigin()`, `transform_component`
- `transform_component` · `OnInitializedInternal()`, `OnUninitializingInternal()`, `GlobalTransform`, `LocalTransform`
- `transform_component` · `Origin`

**[origin](https://verselang.github.io/book/api/verse_runtime_api.html#origin)** · same · 5

- `origin`, `entity_origin`
- `origin` · `GetTransform()`
- `entity_origin` · `Entity`, `GetTransform()`

**[Execution](https://verselang.github.io/book/api/verse_runtime_api.html#execution)** · same · 3

- `execution_listenable`
- `execution_listenable` · `Await()`, `Subscribe(Callback(:float):void)`

**[TransformVerification](https://verselang.github.io/book/api/verse_runtime_api.html#transformverification)** · same · 0

No visible entries.

### /Verse.org/SceneGraph/RenderSettings (0)

**[PostFxSettingsComponent](https://verselang.github.io/book/api/verse_runtime_api.html#postfxsettingscomponent)** · same · 0

No visible entries.

**[RenderSettingsVolumeComponent](https://verselang.github.io/book/api/verse_runtime_api.html#rendersettingsvolumecomponent)** · same · 0

No visible entries.

### /Verse.org/Simulation (40)

**[agent](https://verselang.github.io/book/api/verse_runtime_api.html#agent)** · same · 1

- `agent`

**[player](https://verselang.github.io/book/api/verse_runtime_api.html#player)** · same · 2

- `player`
- `player` · `IsActive()`

**[player_primitive_data_context](https://verselang.github.io/book/api/verse_runtime_api.html#player-primitive-data-context)** · same · 0

No visible entries.

**[Session](https://verselang.github.io/book/api/verse_runtime_api.html#session)** · same · 7

- `GetSession()`, `(session).Environment()`, `session`, `session_environment`
- `session_environment` · `Edit`, `Private`, `Live`

**[Simulation](https://verselang.github.io/book/api/verse_runtime_api.html#simulation)** · same · 2

- `Sleep(float)`, `GetSimulationElapsedTime()`

**[team](https://verselang.github.io/book/api/verse_runtime_api.html#team)** · same · 1

- `team`

**[HasTags](https://verselang.github.io/book/api/verse_runtime_api.html#hastags)** · same · 1

- `has_tags`

**[ReadTags](https://verselang.github.io/book/api/verse_runtime_api.html#readtags)** · same · 5

- `AsReadOnly(read_tags)`, `read_tags`
- `read_tags` · `ContainsTag(castable_subtype(tag))`, `ContainsAllTags([]castable_subtype(tag))`, `ContainsAnyTag([]castable_subtype(tag))`

**[Tag](https://verselang.github.io/book/api/verse_runtime_api.html#tag)** · same · 1

- `tag`

**[TagContainer](https://verselang.github.io/book/api/verse_runtime_api.html#tagcontainer)** · same · 0

No visible entries.

**[TagInstanceContainer](https://verselang.github.io/book/api/verse_runtime_api.html#taginstancecontainer)** · same · 0

No visible entries.

**[TagKey](https://verselang.github.io/book/api/verse_runtime_api.html#tagkey)** · same · 1

- `tag_key`

**[TagSearchCriteria](https://verselang.github.io/book/api/verse_runtime_api.html#tagsearchcriteria)** · same · 8

- `tag_search_sort_type`, `tag_search_criteria`
- `tag_search_sort_type` · `Unsorted`, `Sorted`
- `tag_search_criteria` · `RequiredTags`, `PreferredTags`, `ExclusionTags`, `SortType`

**[TagSet](https://verselang.github.io/book/api/verse_runtime_api.html#tagset)** · same · 0

No visible entries.

**[TagTypeInfo](https://verselang.github.io/book/api/verse_runtime_api.html#tagtypeinfo)** · same · 0

No visible entries.

**[TagTypeInfoContainer](https://verselang.github.io/book/api/verse_runtime_api.html#tagtypeinfocontainer)** · same · 0

No visible entries.

**[TagView](https://verselang.github.io/book/api/verse_runtime_api.html#tagview)** · same · 4

- `tag_view`
- `tag_view` · `Has(tag)`, `HasAny([]tag)`, `HasAll([]tag)`

**[WriteTags](https://verselang.github.io/book/api/verse_runtime_api.html#writetags)** · same · 7

- `AsWriteOnly(write_tags)`, `write_tags`
- `write_tags` · `AddTag(tag)`, `RemoveTag(tag_key)`, `RemoveAllTags(castable_subtype(tag))`, `RemoveAllTagsExcept(castable_subtype(tag))`
- `write_tags` · `RemoveAllTagsExcept([]castable_subtype(tag))`

### /Verse.org/SpatialMath (25)

**[Rotation](https://verselang.github.io/book/api/verse_runtime_api.html#rotation)** · same · 17

- `MakeRotationRadians(vector3, float)`, `MakeRotationFromYawPitchRollDegrees(float, float, float)`, `MakeRotationFromEulerRadians(float, float, float)`, `IdentityRotation()`
- `Distance(rotation, rotation)`, `AngularDistanceRadians(rotation, rotation)`, `operator'*'(rotation, rotation)`, `(rotation).GetYawPitchRollDegrees()`
- `(rotation).GetEulerRadians()`, `(rotation).GetAxis()`, `(rotation).GetAngleRadians()`, `MakeShortestRotationBetween(vector3, vector3)`
- `Slerp(rotation, rotation, float)`, `operator'*'(vector3, rotation)`, `(rotation).Invert()`, `(rotation).IsFinite()`
- `rotation`

**[Transform](https://verselang.github.io/book/api/verse_runtime_api.html#transform)** · same · 4

- `transform`
- `transform` · `Translation`, `Rotation`, `Scale`

**[Vector3](https://verselang.github.io/book/api/verse_runtime_api.html#vector3)** · same · 4

- `vector3`
- `vector3` · `Left`, `Up`, `Forward`

### /Verse.org/Verse (93)

**[Print](https://verselang.github.io/book/api/verse_runtime_api.html#print)** · same · 2

- `Print(string, ?float, ?color)`, `Print(message, ?float, ?color)`

**[CanCallerAccessEpicInternal](https://verselang.github.io/book/api/verse_runtime_api.html#cancalleraccessepicinternal)** · same · 0

No visible entries.

**[Cancelable](https://verselang.github.io/book/api/verse_runtime_api.html#cancelable)** · same · 2

- `cancelable`
- `cancelable` · `Cancel()`

**[CastableFinalSuperClass](https://verselang.github.io/book/api/verse_runtime_api.html#castablefinalsuperclass)** · same · 0

No visible entries.

**[ClassVarAccessor](https://verselang.github.io/book/api/verse_runtime_api.html#classvaraccessor)** · same · 0

No visible entries.

**[ClassifiableSubset](https://verselang.github.io/book/api/verse_runtime_api.html#classifiablesubset)** · same · 5

- `MakeClassifiableSubset([]t where t:type)`, `operator'+'(classifiable_subset(t), classifiable_subset(t) where t:type)`, `(classifiable_subset(t) where t:castable_subtype(k), type).FilterByType(castable_subtype(k))`, `classifiable_subset`
- `classifiable_subset` · `GetDiagnostic()`

**[Clock](https://verselang.github.io/book/api/verse_runtime_api.html#clock)** · same · 2

- `clock`
- `clock` · `GetSeconds()`

**[Disposable](https://verselang.github.io/book/api/verse_runtime_api.html#disposable)** · same · 2

- `disposable`
- `disposable` · `Dispose()`

**[Easing](https://verselang.github.io/book/api/verse_runtime_api.html#easing)** · same · 7

- `Easing [module]`
- `Easing` · `CubicBezier(float, float, float, float)`, `Linear(float)`, `Ease(float)`, `EaseIn(float)`
- `Easing` · `EaseOut(float)`, `EaseInOut(float)`

**[Enableable](https://verselang.github.io/book/api/verse_runtime_api.html#enableable)** · same · 4

- `enableable`
- `enableable` · `Enable()`, `Disable()`, `IsEnabled()`

**[Err](https://verselang.github.io/book/api/verse_runtime_api.html#err)** · same · 1

- `Err(string)`

**[Event](https://verselang.github.io/book/api/verse_runtime_api.html#event)** · same · 4

- `event`
- `event` · `Await()`, `Signal(t)`, `Subscribe(Callback(:t):void)`

**[GetSecondsSinceEpoch](https://verselang.github.io/book/api/verse_runtime_api.html#getsecondssinceepoch)** · same · 1

- `GetSecondsSinceEpoch()`

**[Invalidatable](https://verselang.github.io/book/api/verse_runtime_api.html#invalidatable)** · same · 2

- `invalidatable`
- `invalidatable` · `IsValid()`

**[Listenable](https://verselang.github.io/book/api/verse_runtime_api.html#listenable)** · same · 1

- `listenable`

**[Localization](https://verselang.github.io/book/api/verse_runtime_api.html#localization)** · same · 4

- `Localize(message)`, `Join([]message, message)`, `locale`, `message`

**[Math](https://verselang.github.io/book/api/verse_runtime_api.html#math)** · same · 21

- `Clamp(int, int, int)`, `Sqrt(float)`, `Sin(float)`, `Cos(float)`
- `Tan(float)`, `ArcSin(float)`, `ArcCos(float)`, `ArcTan(float)`
- `ArcTan(float, float)`, `Sinh(float)`, `Cosh(float)`, `Tanh(float)`
- `ArSinh(float)`, `ArCosh(float)`, `ArTanh(float)`, `Pow(float, float)`
- `Quotient(int, int)`, `Mod(int, int)`, `Exp(float)`, `Ln(float)`
- `Lerp(float, float, float)`

**[Result](https://verselang.github.io/book/api/verse_runtime_api.html#result)** · same · 3

- `result`
- `result` · `GetSuccess()`, `GetError()`

**[Showable](https://verselang.github.io/book/api/verse_runtime_api.html#showable)** · same · 2

- `showable`
- `showable` · `Show`

**[Signalable](https://verselang.github.io/book/api/verse_runtime_api.html#signalable)** · same · 2

- `signalable`
- `signalable` · `Signal(payload)`

**[String](https://verselang.github.io/book/api/verse_runtime_api.html#string)** · same · 2

- `Join([]string, string)`, `ToString(char)`

**[Subscribable](https://verselang.github.io/book/api/verse_runtime_api.html#subscribable)** · same · 2

- `subscribable`
- `subscribable` · `Subscribe(Callback(:t):void)`

**[VersePlayable](https://verselang.github.io/book/api/verse_runtime_api.html#verseplayable)** · same · 11

- `playable`
- `playable` · `Play()`, `Pause()`, `Resume()`, `Stop()`
- `playable` · `IsPlaying`, `IsPaused`, `PlayEvent`, `PauseEvent`
- `playable` · `ResumeEvent`, `StopEvent`

**[VerseProxyListenable](https://verselang.github.io/book/api/verse_runtime_api.html#verseproxylistenable)** · same · 4

- `MakeProxyListenable(L : listenable(payload) where payload:type)`, `proxy_listenable`
- `proxy_listenable` · `Subscribe(Callback(:payload):void)`, `Await()`

**[diagnostic](https://verselang.github.io/book/api/verse_runtime_api.html#diagnostic)** · same · 3

- `ToDiagnostic(any)`, `diagnostic`
- `diagnostic` · `GetDiagnostic()`

**[float_util](https://verselang.github.io/book/api/verse_runtime_api.html#float-util)** · same · 5

- `Ceil(float)`, `Floor(float)`, `Round(float)`, `Int(float)`
- `ToString(float)`

**[int_util](https://verselang.github.io/book/api/verse_runtime_api.html#int-util)** · same · 1

- `ToString(int)`

### /Verse.org/VerseExperimental (54)

**[date_time](https://verselang.github.io/book/api/verse_runtime_api.html#date-time)** · same · 37

- `CreateDateTime(int, int, int, int, int, int, int)`, `ValidateDateTime(int, int, int, int, int, int, int)`, `DaysInMonth(int, int)`, `DaysInYear(int)`
- `ToString(date_time)`, `UtcNow()`, `GetDate(date_time)`, `GetTimeOfDay(date_time)`
- `GetYear(date_time)`, `GetMonth(date_time)`, `GetDay(date_time)`, `GetHours(date_time)`
- `GetMinutes(date_time)`, `GetSeconds(date_time)`, `GetMilliseconds(date_time)`, `GetMicroseconds(date_time)`
- `GetNanoseconds(date_time)`, `GetDayOfWeek(date_time)`, `GetMonthOfYear(date_time)`, `day_of_week`
- `month_of_year`, `date_time`, `date_parts`, `time_of_day_parts`
- `month_of_year` · `January`, `February`, `March`, `April`
- `month_of_year` · `May`, `June`, `July`, `August`
- `month_of_year` · `September`, `October`, `November`, `December`
- `date_time` · `Ticks`

**[time_span](https://verselang.github.io/book/api/verse_runtime_api.html#time-span)** · same · 17

- `CreateTimeSpan(int, int, int, int, int)`, `ToString(time_span)`, `GetDays(time_span)`, `GetHours(time_span)`
- `GetMinutes(time_span)`, `GetSeconds(time_span)`, `GetMilliseconds(time_span)`, `GetMicroseconds(time_span)`
- `GetNanoseconds(time_span)`, `GetTotalDays(time_span)`, `GetTotalHours(time_span)`, `GetTotalMinutes(time_span)`
- `GetTotalSeconds(time_span)`, `GetTotalMilliseconds(time_span)`, `GetTotalMicroseconds(time_span)`, `time_span`
- `time_span` · `Ticks`
