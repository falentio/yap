---
title: Developing Roblox Games on Linux — Yes, With Three Exceptions
category: technology
tags: [roblox, luau, linux, gamedev, rojo, wine, flatpak, open-cloud]
status: complete
created: 2026-12-06
updated: 2026-12-06
sources:
  - https://en.help.roblox.com/hc/en-us/articles/203312800-Computer-Hardware-Operating-System-Requirements
  - https://create.roblox.com/docs/studio/setup
  - https://create.roblox.com/docs/studio/testing-modes
  - https://create.roblox.com/docs/cloud/guides/usage-place-publishing
  - https://devforum.roblox.com/t/an-update-on-automated-action-against-modified-clients/3640609
  - https://vinegarhq.org/
  - https://vinegarhq.org/Vinegar/Installation.html
  - https://vinegarhq.org/Sober/FAQ
  - https://sober.vinegarhq.org/
  - https://tuxblox.net/docs/
  - https://tuxblox.net/docs/getting-started/system-requirements
  - https://tuxblox.net/docs/getting-started/installing-tuxblox
  - https://tuxblox.net/docs/troubleshooting/known-issues
  - https://devforum.roblox.com/t/tuxblox-the-new-way-to-run-roblox-studio-on-linux/4981423
  - https://devforum.roblox.com/t/nov-2026-the-ultimate-guide-on-how-to-run-roblox-on-linux-studio-player/3171920
  - https://devforum.roblox.com/t/how-to-run-roblox-studio-on-linux-with-bottles/4763691
  - https://devforum.roblox.com/t/beta-open-cloud-engine-api-for-executing-luau/3172185
  - https://devforum.roblox.com/t/place-publishing-api-every-public-publish-returns-409-your-public-publish-limit-has-been-exceeded-since-2026-10-17/4950527
  - https://rojo.space/docs/v7/getting-started/installation/
  - https://lune-org.github.io/docs/
  - https://luau.org/getting-started/
  - https://github.com/Roblox/place-ci-cd-demo
confidence: high
---

# Developing Roblox Games on Linux — Yes, With Three Exceptions

## TL;DR

- **Roblox does not support Linux, and says so in one line.** Its requirements page reads "**Linux:** Roblox is not supported on Linux" ([support article](https://en.help.roblox.com/hc/en-us/articles/203312800-Computer-Hardware-Operating-System-Requirements)), and Studio's setup page lists only Windows and Mac ([Studio setup](https://create.roblox.com/docs/studio/setup)). Every Linux path below is community infrastructure, not a port.
- **The code half is genuinely native.** The official Luau CLI ships `luau-ubuntu.zip` ([Luau](https://luau.org/getting-started/), [0.748 release](https://github.com/luau-lang/luau/releases/tag/0.748)), Rojo ships "pre-built binaries for Windows, macOS, and Linux" ([Rojo](https://rojo.space/docs/v7/getting-started/installation/)), Lune ships `linux-x86_64` ([Lune](https://lune-org.github.io/docs/)), and publishing is a plain HTTPS `PATCH` ([Open Cloud](https://create.roblox.com/docs/cloud/guides/usage-place-publishing)).
- **Studio runs on Linux through Wine-flavoured launchers, with real papercuts.** Vinegar is on Flathub and is the established option ([docs](https://vinegarhq.org/Vinegar/Installation.html)); TuxBlox is newer and exists *because* of Vinegar's docking, WebView2 and black-square problems ([announcement](https://devforum.roblox.com/t/tuxblox-the-new-way-to-run-roblox-studio-on-linux/4981423)).
- **The Player is the harder half, and Wine is not the answer.** Roblox's anti-tamper blocks the Windows Player under every Wine layer ([TuxBlox known issues](https://tuxblox.net/docs/troubleshooting/known-issues)); Sober instead builds a runtime around Roblox's **Android** build ([Sober](https://sober.vinegarhq.org/)).
- **The third exception is policy, not software.** Roblox bans "running instances of the official version of Roblox modified by external tools at runtime" ([policy](https://devforum.roblox.com/t/an-update-on-automated-action-against-modified-clients/3640609)). Sober's design sidesteps that definition, and Roblox says it does not "intentionally seek to break" Linux — but neither is a guarantee.

## Context

Question asked: *can I develop a Roblox game on Linux?* The answer depends on which activity, so this file splits it four ways — **write code**, **edit the place in Studio**, **run the game**, **publish and test** — and answers each for late 2026.

This area moves fast and the moving parts are dated: Roblox's modified-client enforcement landed in May 2025, Sober stopped developing its ARM64 port in September 2026, and TuxBlox appeared in late 2026. Every volatile claim below carries its own source.

## Findings

### The support status, in Roblox's own words

| Surface | Roblox's statement | Source |
|---|---|---|
| Roblox Player | "Linux: Roblox is not supported on Linux." | [support article](https://en.help.roblox.com/hc/en-us/articles/203312800-Computer-Hardware-Operating-System-Requirements) |
| Roblox Studio | "available on Windows and Mac"; minimum Windows 10 / macOS 10.14 | [Studio setup](https://create.roblox.com/docs/studio/setup) |
| Intent to break Linux | "we never intentionally seek to break it … we can't guarantee that third-party software will work or continue to work" | [modified-client policy](https://devforum.roblox.com/t/an-update-on-automated-action-against-modified-clients/3640609) |
| Runtime modification | modified binaries *and* runtime-modified official binaries are prohibited, up to account termination | [same policy](https://devforum.roblox.com/t/an-update-on-automated-action-against-modified-clients/3640609) |

The last two rows are the actual constraint, and they are narrower than the tooling list makes them look. The policy defines the offence as "custom versions of the Roblox application binary … or running instances of the official version of Roblox modified by external tools at runtime" ([policy](https://devforum.roblox.com/t/an-update-on-automated-action-against-modified-clients/3640609)). Sober answers that by not patching a Roblox binary at all: it "crafts a specialized runtime for the Android version of Roblox" ([Sober FAQ](https://vinegarhq.org/Sober/FAQ)), and its FAQ answers "will I get banned?" with "No. Very rarely will you get moderated for ordinary use of Sober" ([same](https://vinegarhq.org/Sober/FAQ)). That is the project's claim; the policy text is the authoritative side.

### Running the Player on Linux

None of these is a Roblox port; they differ in *which* Roblox build they host.

| | Sober | MockTail | Cordial | Waydroid |
|---|---|---|---|---|
| Mechanism | specialised runtime around Roblox's Android build | native C++ client | native client, no emulator | full Android container running the APK |
| Open source | no — closed to reduce abuse risk | yes | yes | yes |
| Distribution | Flathub only, by policy | Flathub | open-source project (no one-click claim in the cited guide) | distro package plus an Android image |
| Distinct win | maturity and performance at or above the Windows client | voice chat, controller input, audio device selection | plugin system, separate profiles for several accounts | a whole Android environment |
| Distinct cost | closed source, may be discontinued at any time | no plugin system | younger; known startup freeze on some launches | heaviest, most moving parts |

Sources: [Sober](https://sober.vinegarhq.org/), [Sober FAQ](https://vinegarhq.org/Sober/FAQ), [Nov 2026 guide](https://devforum.roblox.com/t/nov-2026-the-ultimate-guide-on-how-to-run-roblox-on-linux-studio-player/3171920).

Why Wine is absent from that table: Roblox's anti-tamper "blocks Roblox Player from starting under every Wine based compatibility layer, TuxBlox included", and TuxBlox says outright this is "not a bug … that a setting or a driver update will fix" ([known issues](https://tuxblox.net/docs/troubleshooting/known-issues)). Wine answers **Studio**; an Android-derived runtime answers **Player**.

Two hardware limits matter before you buy anything:

- **x86-64 only.** Sober's ARM64 port stopped being developed in September 2026 ([Sober FAQ](https://vinegarhq.org/Sober/FAQ)); TuxBlox calls ARM64 "planned, but it is not in a release and there is no date" ([requirements](https://tuxblox.net/docs/getting-started/system-requirements)).
- **SSE4.1/4.2 plus Vulkan**, with an automatic OpenGL fallback, for Sober ([Sober FAQ](https://vinegarhq.org/Sober/FAQ)); "anything with a working Vulkan driver" for TuxBlox ([requirements](https://tuxblox.net/docs/getting-started/system-requirements)).

### Running Studio on Linux

| | Vinegar | TuxBlox | Bottles / Wine | Windows VM or dual boot |
|---|---|---|---|---|
| What it hosts | unmodified Windows Studio | unmodified Windows Studio on its own Proton/Wine 11 fork | Windows Studio in a managed Wine prefix | Windows itself |
| Distribution | Flathub, AUR, Gentoo overlay, Alpine, Nixpkgs | own installer into `~/.tuxblox` | Flatpak | — |
| Panel docking | reported broken; virtual desktop is the workaround | works | "very finicky and does not work" | native |
| WebView2 panels | reported blank or broken | routed to Linux-side WebKitGTK | toolbox can black out | native |
| Memory, one reporter, same place | ~5.6 GiB | ~3.0 GiB | — | — |
| Support posture | open source; distro packages not supported by the maintainer | GPLv3, tuned for Roblox | open source | a licence and a reboot |

Sources: [Vinegar install](https://vinegarhq.org/Vinegar/Installation.html), [TuxBlox announcement](https://devforum.roblox.com/t/tuxblox-the-new-way-to-run-roblox-studio-on-linux/4981423), [Bottles guide](https://devforum.roblox.com/t/how-to-run-roblox-studio-on-linux-with-bottles/4763691), [Nov 2026 guide](https://devforum.roblox.com/t/nov-2026-the-ultimate-guide-on-how-to-run-roblox-on-linux-studio-player/3171920). The memory figures are one developer's measurement on one place, presented side by side in the TuxBlox announcement — direction, not benchmark. Fair witness on the Bottles column: that guide's author later added that their Vinegar issues cleared up and they stopped using Bottles ([Bottles guide](https://devforum.roblox.com/t/how-to-run-roblox-studio-on-linux-with-bottles/4763691)), so read these columns as a dated snapshot of each setup's bad days.

Vinegar's requirements describe the state of the art honestly: it will start on "Linux kernel >=2.6.22" and "OpenGL 4.4", but *recommends* "kernel >=6.14 (NTSync support)" and "Vulkan 1.4" ([Vinegar install](https://vinegarhq.org/Vinegar/Installation.html)). TuxBlox is blunter — "Roblox will not start correctly below Linux 6.7", because it needs a way to ask the kernel which memory pages a program has written to, and on older kernels that gets worked out "the slow way instead, which Roblox's own protection notices and stops for" ([requirements](https://tuxblox.net/docs/getting-started/system-requirements)).

### The code path is genuinely native

This is the half with no asterisk. Everything a Rojo-managed project needs is built for Linux:

| Tool | Linux build | Installed by | Job |
|---|---|---|---|
| `luau` / `luau-analyze` | yes — `luau-ubuntu.zip` in every release | release download | run and type-check/lint Luau |
| Rojo | yes — pre-built binaries for Windows, macOS, Linux | Rokit, GitHub release, `cargo install rojo` | sync and build `.rbxlx`/`.rbxl` |
| Lune | yes — `lune-<ver>-linux-x86_64.zip` | release asset | standalone Luau runtime for tooling |
| Selene, StyLua, luau-lsp | yes | each project's release | lint, format, editor intellisense |
| roblox-ts | yes (Node) | npm | TypeScript that compiles to Luau |

Sources: [Luau](https://luau.org/getting-started/), [Luau 0.748 release](https://github.com/luau-lang/luau/releases/tag/0.748), [Rojo](https://rojo.space/docs/v7/getting-started/installation/), [Lune](https://lune-org.github.io/docs/), [CI/CD demo](https://github.com/Roblox/place-ci-cd-demo).

Lune is the piece people miss. It is a standalone Luau runtime with filesystem, networking, stdio, "a 1-to-1 task scheduler port", and a standard library for reading and writing Roblox place and model files ([Lune docs](https://lune-org.github.io/docs/)). It also states its non-goal plainly: "Running full Roblox games outside of Roblox" ([same](https://lune-org.github.io/docs/)). It builds and manipulates places; it does not replace the engine.

### Publishing and testing without Studio

Two Open Cloud surfaces make a Linux-only pipeline possible.

1. **Place publishing.** `PATCH https://apis.roblox.com/assets/v1/assets/{placeId}` with an `x-api-key`, the place file in `fileContent`, and `published: true` in the form's `request` field, then poll the returned Operation ID until `done` is true ([place publishing guide](https://create.roblox.com/docs/cloud/guides/usage-place-publishing)). The docs frame the use case as a GitHub Action pushing a binary place "after successful integration testing" ([same](https://create.roblox.com/docs/cloud/guides/usage-place-publishing)). Two documented limits: HTTPS only, and publishing does *not* update `EditableImage`, `EditableMesh`, `PartOperation`, `SurfaceAppearance` or `BaseWrap` instances — those must be published from Studio ([same](https://create.roblox.com/docs/cloud/guides/usage-place-publishing)).
2. **Headless Luau execution.** The Open Cloud Engine API "headlessly run[s] Luau scripts in a Roblox place, within the Roblox engine", returning return values and logs. It is a **beta**, and the changes it makes to the place "do not save" ([announcement](https://devforum.roblox.com/t/beta-open-cloud-engine-api-for-executing-luau/3172185)). Roblox's reference project wires Selene + StyLua + `rojo build` + upload + Luau test execution into GitHub Actions ([place-ci-cd-demo](https://github.com/Roblox/place-ci-cd-demo)).

That reference project carries three warnings worth repeating: it "has not been battle tested", it assumes a **fully managed** Rojo workflow, and the Luau Execution API allows **two concurrent requests per universe** ([place-ci-cd-demo](https://github.com/Roblox/place-ci-cd-demo)). It was archived in September 2024, so treat it as a design sketch, not a maintained pipeline.

**Open bug, as of 2026-12-06.** A dev-forum report claims every publish to a *public* game through the Place Publishing API returns `409 — "Your public publish limit has been exceeded"` since 2026-10-17, while private test games keep publishing with the same key and the response's own headers show 29 of 30 requests remaining ([bug report](https://devforum.roblox.com/t/place-publishing-api-every-public-publish-returns-409-your-public-publish-limit-has-been-exceeded-since-2026-10-17/4950527)). No resolution was visible on 2026-12-06; test your own account before depending on CI publishing. [unverified beyond the reporter]

### What still wants Windows

- **Local multiplayer playtests.** Studio's Server & Clients mode simulates up to eight clients from one session ([testing modes](https://create.roblox.com/docs/studio/testing-modes)). On Linux that mode runs inside a Wine-hosted Studio, and developers report it being slow and flaky even on Windows ([example thread](https://devforum.roblox.com/t/serverclients-multiplayer-test-with-2-players-wonkyunreliable-with-output-errors-and-missing-gui-for-player2/3841502)).
- **Plugins that shell out to Windows binaries**, or integrations that expect native WebView2 or Studio's MCP server. TuxBlox listing "Studio's MCP server works" as a feature ([announcement](https://devforum.roblox.com/t/tuxblox-the-new-way-to-run-roblox-studio-on-linux/4981423)) reads as a differentiator, i.e. it did not always.
- **True two-machine multiplayer testing.** The honest substitute is to publish to a private test place via Open Cloud and join it with a Linux Player client — accepting Sober's rule that it does not support multiple instances, because Roblox treats that practice as malicious ([Sober FAQ](https://vinegarhq.org/Sober/FAQ)).

### A native-first setup

1. **Toolchain.** `rokit add rojo-rbx/rojo`, then Selene and StyLua from their release binaries; unzip `luau-ubuntu.zip` from the official Luau release, and `lune-<ver>-linux-x86_64.zip` for tooling scripts ([Rojo](https://rojo.space/docs/v7/getting-started/installation/), [Luau](https://luau.org/getting-started/), [Lune](https://lune-org.github.io/docs/)).
2. **Studio, when you need to see it.** `flatpak install flathub org.vinegarhq.Vinegar` on a kernel you know the version of; or `curl -sSLf https://tuxblox.net/install.sh | bash` when docking and WebView2 panels matter ([Vinegar install](https://vinegarhq.org/Vinegar/Installation.html), [TuxBlox install](https://tuxblox.net/docs/getting-started/installing-tuxblox)).
3. **Player, when you need to feel it.** `flatpak install flathub org.vinegarhq.Sober` ([Sober](https://sober.vinegarhq.org/)).
4. **Publish from the terminal.** API key with the `universe:publish` operation on that universe, then the form upload, then poll the Operation ([place publishing guide](https://create.roblox.com/docs/cloud/guides/usage-place-publishing)).
5. **Test in CI, not in Studio.** A Luau Execution session keyed `luau-execution-sessions:write`, running your test script against a dedicated test place ([announcement](https://devforum.roblox.com/t/beta-open-cloud-engine-api-for-executing-luau/3172185)).

```mermaid
flowchart LR
  subgraph native["native on Linux"]
    code["Luau / roblox-ts sources"] --> lint["Selene + StyLua + luau-analyze"]
    lint --> build["rojo build -> .rbxl"]
    build --> cloud["Open Cloud: publish + headless Luau tests"]
  end
  subgraph compat["borrowed on Linux"]
    studio["Studio under Wine (Vinegar / TuxBlox)"]
    player["Player: Sober / MockTail / Cordial"]
  end
  code -->|"rojo serve"| studio
  cloud <--> player
  player --> studio
```

## Open Questions

- Does the public-publish `409` reproduce outside the one reporting account? Its evidence is a single account whose private publishes still succeed ([bug report](https://devforum.roblox.com/t/place-publishing-api-every-public-publish-returns-409-your-public-publish-limit-has-been-exceeded-since-2026-10-17/4950527)).
- Do the Vinegar and TuxBlox docking fixes survive Studio's weekly self-updates, or re-break on each release? Neither project documents a compatibility contract.
- Is there any sanctioned path for Linux ARM (handhelds, Asahi) now that Sober dropped ARM64 ([Sober FAQ](https://vinegarhq.org/Sober/FAQ))?
- Does the "we never intentionally seek to break it" position outlast the next client release, or does anti-tamper eventually catch these runtimes ([policy](https://devforum.roblox.com/t/an-update-on-automated-action-against-modified-clients/3640609))?

## Related

- [Roblox Game Development Onboarding — What Transfers From Web Work, What Doesn't, and How to Ship](./roblox-game-development-onboarding.md) — the beginner mental model: instances and places, script locations, the client-server boundary, data stores, and the Rojo toolchain
- [Does a Roblox Creator Get Paid When Their Game Is Played?](../product/roblox-creator-payout-on-plays.md) — the economics half of "is this worth it"
- [Technology index](./README.md) — category index

## Changelog

- 2026-12-06 — created.
