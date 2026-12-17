---
title: Running the .NET Compiler on the Web — Roslyn in the Browser, Blazor's WASM Interpreter, and NetWasm
category: technology
tags: [dotnet, csharp, roslyn, webassembly, wasm, blazor, netwasm, compilers]
status: complete
created: 2026-11-29
updated: 2026-11-29
sources:
  - https://learn.microsoft.com/en-us/aspnet/core/blazor/webassembly-build-tools-and-aot
  - https://learn.microsoft.com/en-us/aspnet/core/blazor/performance/webassembly-runtime-performance
  - https://learn.microsoft.com/en-us/aspnet/core/blazor/host-and-deploy/webassembly/
  - https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/overview
  - https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/
  - https://devblogs.microsoft.com/dotnet/announcing-dotnet-11/
  - https://github.com/dotnet/runtime/issues/131311
  - https://github.com/Mythetech/Apollo
  - https://github.com/thatplatypus/BlazorCodeEditor
  - https://github.com/Suchiman/Runny
  - https://github.com/nbarkhina/CSharp-In-Browser
  - https://github.com/pixeltris/webcs
  - https://github.com/pixeltris/webcs/blob/master/docs/Resources.md
  - https://github.com/dotnet/try
  - https://github.com/MichalStrehovsky/bflat
  - https://netwasm.com/
  - https://netwasm.com/blog/compiler-optimization
  - https://netwasm.com/compile-csharp-to-webassembly
  - https://playground.netwasm.com/
  - https://github.com/zion-sati/NetWasm
  - https://github.com/zion-sati/NetWasm/blob/main/LICENSE.md
  - https://github.com/zion-sati/NetWasm.Libraries
  - https://github.com/dotnet/roslyn/discussions/85871
  - https://news.ycombinator.com/item?id=49892613
  - https://infoq.com/news/2026/11/NetWasm-0-10-Faster
  - https://procoding.hr/blog/blazor-webassembly-size-startup
  - https://www.reddit.com/r/Blazor/comments/1hctq99/building_a_clientside_wasm_code_editor_for_c/
  - https://nugetz.dev/package/Microsoft.CodeAnalysis.CSharp
  - https://weblog.west-wind.com/posts/2022/Jun/07/Runtime-C-Code-Compilation-Revisited-for-Roslyn
confidence: high
---

# Running the .NET Compiler on the Web — Roslyn in the Browser, Blazor's WASM Interpreter, and NetWasm

## TL;DR

- "The .NET compiler on the web" is four different products, and only one compiles C# in the browser at shipping shape: **Roslyn itself running inside a Blazor WebAssembly app**. That pattern ships (Apollo, Blazor Code Editor, Runny, WebCS) with no server, but its output is CIL handed to the Mono **IL interpreter / Jiterpreter** — never AOT — so the host app can be neither trimmed nor AOT-compiled.
- Microsoft's own compiler-to-Wasm path, `<RunAOTCompilation>` through the `wasm-tools` workload, is **publish-time only**: Emscripten on a developer machine, nothing a page can do. AOT'd apps still carry the interpreter, because not every method can be AOT-compiled.
- The browser tax is paid before your code runs: the stock `dotnet new blazorwasm` template transfers **2.47 MB (.NET 8) / 2.50 MB (.NET 10) / 2.64 MB (.NET 11 RC2)** on first visit, over half of it `dotnet.native.wasm` plus `System.Private.CoreLib` ([procoding.hr](https://procoding.hr/blog/blazor-webassembly-size-startup)).
- The real new entrant is **NetWasm** (announced 2026-10-01): Roslyn → CIL → standalone WebAssembly with its own CoreLib, runtime and precise GC — 28,383 bytes for `Console.WriteLine(42)` as a Release/Oz WASI 0.3 component, and its playground runs the *whole pipeline* in the page. Cost: no runtime reflection, no `dynamic`, no runtime assembly loading, no managed threading, and tooling under a non-OSI community licence.

## Context

Asked for "the dotnet compiler on the web", four different things are meant, and conflating them is how projects get designed wrong:

1. **Compile on my machine, ship the result to a browser** — the normal Blazor WebAssembly story, with optional AOT.
2. **Compile C# inside the browser, at runtime** — the playground/IDE/teaching story, where the user types code and the page turns it into something runnable.
3. **Produce a small standalone `.wasm` from C#** — a deployment-target story, where C# is the source language and the browser is the host, not the compiler.
4. **Run someone else's C# on a website at all** — the online-fiddle story, trivially solvable with a server, which is why most "C# in the browser" sites do exactly that.

This file separates them, prices each, and pins the landmines: Roslyn's metadata references, Blazor's inability to AOT code generated after load, and the .NET 11 wasm regression that closes both threading escape hatches at once.

## Findings

### Shape 1 — publish-time AOT, execute in the browser

Blazor WebAssembly ships two execution modes, both decided at `dotnet publish`, never at runtime ([Microsoft Learn](https://learn.microsoft.com/en-us/aspnet/core/blazor/webassembly-build-tools-and-aot)):

- **Default**: apps run "using a .NET Intermediate Language (IL) interpreter implemented in WebAssembly with partial just-in-time (JIT) runtime support, informally referred to as the Jiterpreter". Slower than a server-side JIT; no toolchain needed.
- **`<RunAOTCompilation>true</RunAOTCompilation>`**: compiles IL to WebAssembly ahead of time. Requires the **`wasm-tools` workload**, and "The .NET WebAssembly build tools are based on Emscripten" — a host toolchain. "WebAssembly AOT compilation is only performed when the project is published", i.e. `dotnet publish -c Release`.

Two consequences decide designs:

- AOT'd apps still ship the interpreter. `WasmStripILAfterAOT` trims IL after AOT, but "Not all compiled methods can be trimmed, as some are still required by the .NET interpreter at runtime" ([runtime performance](https://learn.microsoft.com/en-us/aspnet/core/blazor/performance/webassembly-runtime-performance)).
- Runtime relinking happens whenever the workload is installed, and it "trims class instance JavaScript-invokable .NET methods unless they're protected" — a silent break for JS interop.

Hosting defaults matter too. Assemblies ship as **Webcil**, a WebAssembly-wrapped packaging format with a `.wasm` extension, default because it lets Blazor run in restrictive network environments ([host and deploy](https://learn.microsoft.com/en-us/aspnet/core/blazor/host-and-deploy/webassembly/)). That choice is precisely what makes shape 2 hard: your assemblies are no longer IL files a compiler can read.

Caching changed in .NET 10 as well: Microsoft removed Blazor's own Cache Storage layer, filenames are fingerprinted, and the app leans on HTTP caching. Against a server sending `no-store`, repeat visits went from **0.29 MB to 2.50 MB** after an 8 → 10 upgrade ([procoding.hr](https://procoding.hr/blog/blazor-webassembly-size-startup)).

### What the 2.5 MB actually is

.NET 10 first-visit transfer, same measurement ([procoding.hr](https://procoding.hr/blog/blazor-webassembly-size-startup)):

| File | Transferred | What it is |
| --- | --- | --- |
| `dotnet.native.wasm` | 954 KB | the .NET runtime compiled to WebAssembly |
| `System.Private.CoreLib.wasm` | 567 KB | core library |
| `icudt_EFIGS.dat` | 141 KB | culture data |
| `System.Text.Json.wasm` | 124 KB | JSON |
| `Microsoft.AspNetCore.Components.wasm` | 90 KB | Blazor |

"More than half of the download is the runtime and the core library, which every application needs." Rendered in 445 ms on an Intel Core Ultra 7 255H against a local server — a laptop number a phone will multiply.

Also fixed by the platform: default `EmccMaximumHeapSize` is **2,147,483,648 bytes**, which "may be too large and result in the app crashing" on mobile Safari; the documented fix is to lower it ([host and deploy](https://learn.microsoft.com/en-us/aspnet/core/blazor/host-and-deploy/webassembly/)).

### Shape 2 — Roslyn in the browser (the answer people actually want)

Running the real compiler in the page works. Shipping examples, all compiling at runtime and executing the result in the same tab:

| Project | Stack | Notes |
| --- | --- | --- |
| [Apollo](https://github.com/Mythetech/Apollo) | Blazor WASM + Monaco + Roslyn, Web Workers | console apps, minimal-API emulation, tests; self-described "alpha", .NET 9, MIT, 39 ★ |
| [Blazor Code Editor](https://github.com/thatplatypus/BlazorCodeEditor) | Blazor WASM + Roslyn, Webcil conversion | minimal public extract of Apollo's approach, MIT, 27 ★ |
| [Runny](https://github.com/Suchiman/Runny) | Blazor WASM + Roslyn | "Prototype of running roslyn in the browser via Blazor", MIT, 82 ★ |
| [CSharp-In-Browser](https://github.com/nbarkhina/CSharp-In-Browser) | Mono Wasm runtime + Roslyn | pre-Blazor lineage, MIT, 22 ★ |
| [WebCS](https://github.com/pixeltris/webcs) | Mono + Roslyn/mcs + xterm.js + Monaco | archived **2026-03-05**, read-only |

The hard part is not running Roslyn — it is **handing it metadata references**. Apollo's author [describes the sequence](https://www.reddit.com/r/Blazor/comments/1hctq99/building_a_clientside_wasm_code_editor_for_c/): `Assembly.Location` is empty in Blazor, `AppDomain.CurrentDomain.GetAssemblies()` and `GetEntryAssembly().GetReferencedAssemblies()` yield nothing usable, and `Assembly.Load` does not help, because the bundled assemblies are **Webcil `.wasm` modules**, not loadable metadata. The workaround is to reverse the Webcil wrapper — using the runtime's own structs, an approach demonstrated by [ProtoBufJsonConverter](https://github.com/protobuf-net/ProtoBufJsonConverter) — and feed the reconstructed metadata into `CSharpCompilation`.

Apollo's own constraints list is the honest cost table for this shape:

> `No AoT Support`, `No trimming`, `Requires unsafe code`, `Assemblies limited to platform browser restrictions`, `Supporting more packages would be difficult`

"No AOT" is structural, not incidental: AOT happens at publish time, and code Roslyn emits after the page loads cannot have been AOT-compiled beforehand. Roslyn also drags a multi-megabyte surface — `Microsoft.CodeAnalysis.CSharp` alone shows a 12.2 MB `.nupkg` archive ([nugetz.dev](https://nugetz.dev/package/Microsoft.CodeAnalysis.CSharp)) — on top of the 2.5 MB runtime floor. First-compile cost outside the browser is documented at roughly **2 s**, versus sub-100 ms afterwards ([west-wind.com](https://weblog.west-wind.com/posts/2022/Jun/07/Runtime-C-Code-Compilation-Revisited-for-Roslyn)); an interpreted runtime will not beat that. An in-browser figure for Blazor specifically is [unverified] — none was found.

### The .NET 11 landmine: both threading paths closed

The nastiest current detail is a recorded regression, not folklore. In [dotnet/runtime#131311](https://github.com/dotnet/runtime/issues/131311) (opened 2026-07-24, since closed with milestone "Future"), a Blazor WASM app with `<WasmEnableThreads>true</WasmEnableThreads>` fails to start on .NET 11 — Mono asserts in `mono_threads_platform_get_stack_bounds` before any managed code runs — while the identical app on .NET 10 starts with `ProcessorCount: 16`. Threads off and the app starts with `ProcessorCount: 1`, except .NET 11 made `SemaphoreSlim.Wait` throw `PlatformNotSupportedException` on single-threaded Wasm, a guard that now "breaks libraries taking uncontended blocking waits — Roslyn's workspace APIs among them".

So on .NET 11 an in-browser Roslyn product has neither a working threaded runtime nor a single-threaded runtime that accepts Roslyn's blocking waits. .NET 10 is where both exist, it is the LTS, and .NET 11 (GA at .NET Conf, 2026-11-10..13) is STS with two years of support ([announcement](https://devblogs.microsoft.com/dotnet/announcing-dotnet-11/), [release issue](https://github.com/dotnet/announcements/issues/497)). For shape 2 today, .NET 10 is the pin.

### Shape 3 — NetWasm: C# to standalone Wasm, compiled in the page

[NetWasm](https://netwasm.com/) is an independent .NET implementation — compiler, CoreLib, runtime, SDK — announced 2026-10-01 in [dotnet/roslyn#85871](https://github.com/dotnet/roslyn/discussions/85871) and on [HN](https://news.ycombinator.com/item?id=49892613). Pipeline, per its compile guide ([netwasm.com](https://netwasm.com/compile-csharp-to-webassembly)):

1. **Roslyn** handles syntax, binding, diagnostics and emits ordinary CIL.
2. Closed-world analysis from the entry points.
3. Reachable CIL → Wasm, generics specialized, only used runtime support linked.
4. Optional WASI 0.3 component packaging.

Crucially, **the browser playground is still Roslyn-on-Mono-Wasm underneath** — the author states "the playground hosts the compiler tooling using Microsoft's .NET/Wasm. The emitted applications use NetWasm's own runtime". So shape 2's runtime tax appears here too: the playground reports loading **147.1 MB of 150.3 MB** of toolchain bundles, with compiler artifacts cached in the browser for later runs ([playground](https://playground.netwasm.com/)). Regex Storm, the site's own demo, is the other tradeoff: 260 KB of Brotli-compressed Wasm, because it ships a compiled program, not a compiler.

Size claims, pins kept apart:

| Workload | Figure | Source and date |
| --- | --- | --- |
| `Console.WriteLine(42)`, Release, WASI p2 | **82.5 KB** | announcement, 2026-10-01 ([roslyn#85871](https://github.com/dotnet/roslyn/discussions/85871)) |
| `Console.WriteLine(42)`, Release/Oz, Compact GC, WASI 0.3 | **28,383 B** (11,992 B Brotli-11) | site, read 2026-11-29 ([netwasm.com](https://netwasm.com/)) |
| Same print-42 with Rust 1.100.0 size profile, WASI 0.3 | 63,528 B (19,519 B Brotli-11) | [netwasm.com](https://netwasm.com/) |
| Kotlin 2.4.0 `wasmWasi` / TinyGo 0.39.0, print-42 | 79,293 B / 93,043 B | [netwasm.com](https://netwasm.com/) |
| Retained .NET 11 RC1 Blazor AOT print-42 build | 14.58 MiB of Wasm | vendor comparison, [netwasm.com](https://netwasm.com/) |

Speed, likewise pinned and vendor-reported. Across 2,213 cases drawn from dotnet/performance plus NetWasm's own workloads, **0.10.8 at `O3` with NetWasmGC took 0.41× Mono AOT's time as a geometric mean, and 0.87× desktop .NET 11 RC3's JIT (down from 2.15 at 0.10.6)**, on Wasmtime 49.0.3 / Apple M1 Max, excluding five cases where Mono's LLVM removes the work ([InfoQ](https://infoq.com/news/2026/11/NetWasm-0-10-Faster), summarising the [compiler-optimization post](https://netwasm.com/blog/compiler-optimization)). The front page meanwhile quotes a stronger **0.28× Mono AOT / 1.51× desktop JIT** without naming the release, so trust the direction — clearly ahead of Mono AOT, converging on desktop JIT — and treat the exact ratio as version-dependent. The same post records where it still loses: desktop .NET is ~3.1× faster on vector benchmarks (Wasm caps at 128-bit SIMD), `Math.Pow` 1.4× slower than Mono AOT, `CopyBlock64` 3.3× slower.

The profile given up, from the project's own limits ([compile guide](https://netwasm.com/compile-csharp-to-webassembly)): "Runtime reflection, `dynamic`, runtime assembly loading, and managed threading are outside that profile." Package reach is measured rather than assumed — "53 of the 100 most-downloaded nuget.org packages whose best build is .NET Standard 2.x run their README quick start unchanged", and "Most of the rest stop on run-time reflection" ([README](https://github.com/zion-sati/NetWasm)). Ported Microsoft.Extensions libraries live in [NetWasm.Libraries](https://github.com/zion-sati/NetWasm.Libraries), with reduced surfaces wherever reflection, dynamic codegen, threads, file I/O or sockets are needed.

Licensing decides commercial use. NetWasm splits on a path boundary ([LICENSE.md](https://github.com/zion-sati/NetWasm/blob/main/LICENSE.md)):

| Area | License |
| --- | --- |
| Tooling (compiler, CLI, MSBuild tasks, SDK, packs, host tools) | NetWasm Community License 1.0 |
| CoreLib, runtime libraries, JS host, templates, generated code | MIT |
| NetWasmGC and CompactGC | Apache-2.0 |

The Community License is free for individuals, education, open source, and organisations "with fewer than 250 employees and less than USD 10,000,000 in annual revenue"; larger organisations buy a GitHub Sponsors tier, and **no tier permits bundling, embedding, redistribution, resale, sublicensing, OEM distribution, or hosted/cloud/API/build access** without a separate written agreement. MIT output, non-OSI compiler, and a hosted "compile your C#" service explicitly excluded.

### Shape 4 — the ones that are honest about the server

- **Try .NET** (`try.dot.net`, used by Microsoft Learn) retired **2025-12-31** after "nearly 8 years and over 1 billion code executions"; the repo was archived 2025-12-03, and its `trydotnet.js` API had been "only used internally at Microsoft" ([dotnet/try](https://github.com/dotnet/try)). The web experience was Blazor-powered — the flagship "C# in the browser" demo was shape 2, and it is gone.
- **.NET Fiddle** is the surviving mainstream fiddle, and its UI is the tell: a compiler dropdown spanning .NET 4.7.2 / Roslyn 4.8 / .NET Core 3.1 through `.NET 11rc3`, a NuGet package panel, and per-run `Compile:`/`Execute:` timings ([dotnetfiddle.net](https://dotnetfiddle.net/)). Arbitrary runtime × arbitrary package is a server. WebCS's resource list files it under "Compile / run C# in a web browser via a web server" ([Resources.md](https://github.com/pixeltris/webcs/blob/master/docs/Resources.md)).
- **bflat** is shape 3 with a different backend: Roslyn + NativeAOT fused into a cross-compiler producing small native executables and shared libraries, targeting x64/arm64 Linux, Windows, arm64 Android, and UEFI with `--stdlib:zero`. Not a browser story at all — the right comparison when the goal is "no .NET on the target", not "in the browser" ([bflat](https://github.com/MichalStrehovsky/bflat)). Native AOT itself targets a specific RID such as `linux-x64` or `win-x64`; there is no `browser-wasm` RID for it ([Native AOT](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/)).

### The options side by side

| Dimension | Roslyn in Blazor WASM | Blazor WASM + `RunAOTCompilation` | NetWasm | bflat | Server-side runner |
| --- | --- | --- | --- | --- | --- |
| Where C# is compiled | in the page | at `dotnet publish` | in the page (playground) or on the dev host | on the dev host | on a server |
| Server needed at runtime | no | no | no | no | yes |
| Runtime shipped with output | Mono + CoreLib | Mono + AOT'd code + interpreter | NetWasm's own, linked closed-world | none (native) | n/a |
| First-visit browser payload | ~2.5 MB floor + Roslyn | ~2.5 MB floor, larger after AOT | 150.3 MB toolchain (playground); 28 KB artifact | n/a | ~0 |
| Hello-world output size | n/a | 14.58 MiB wasm (vendor figure) | 28,383 B (Oz, WASI 0.3) | 1–2 MB default | n/a |
| Execute a string of C# at runtime | yes | yes, interpreted only | no | no | yes |
| Trimming / AOT of the app | neither | both, publish-time | closed-world by construction | yes, by construction | n/a |
| Runtime reflection | yes, needs untrimmed core | partly broken by AOT | no | yes unless `--no-reflection` | yes |
| Managed threading in-page | .NET 10 yes; .NET 11 broken (#131311) | same | no | n/a | n/a |
| NuGet reach | whatever ships in the app | whatever ships in the app | 53 of top-100 netstandard2.x unmodified | native-only libs | unlimited |
| Licence | MIT samples; Roslyn MIT | MIT | tooling: community licence; output: MIT | MIT binaries | varies |
| Maturity | alpha-grade samples | GA, first-party | pre-1.0, single maintainer | community, mature | GA products |

### Picking one

| If the requirement is… | Take | Because |
| --- | --- | --- |
| "Users type C#, the page runs it, no server" | Roslyn in Blazor WASM on **.NET 10** | the only shipping shape; #131311 closed the .NET 11 threaded path |
| "Ship a C# app as a web frontend" | Blazor WASM, plus AOT if CPU-bound | first-party, 2.5 MB floor, no dynamic code needed |
| "Smallest possible `.wasm` from C#" | NetWasm, or bflat when a native binary is acceptable | 28 KB vs 14 MB; both charge you reflection |
| "Fiddle-like: any runtime, any package" | a server | the matrix is the product |
| "Prove C# runs in a browser" | the NetWasm playground | the compiler itself is in the tab, 150 MB and all |

## Open Questions

- Whether #131311 (closed, milestone "Future") gets a servicing fix in a .NET 11 patch or waits for .NET 12. .NET 10 remains the safe pin until runtime release notes say otherwise. [unverified]
- No published, reproducible first-compile latency for Roslyn inside Blazor WASM on real hardware; the ~2 s figure is desktop. Worth measuring before promising "instant feedback".
- Whether NetWasm's community-licence boundary permits shipping its **tooling** to end users at all (embedding is explicitly excluded) — a legal read, not a technical one.
- NetWasm's closed-world model against `System.Text.Json` source generation: the site claims generated code "is ordinary code the compiler can see", but the package-compatibility table is vendor-run with no independent rerun.

## Related

- [Linux Virtualizers Compared — KVM, Xen, Incus, Kata, gVisor and the Rest](./linux-virtualizers-compared.md) — where Wasmtime sits as a sandbox boundary, and what "a .wasm file that runs anywhere" actually depends on.
- [Bun's AOT Compiler — bun build --compile](./bun-aot-compiler.md) — the same AOT-vs-JIT trade in another runtime: frozen types, fixed cold-start gains, throughput that is a coin flip.
- [Bun's Experimental AOT Compiler — bun compile](./bun-compile-aot-native.md) — measured AOT costs in a JS engine, a sanity check on "AOT always wins" claims.

## Changelog

- 2026-11-29 — created. External material gathered via TinyFish search and fetch; primary docs, repo READMEs and the NetWasm site read directly. NetWasm size and performance figures are vendor-reported and marked as such.
