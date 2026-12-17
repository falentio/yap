---
title: Roblox Game Development Onboarding — What Transfers From Web Work, What Doesn't, and How to Ship
category: technology
tags: [roblox, luau, gamedev, roblox-studio, rojo, roblox-ts, client-server, datastore, remote-events]
status: complete
created: 2026-12-07
updated: 2026-12-07
sources:
  - https://create.roblox.com/docs/projects/client-server
  - https://create.roblox.com/docs/projects/data-model
  - https://create.roblox.com/docs/scripting/locations
  - https://create.roblox.com/docs/scripting/scripts
  - https://create.roblox.com/docs/scripting/module
  - https://create.roblox.com/docs/scripting/events/remote
  - https://create.roblox.com/docs/reference/engine/classes/RemoteEvent
  - https://create.roblox.com/docs/scripting/security/client-server-boundary
  - https://create.roblox.com/docs/projects/server-authority
  - https://create.roblox.com/docs/cloud-services/data-stores
  - https://create.roblox.com/docs/cloud-services/data-stores/error-codes-and-limits
  - https://create.roblox.com/docs/cloud-services/memory-stores
  - https://create.roblox.com/docs/cloud-services/cross-server-messaging
  - https://create.roblox.com/docs/reference/engine/classes/HttpService
  - https://create.roblox.com/docs/projects/external-tools
  - https://create.roblox.com/docs/projects/file-based-workflows
  - https://create.roblox.com/docs/projects/rojo
  - https://create.roblox.com/docs/studio/mcp
  - https://create.roblox.com/docs/studio/testing-modes
  - https://create.roblox.com/docs/studio/setup
  - https://create.roblox.com/docs/ui
  - https://create.roblox.com/docs/luau/tables
  - https://create.roblox.com/docs/reference/engine/libraries/task
  - https://create.roblox.com/docs/reference/engine/classes/ModuleScript
  - https://create.roblox.com/docs/production/monetization
  - https://create.roblox.com/docs/production/monetization/passes
  - https://create.roblox.com/docs/production/monetization/developer-products
  - https://create.roblox.com/docs/production/publishing/publish-experiences-and-places
  - https://create.roblox.com/docs/production/game-design/monetization-foundations
  - https://luau.org/getting-started/
  - https://luau.org/syntax
  - https://luau.org/typecheck
  - https://luau.org/performance
  - https://rojo.space/docs/v7/
  - https://rojo.space/docs/v7/project-format/
  - https://rojo.space/docs/v7/sync-details/
  - https://rojo.space/docs/v7/getting-started/installation/
  - https://roblox-ts.com/docs/
  - https://roblox-ts.com/docs/usage/
  - https://flamework.fireboltofdeath.dev/docs/introduction/
  - https://github.com/MadStudioRoblox/ProfileStore
  - https://devforum.roblox.com/t/datastoreservice-vs-profileservice-which-should-you-use-for-your-game/3582901
  - https://devforum.roblox.com/t/profilestore-save-your-player-data-easy-datastore-module/3190543
confidence: high
---

# Roblox Game Development Onboarding

Written for a fullstack developer who ships web applications and is new to Roblox. It assumes you know HTTP, a component tree, a bundler and TypeScript, and spends its words on the places those instincts are wrong.

## TL;DR

- **Roblox is a platform you deploy into, not an engine you ship.** Your place runs on Roblox's servers, always on the latest engine version, and "publish" is the deploy ([Studio setup](https://create.roblox.com/docs/studio/setup)).
- **Everything is one mutable tree of Instances, replicated server → client.** The architecture is the one you already know — authoritative backend, thin client — with one extra rule: anything that reaches the client is public, permanently ([client-server runtime](https://create.roblox.com/docs/projects/client-server)).
- **The hard part is the boundary, not the language.** `RemoteEvent` is your IPC, it is unauthenticated by construction, and every message needs context, type and value validation on the server ([securing the boundary](https://create.roblox.com/docs/scripting/security/client-server-boundary)).
- **You can keep your toolchain.** Rojo maps files to instances so you get git, Rokit pins tool versions like `nvm`, Wally is `npm` for Luau, and roblox-ts compiles TypeScript to Luau — at the cost of debugging the compiled output ([third-party tools](https://create.roblox.com/docs/projects/external-tools), [roblox-ts](https://roblox-ts.com/docs/)).
- **Persistence is a key-value store with per-key throughput limits and no multi-key transaction.** Session locking is the mechanism that stops duping, and `DataStoreService` does not do it for you ([data stores](https://create.roblox.com/docs/cloud-services/data-stores), [ProfileStore](https://github.com/MadStudioRoblox/ProfileStore)).

## Context

Question asked: *get me up to speed on Roblox game development as a beginner, from a fullstack developer's background.* Answers recorded 2026-12-07 against the live Creator Hub docs.

The Linux half and the economics half are separate files. This one is the mental model plus the minimum toolchain that produces a working multiplayer game with saved data and one purchase.

## Findings

### The shape of a game

Four nouns do the work, and conflating them causes most early confusion.

| Noun | What it is | Web analogue |
|---|---|---|
| **Experience** (a.k.a. *game*, *universe*) | The product on Roblox: listing, passes, data stores, leaderboards | a deployed app plus its account |
| **Place** | One data model — terrain, parts, UI, scripts | a route or a scene; a game can hold many |
| **Data model** | The tree of every Instance in that place | the component tree, if components had identity and network state |
| **Instance** | A node: `Part`, `Script`, `TextLabel`, `RemoteEvent` | a DOM node, but server-replicated |

A new game opens one *start place*; extra places exist for separate areas you teleport between ([publish games](https://create.roblox.com/docs/production/publishing/publish-experiences-and-places)). Every place is a data model holding both the 3D world and the scripts that control it ([data model](https://create.roblox.com/docs/projects/data-model)).

The runtime story is short: Roblox copies your edit-time data model, runs it on a server as the *runtime* data model, and gives every connected client a copy. Replication keeps the copies in sync — data model, physics, chat ([client-server runtime](https://create.roblox.com/docs/projects/client-server)). With `Workspace.StreamingEnabled` the server initially sends only the parts nearest each client.

Budget the network early: Roblox's own doc puts typical player latency at **100–300 ms**, and Studio playtests default to zero, so turn Network Simulation on (outbound and inbound 50–150 ms) before concluding anything about responsiveness ([client-server runtime](https://create.roblox.com/docs/projects/client-server)).

```mermaid
flowchart LR
  subgraph srv["Roblox server — authority for one running copy of your place"]
    logic["Server scripts<br/>state, physics, saving"]
    ds[("DataStore<br/>durable, per experience")]
    ms[("MemoryStore<br/>ephemeral, all servers")]
  end
  subgraph cli["each connected client"]
    ui["LocalScripts<br/>input, camera, UI"]
    mirror["its own copy of the data model"]
  end
  logic -- "replication of Instances and properties" --> mirror
  ui -- "RemoteEvent / RemoteFunction" --> logic
  logic -- "RemoteEvent / RemoteFunction" --> ui
  logic <--> ds
  logic <--> ms
```

### Where code runs, and why location is the first thing you get wrong

Roblox's scripting docs open by naming *location* plus `Script.RunContext` as the fundamental adaptation problem: the same code behaves differently by container ([script types and locations](https://create.roblox.com/docs/scripting/locations)).

| | Script (RunContext = Legacy/Server) | Script (RunContext = Client) | LocalScript | ModuleScript |
|---|---|---|---|---|
| **Runs on** | server only | client only | client only | whichever side `require`s it |
| **Legal containers** | `ServerScriptService`, `Workspace` | `ReplicatedStorage`, `StarterPlayerScripts`, `StarterCharacterScripts` | `StarterPlayerScripts`, `StarterCharacterScripts`, `StarterGui`, `StarterPack`, `ReplicatedFirst` | anywhere |
| **Runs when** | place starts | client joins | parent container is cloned to the player | first `require` |
| **Use for** | the one server entry point | the one client entry point | legacy; avoid | almost everything |

The recommendation, in the docs' own shape: **one** server `Script` in `ServerScriptService`, **one** client `Script` with `RunContext = Client` in `ReplicatedStorage`, and everything else as `ModuleScript`s exposing a `start()` the entry point calls in order ([script types and locations](https://create.roblox.com/docs/scripting/locations)). The reason is debuggability: code in `StarterPlayerScripts` is *cloned* into `Players.<name>.PlayerScripts` at runtime, so stack traces point at a copy that doesn't exist in your Explorer.

Two facts that bite:

- `LocalScript`s do **not** run from `ReplicatedStorage`; a `Script` with `RunContext = Client` does ([same](https://create.roblox.com/docs/scripting/locations)).
- `ReplicatedStorage` replicates to every client. The docs call it a poor home for server-side scripts; the sharper framing is that **anything you put there is published to players — your source, your price table, your drop rates**.

A `ModuleScript` runs once and returns one item. Every later `require` of it gets the same reference, so a table it returns is shared state, not a copy ([ModuleScript](https://create.roblox.com/docs/reference/engine/classes/ModuleScript), [reuse code](https://create.roblox.com/docs/scripting/module)):

```lua
--!strict
-- src/server/ShopService.lua  ->  a ModuleScript
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local BuyItem = ReplicatedStorage:WaitForChild("Remotes"):WaitForChild("BuyItem") :: RemoteEvent
local PRICES: { [string]: number } = { sword = 100, shield = 250 }

local ShopService = {}

-- the annotation documents; it does not protect. A hostile client sends anything.
local function onBuyItem(player: Player, itemId: any)
	if typeof(itemId) ~= "string" then
		return
	end
	local price = PRICES[itemId]
	if not price then
		return
	end
	-- server reads the player's own balance, checks it covers the price, debits, grants
end

function ShopService.start()
	BuyItem.OnServerEvent:Connect(onBuyItem)
end

return ShopService
```

### Luau from a TypeScript seat

Luau is Lua 5.1 plus a gradual type system, string interpolation, generalized iteration, `continue`, compound assignment, const bindings and if-expressions ([Luau syntax](https://luau.org/syntax)). Every valid Lua 5.1 program is valid Luau; the reverse is not ([scripting](https://create.roblox.com/docs/scripting/scripts)).

| Dimension | You write today (TypeScript) | You write here (Luau) |
|---|---|---|
| Binding | `const x = 1` | `local x = 1` (`const` exists now, binding-only) |
| Type annotation | `x: number` | `x: number` — same colon |
| Union / optional | `T \| undefined`, `T?` | `T \| nil`, `T?` — same `?` shorthand |
| Cast | `as T` | `:: T` |
| Generic | `fn<T>(x: T)` | `fn<T>(x: T)`; call site `fn<<string>>(x)` |
| Object type | `interface` / `type` | `type X = { name: string }`; `export type` to share across modules |
| Collection | `Array`, `Map`, `Set`, plain objects | one thing, the table — array part, hash part, both |
| Index base | 0 | **1** |
| Numbers | `number` plus `bigint` | one 64-bit float; integers exact to 2^53 |
| Async | `async`/`await`, promises | functions *yield*; `task.wait`, `task.spawn`, `task.delay`, coroutines |
| Errors | `try`/`catch`, `throw` | no try; `pcall(fn)` returns `ok, err` |
| Modules | ESM `import`/`export` | `require(instance)`, one return value |
| Classes | `class` | metatables, or the OOP idiom the docs teach |

Sources: [Luau syntax](https://luau.org/syntax), [tables](https://create.roblox.com/docs/luau/tables), [task library](https://create.roblox.com/docs/reference/engine/libraries/task).

Five habits to change:

1. **Types are opt-in per file and off by default.** `--!nocheck`, `--!nonstrict` (the default), `--!strict`. Non-strict only reports what it can *prove* will throw; strict tracks types across statements ([Luau types](https://luau.org/typecheck)). Put `--!strict` at the top of every file from day one, the way you would in a new `tsconfig`.
2. **The type system is structural** — the one place Luau matches TS rather than diverging, chosen because Lua tables are structural ([Luau types](https://luau.org/typecheck)).
3. **Tables are references.** `local b = a` aliases; `table.clone` shallow-copies; `table.freeze` is your `Object.freeze` ([tables](https://create.roblox.com/docs/luau/tables)).
4. **Yielding is the async primitive, and it is viral differently.** `RemoteEvent:FireServer` does not yield; `RemoteFunction:InvokeServer` yields until a reply arrives. There is no scheduler to await — you `Connect` callbacks and `task.spawn` work.
5. **Performance is not your first problem.** Luau is interpreter-first by design, with a JIT only on x64/arm64 platforms and only for selected code, so wins are algorithmic, not micro ([how we make Luau fast](https://luau.org/performance)).

### The client-server boundary *is* the job

The multiplayer surface is three instance types ([remote events and callbacks](https://create.roblox.com/docs/scripting/events/remote)):

| | RemoteEvent | UnreliableRemoteEvent | RemoteFunction |
|---|---|---|---|
| **Direction** | any → any, fire and forget | any → any | call → reply |
| **Delivery** | retransmitted until arrival | may be dropped silently | retransmitted |
| **Ordering** | total order per connection per direction | none | not guaranteed relative to RemoteEvents |
| **Drops when** | never; excess client fires are delayed | payload > 1,000 bytes, congested, throttled, or no handler connected | not applicable |
| **No handler connected** | queues, then delivers on connect | discards immediately | queues invocations |
| **Use for** | commands and UI state that must arrive | continuous transforms, cosmetics | reads that need an answer |

Client-to-server traffic is rate limited at roughly **500 requests per second per client, shared across all remotes of the same type** ([RemoteEvent throttling](https://create.roblox.com/docs/reference/engine/classes/RemoteEvent)) — a ceiling a naive per-frame `FireServer` hits immediately.

Then the part with no web equivalent. A browser client is at least *your* code. A Roblox client is an attacker's machine: they fire any remote with any arguments, read every replicated instance, and rewrite their local copy of the data model. Roblox's guidance stacks three validations ([securing the boundary](https://create.roblox.com/docs/scripting/security/client-server-boundary)):

- **Context / permission** — is the player alive, in range of the shop, holding the key?
- **Type and structure** — is this really an `Instance` and really a descendant of `ReplicatedStorage.ItemData`, or a table that *looks* like one? Roblox's own example has a spoofed `{ClassName = "NumberValue", Value = 0}` table pass a naive check.
- **Value** — positive quantity, real item id, and no `inf` or `NaN` (both are valid Luau numbers; `-1/0` is a currency printer).

Then rate-limit with a token bucket, and sanitise anything headed for a data store: no `Instance`s (unserialisable), cap string lengths, reject `NaN` and nil table indices, validate UTF-8 with `utf8.len()` ([same](https://create.roblox.com/docs/scripting/security/client-server-boundary)).

For movement-heavy games Roblox now ships an opt-in **server authority model**: `Workspace.AuthorityMode = Server` plus next-generation replication, with the client predicting locally and rolling back on misprediction — the standard latency-compensation loop, handled by the engine ([server authority model](https://create.roblox.com/docs/projects/server-authority)).

### Persistence: a key-value store with sharp edges

`DataStoreService` is a server-only, per-experience key-value store, consistent across every place and server in the experience ([data stores](https://create.roblox.com/docs/cloud-services/data-stores)). Client access is an error.

| Dimension | DataStoreService | MemoryStoreService | MessagingService |
|---|---|---|---|
| **Durability** | durable, versioned | vanishes at max lifetime | none, delivery only |
| **Scope** | whole experience | all servers in a live session | topics, all servers |
| **Primitives** | key → value, plus an ordered variant for leaderboards | sorted map, queue, hash map | publish / subscribe |
| **Right for** | inventory, currency, progress | matchmaking, live auctions, global boards | global announcements, server browser |

Numbers to memorise before designing ([error codes and limits](https://create.roblox.com/docs/cloud-services/data-stores/error-codes-and-limits)):

- **Per key**: read 25 MB/min, write 4 MB/min; value up to 4 MB; name, key and scope ≤ 50 chars.
- **Per experience**: reads `300 + concurrentUsers × 40`/min, writes `300 + concurrentUsers × 20`/min. `UpdateAsync` draws from *both* budgets.
- **Storage**: `500 MB + 1 MB × lifetime users`, compressed.
- **Queueing**: 30 requests per queue, then errors in the 301–306 range.
- `GetAsync` may serve stale values from cache, `SetAsync` is last-write-wins and can corrupt across servers, and `UpdateAsync` reads-then-writes, making it the safe primitive ([set vs update](https://create.roblox.com/docs/cloud-services/data-stores)).

Every data store call is a network call that can fail, so it goes in `pcall` — the docs say this flatly ([data stores](https://create.roblox.com/docs/cloud-services/data-stores)).

The gap you fall into: **two servers can hold the same player's data at once** (a rejoin during shutdown, a teleport between places), both write, and the loser's progress disappears — or, worse, an item duplicates. The fix is *session locking*: a lock key written with `UpdateAsync`, refreshed on a timer, stolen after a timeout. **ProfileStore** implements it — one ModuleScript, profiles loaded into sessions, `Profile.Data` saved on autosave and release ([ProfileStore](https://github.com/MadStudioRoblox/ProfileStore)). It is the maintained successor to ProfileService, whose own page now sends new projects to it, and it is the community default rather than a platform feature ([ProfileService notice](https://devforum.roblox.com/t/profilestore-save-your-player-data-easy-datastore-module/3190543), [DataStore vs ProfileService](https://devforum.roblox.com/t/datastoreservice-vs-profileservice-which-should-you-use-for-your-game/3582901)).

Also note what is gone: `HttpService` cannot be called from a `LocalScript` and needs HTTP Requests enabled per place, so "call my API from the client" is not available — the server proxies it ([HttpService](https://create.roblox.com/docs/reference/engine/classes/HttpService)).

### The toolchain you already know, in Roblox clothes

Studio holds everything by default. That is fine for a first day and wrong by week two, because a Studio-only project has no diff, no review, and no way to run lint or a test in CI ([file-based workflows](https://create.roblox.com/docs/projects/file-based-workflows)). Roblox frames the choice as *where the source of truth lives* ([file-based workflows](https://create.roblox.com/docs/projects/file-based-workflows)):

| | Studio-native | Partially managed | Fully managed |
|---|---|---|---|
| **Good fit for** | teams under five, single place | several programmers, multi-place | review and history on every asset |
| **In version control** | scripts only (Script Sync) | scripts, project config, tooling | everything, models and images included |
| **Editing** | Team Create | Team Create plus packages | files in git, built by CI |
| **Tools to maintain** | none beyond Studio | Rojo plus lint and CI | Rojo, merge driver, asset tools, pipeline |

The mapping onto your current stack is near one-to-one ([third-party tools](https://create.roblox.com/docs/projects/external-tools)):

| Job | You reach for | Roblox teams reach for |
|---|---|---|
| Project sync and build | bundler | **Rojo** — files on disk ↔ Studio, and `rojo build` → `.rbxl` |
| Runtime version pinning | `nvm` / `volta` | **Rokit** — `rokit.toml`; the docs call it "more akin to nvm than npm" |
| Packages | npm / pnpm | **Wally** — `wally.toml`, `wally install`, a `Packages/` directory |
| Lint and format | eslint / prettier | **Selene** / **StyLua** |
| LSP and types in the editor | tsserver | **luau-lsp** |
| Scripts and automation | node | **Lune**, a standalone Luau runtime |
| Asset upload | CDN / sharp | **Tarmac** — images → asset ids → a module |
| Readable diffs on binaries | — | **rbx-merge** |

Two honest caveats. Roblox says these tools "are not maintained by Roblox and can change or stop working at any time", while also stating it is working toward first-party file-based workflows ([third-party tools](https://create.roblox.com/docs/projects/external-tools), [file-based workflows](https://create.roblox.com/docs/projects/file-based-workflows)). Rojo also cannot live-sync every property type — terrain, CSG, `MeshPart.MeshId`, `HttpService.HttpEnabled` — so those fall back to `rojo build` ([sync details](https://rojo.space/docs/v7/sync-details/)).

**roblox-ts** is the option that matters most to you: `.ts` and `.lua` side by side, compiled to Luau by `rbxtsc`, the Rojo project file driving the instance tree, plus ESLint, Prettier, npm packages and transformer plugins ([roblox-ts](https://roblox-ts.com/docs/), [CLI](https://roblox-ts.com/docs/usage/)). The docs name the cost themselves: the Studio debugger and stack traces show the **compiled Luau**, not your TypeScript ([roblox-ts](https://roblox-ts.com/docs/)). Frameworks on top — Flamework for DI, services and controllers — exist and are widely used, but they are community packages on the same footing as Wally ([Flamework](https://flamework.fireboltofdeath.dev/docs/introduction/)).

**Studio ships an MCP server**, which changes the loop for an AI-assisted developer: `Assistant → ⋯ → Manage MCP Servers → Enable Studio as MCP server`, then quick-connect to Claude Code, Cursor, Codex CLI, VS Code, Gemini CLI, Claude Desktop or Antigravity. It exposes `script_read`, `multi_edit`, `script_grep`, `execute_luau` against Edit/Server/Client contexts, `start_stop_play`, `get_console_output`, `screen_capture`, simulated keyboard and mouse input, and `save_place` that never publishes ([Studio MCP](https://create.roblox.com/docs/studio/mcp)). Treat it as remote code with the same care as any agent that can edit production.

### A layout that maps to files

Rojo's naming convention is the whole contract ([sync details](https://rojo.space/docs/v7/sync-details/)):

| On disk | Becomes |
|---|---|
| any directory | `Folder` |
| `*.server.lua` | `Script` |
| `*.client.lua` | `LocalScript` |
| `*.lua` | `ModuleScript` |
| `init.lua` / `init.server.lua` / `init.client.lua` | turns its *parent directory* into that script |
| `*.model.json` | hand-written instances, e.g. a `RemoteEvent` |
| `*.json` / `*.toml` | `ModuleScript` returning the parsed table |
| `*.rbxm`, `*.rbxmx` | models exported from Studio |

```
first-game/
├── default.project.json
├── rokit.toml
├── wally.toml
├── src/
│   ├── server/                 -> ServerScriptService
│   │   ├── init.server.lua      the one server entry
│   │   ├── ShopService.lua
│   │   └── PlayerData.lua
│   ├── client/                 -> StarterPlayerScripts
│   │   └── init.client.lua      the one client entry
│   ├── shared/                 -> ReplicatedStorage.Shared
│   │   ├── Types.lua
│   │   └── Config.lua
│   └── remotes/                -> ReplicatedStorage.Remotes
│       └── BuyItem.model.json   { "ClassName": "RemoteEvent" }
└── Packages/                   -> ReplicatedStorage.Packages (wally install output)
```

```json
{
  "name": "first-game",
  "tree": {
    "$className": "DataModel",
    "ReplicatedStorage": {
      "Shared": { "$path": "src/shared" },
      "Remotes": { "$path": "src/remotes" },
      "Packages": { "$path": "Packages" }
    },
    "ServerScriptService": { "$path": "src/server" },
    "StarterPlayer": {
      "$className": "StarterPlayer",
      "StarterPlayerScripts": { "$path": "src/client" }
    }
  }
}
```

Project files are JSON with `name` and `tree`; `servePort` defaults to 34872, and `emitLegacyScripts` (default `true`) decides whether Rojo emits `Script` plus `LocalScript` or `Script` with `RunContext` set — set it to `false` if you follow the one-client-entry recommendation ([project format](https://rojo.space/docs/v7/project-format/)). Instances can carry `$properties` and `$ignoreUnknownInstances`, and unknown properties use the explicit `{ "Bool": true }` form because Rojo does not validate it ([same](https://rojo.space/docs/v7/project-format/)).

```bash
rokit init && rokit add rojo-rbx/rojo && rokit install   # pin the toolchain
rojo plugin install                                      # the Studio half
rojo serve                                               # live sync into an open Studio
rojo build -o build/game.rbxlx                           # or build a place file for CI
wally init && wally install                              # Luau packages -> Packages/
```

Rojo 7.7+ can also run `rojo syncback` to turn an existing place into project files, which is the migration path off a Studio-only project ([file-based workflows](https://create.roblox.com/docs/projects/file-based-workflows)).

### Testing, and why you need environments

Studio's playtest menu is your dev server, with one feature you will miss everywhere else: **Server & Clients** launches one simulated server plus up to eight simulated clients in a single session ([testing modes](https://create.roblox.com/docs/studio/testing-modes)). With the client/server toggle that is a real multiplayer repro without publishing.

The environment rule differs from web. Data stores are scoped to the *game*, so a "dev place" inside the same game shares production data. Roblox recommends each environment be its own **game under the same group** — personal dev, shared dev, assets, stable, production ([file-based workflows](https://create.roblox.com/docs/projects/file-based-workflows)). There is no staging cluster between you and players: every running server runs the current published version, and Studio itself always runs the latest engine release ([Studio setup](https://create.roblox.com/docs/studio/setup)).

### Publishing and money

Publishing saves the place's data model to Roblox's cloud as an `.rblx` file and binds it to your account; releasing makes it playable by others ([publish games](https://create.roblox.com/docs/production/publishing/publish-experiences-and-places)). As of this reading, releasing to the default 16+ age-checked audience needs an account in good standing, at least 2 days old, and a completed age check. Releasing to **all ages** adds facial-or-ID verification, 2FA, either two consecutive months of Premium/Plus or a one-time refundable 1,000-Robux fee, and passing the Kids/Select evaluation — under a cap of **5 never-before-released games per day** ([same](https://create.roblox.com/docs/production/publishing/publish-experiences-and-places)).

Two monetisation primitives cover most first games ([monetization](https://create.roblox.com/docs/production/monetization)):

| | Pass | Developer product |
|---|---|---|
| **What it sells** | one-time permanent privilege | repeatable consumable or currency |
| **Created on** | Creator Dashboard → Monetization → Passes | Creator Dashboard → Monetization → Developer Products |
| **Ownership check** | `MarketplaceService:UserOwnsGamePassAsync` | not applicable |
| **Prompt** | `PromptGamePassPurchase` | `PromptProductPurchase` |
| **Fulfilment** | `PromptGamePassPurchaseFinished`, handled on the server | `MarketplaceService.ProcessReceipt`, handled on the server |
| **Prerequisite** | the game must be published and accessible first | the game must be published first |

The receipt rule is not optional. Roblox states plainly that `PromptProductPurchaseFinished` does not mean a purchase succeeded, that `ProcessReceipt` is mandatory for products sold outside the game, and that it must validate user ID, product ID and `Open` status before granting — and cope with a receipt that was already granted ([developer products](https://create.roblox.com/docs/production/monetization/developer-products), [securing the boundary](https://create.roblox.com/docs/scripting/security/client-server-boundary)). Idempotency is the whole game: the same callback can fire more than once for one purchase.

Revenue split, DevEx rates and the engagement payout are already recorded in [Does a Roblox Creator Get Paid When Their Game Is Played?](../product/roblox-creator-payout-on-plays.md) — short form, 70% of Robux spent, paid out at $0.0038 per Earned Robux above a 30,000-Robux threshold.

Roblox also warns that its users downvote monetisation they dislike and names mechanics that work elsewhere and badly here — timers you pay to skip, for instance ([monetization](https://create.roblox.com/docs/production/monetization)). Platform-specific design advice is its own doc ([monetization foundations](https://create.roblox.com/docs/production/game-design/monetization-foundations)).

### A first two weeks, in order

1. **Day 1 — Studio and the data model.** Install Studio (free; Windows 10 or macOS 10.14+, 8 GB RAM recommended) and live in the Explorer until "Instance tree" is as obvious as the DOM ([Studio setup](https://create.roblox.com/docs/studio/setup)).
2. **Day 2 — Luau in isolation.** No Studio: the `luau` binary, `--!strict` files, `luau` to run and `luau-analyze` to check. Port one pure function you already own — a price calculator, a state machine ([Luau getting started](https://luau.org/getting-started/)).
3. **Day 3 — the boundary.** One `RemoteEvent`, one `RemoteFunction`, then break them on purpose: a string where a number belongs, 1,000 fires a second, a disconnected handler ([remote events](https://create.roblox.com/docs/scripting/events/remote)).
4. **Day 4 — server authority.** Move one piece of state (currency) to the server, wrap every mutation in permission, type and value validation, and confirm the client can only ask ([securing the boundary](https://create.roblox.com/docs/scripting/security/client-server-boundary)).
5. **Day 5 — persistence.** Save and load a table with `pcall` plus `UpdateAsync`, then break it with two simulated clients in **Server & Clients** ([data stores](https://create.roblox.com/docs/cloud-services/data-stores)).
6. **Day 6 — the session lock.** Swap to ProfileStore and delete the hand-rolled save loop ([ProfileStore](https://github.com/MadStudioRoblox/ProfileStore)).
7. **Day 7 — into git.** Only now: Rojo, Rokit, Selene, StyLua, `default.project.json`. Doing this first means fighting two problems at once ([third-party tools](https://create.roblox.com/docs/projects/external-tools)).
8. **Week 2 — the smallest playable loop, shipped.** Publish a private place, invite one tester, add a pass, wire `ProcessReceipt`, then release ([publishing](https://create.roblox.com/docs/production/publishing/publish-experiences-and-places)).

### What will bite you

| Web instinct | What actually happens |
|---|---|
| "I'll put the config or price table in a shared module" | `ReplicatedStorage` is public; players read your balance numbers and your source |
| "The client validates the form, the server can relax" | the client is an attacker's machine; validate on the server, and treat client checks as UX only |
| "I'll call my API from the client" | `HttpService` is server-only and must be enabled per place |
| "I'll `await` it" | you `Connect` a callback; only `InvokeServer` and data store calls yield, and `pcall` is your `try` |
| "npm install a package" | Wally for Luau, npm only through roblox-ts; Studio alone has no package manager |
| "Deploy to staging, then production" | publishing *is* production; environments are separate games |
| "CSS for layout" | `UDim2` scale plus offset, `UIListLayout`, `UIGridLayout`, aspect-ratio constraints — a layout engine with no cascade ([UI](https://create.roblox.com/docs/ui)) |
| "Arrays start at 0" | `t[1]` is the first element |
| "I'll debug in devtools" | Output window, `print`/`warn`, Script Analysis, Studio breakpoints, or the MCP `get_console_output` |
| "Each user gets a fresh server" | one server hosts many players; `Players` is session state, not per-user state |

## Open Questions

- Does the Studio MCP server's tool surface survive a Studio update without breaking agent clients? The docs list a wide surface — asset generation, input simulation, place saving — with no compatibility contract ([Studio MCP](https://create.roblox.com/docs/studio/mcp)).
- When Roblox ships first-party file-based workflows, how much of the Rojo / Rokit / Wally stack survives? Roblox says it is "working toward" them and gives no date ([file-based workflows](https://create.roblox.com/docs/projects/file-based-workflows)).
- ProfileStore has no releases, one maintainer, and a commit history instead of versions. What is the migration path if it stalls, and does its `UpdateAsync` plus `MessagingService` lock survive a platform change ([ProfileStore](https://github.com/MadStudioRoblox/ProfileStore))?
- Is `Workspace.AuthorityMode = Server` ready for a first project or still an expert setting? The docs describe prediction and rollback without any adoption signal ([server authority](https://create.roblox.com/docs/projects/server-authority)).
- The remote ceiling is documented as "approximately" 500 requests per second per client on a shared budget — the exact shape per game is unpublished ([RemoteEvent](https://create.roblox.com/docs/reference/engine/classes/RemoteEvent)).
- Do any of these limits change with the new first-party data layer? Data store limits were rewritten once already between 2025 and 2026, and every number above carries a read date, not a guarantee ([error codes and limits](https://create.roblox.com/docs/cloud-services/data-stores/error-codes-and-limits)).

## Related

- [Developing Roblox Games on Linux — Yes, With Three Exceptions](./roblox-development-on-linux.md) — the OS half: what runs natively, what needs Wine, what needs an Android-derived runtime
- [Does a Roblox Creator Get Paid When Their Game Is Played?](../product/roblox-creator-payout-on-plays.md) — the money half: engagement rewards, the 70% share, DevEx thresholds
- [Technology index](./README.md) — category index

## Changelog

- 2026-12-07 — created.
