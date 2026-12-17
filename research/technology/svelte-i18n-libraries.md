---
title: "Svelte i18n Libraries — Paraglide, svelte-i18n, sveltekit-i18n, typesafe-i18n and the Rest"
category: technology
tags: [svelte, sveltekit, i18n, l10n, paraglide, inlang, typesafe-i18n, svelte-i18n, sveltekit-i18n, icu, intl-messageformat, ssr, bundle-size]
status: complete
created: 2026-11-15
updated: 2026-11-15
sources:
  - https://svelte.dev/docs/cli/paraglide
  - https://paraglidejs.com/sveltekit
  - https://paraglidejs.com/
  - https://paraglidejs.com/blog/v3
  - https://paraglidejs.com/comparison
  - https://github.com/opral/paraglide-js
  - https://www.npmjs.com/package/@inlang/paraglide-js
  - https://github.com/kaisermann/svelte-i18n
  - https://registry.npmjs.org/svelte-i18n
  - https://sveltekit-i18n.github.io/docs
  - https://sveltekit-i18n.github.io/docs/architecture
  - https://www.npmjs.com/package/sveltekit-i18n
  - https://registry.npmjs.org/sveltekit-i18n
  - https://github.com/codingcommons/typesafe-i18n
  - https://github.com/codingcommons/typesafe-i18n/issues/739
  - https://registry.npmjs.org/typesafe-i18n
  - https://github.com/gigahatch/svelte-intl-precompile
  - https://registry.npmjs.org/svelte-intl-precompile
  - https://wuchale.dev/
  - https://registry.npmjs.org/wuchale
  - https://www.npmjs.com/package/@tolgee/svelte
  - https://intlayer.org/blog/i18n-technologies/frameworks/svelte
  - https://github.com/aymericzip/intlayer/blob/main/docs/docs/en/benchmark/svelte.md
  - https://github.com/sveltejs/kit/issues/553
  - https://github.com/sveltejs/kit/issues/12160
confidence: high
---

# Svelte i18n Libraries — Paraglide, svelte-i18n, sveltekit-i18n, typesafe-i18n and the Rest

## TL;DR

- **Svelte ships no i18n.** No `$t`, no locale primitive, no message syntax. Every option is third-party, and the SvelteKit i18n feature request ([kit#553](https://github.com/sveltejs/kit/issues/553), open since 2019-02-23) plus the request to just *document* the situation ([kit#12160](https://github.com/sveltejs/kit/issues/12160), open since 2024-04-24) are both still open — and fetching `svelte.dev/docs/kit/i18n`, `internationalization`, and `internationalisation` all return 404.
- **Paraglide is the de-facto default.** It ships as an official Svelte CLI add-on — `npx sv add paraglide` — and [svelte.dev/docs/cli/paraglide](https://svelte.dev/docs/cli/paraglide) calls it a compiler-based library emitting tree-shakable message functions. It is at v3 (3.2.2, published 2026-11-10), with virtual message modules and request-scoped locale via `AsyncLocalStorage`.
- **Reach for `svelte-i18n` only when ICU is the interchange format** (a TMS or agency delivers ICU strings, or you are migrating from FormatJS). It is the only mainstream Svelte option native to ICU, through `intl-messageformat` — and it is also the slowest-moving: 4.0.1 published 2024-10-21, a README banner saying the singleton-to-instances rework waits on free time, and no key types.
- **`typesafe-i18n` is alive again but not the pick.** Its author died in 2023 and upstream declared it unmaintained ([issue #739](https://github.com/codingcommons/typesafe-i18n/issues/739)); the repo moved to `codingcommons` and reached 5.27.1 on 2026-02-11 after a two-and-a-half-year gap. The generated-accessor model survives; the longevity answer does not.
- **`sveltekit-i18n` is the credible third path** for Svelte 5 + runes: a runes-native engine with a swappable parser slot, so you keep the loader and route-splitting machinery and choose Curly, ICU, MessageFormat 2, or i18next catalogs underneath.

## Context

Question: *which i18n library should a Svelte or SvelteKit app in 2026 use, and why?* The Svelte ecosystem skipped the runtime-catalog wave React and Vue went through and went straight to compile-time i18n, so candidates differ structurally rather than in API taste. Researched 2026-11-15; package versions and publish dates read from the npm registry that day, feature claims from the projects' own docs.

One caveat applies throughout: the two richest comparison pages — [intlayer.org's Svelte guide](https://intlayer.org/blog/i18n-technologies/frameworks/svelte) and [its benchmark](https://github.com/aymericzip/intlayer/blob/main/docs/docs/en/benchmark/svelte.md) — are published by a vendor competing with every library they rank, and that vendor ranks itself first. Their structural claims and their measurement method are useful; their verdict column is not evidence. Figures from that source are marked as such below.

## Findings

### 1. The landscape, one candidate per column

| Dimension | Paraglide | `svelte-i18n` | `sveltekit-i18n` | `typesafe-i18n` | `svelte-intl-precompile` | `wuchale` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Model | Compiler: messages → typed ESM functions | Runtime `$_()` over Svelte stores | Runtime engine + swappable parser | Generator: typed accessors | Build-time ICU compiler | Build-time string extractor |
| Message syntax | Own (variants, plural categories) | **ICU** | Curly default; ICU / MF2 / i18next via parser packages | Own | **ICU**, precompiled | None — keys are the source text |
| Messages live in | inlang project (`messages/en.json`) | JSON catalog per locale | JSON per locale and namespace | Generated TS modules | Per-locale JSON | PO files, compiled to arrays |
| Types on keys | Generated, full (`m.greeting({ name })`) | None — `$_("cart.totl")` misses at runtime | Generated from one schema (`@sveltekit-i18n/typegen`) | Generated from base locale | Generated from ICU analysis | Not applicable |
| Per-route splitting | Yes — one export per message, bundler tree-shakes | No — a locale catalog is one object | Yes — loaders fire per route | Partial — namespaces | Partial — per-catalog import | Yes — per compiled catalog |
| SSR locale isolation | `paraglideMiddleware` + `AsyncLocalStorage` | Module store — yours to fix | One instance per request on server | Store adapter — yours to fix | Store-based | Store-based |
| Svelte 5 fit | Framework-agnostic functions | Stores, not runes | Runes-native (`$state` in `.svelte.ts`) | Store adapter | Stores | Rune-aware runtime |
| Locale switch | Full document navigation by default | Reactive, no reload | Reactive, no reload | Reactive, no reload | Reactive, no reload | Reactive |
| Generated files in repo | Yes (`src/lib/paraglide`) | No | Types only | Yes | No | No |
| Latest / published | 3.2.2 / 2026-11-10 | 4.0.1 / 2024-10-21 | 3.4.1 / 2026-10-07 | 5.27.1 / 2026-02-11 | 0.12.3 / 2023-08-09 | 0.26.7 / 2026-09-19 |

Two candidates do not fit that row shape. **`@tolgee/svelte` 7.3.0** is the SDK half of a translation-management platform: in-context editing, screenshots, and collaboration live in Tolgee Cloud or a self-hosted Tolgee instance ([npm](https://www.npmjs.com/package/@tolgee/svelte)), so you are choosing a vendor as much as a library. **Intlayer** (`svelte-intlayer`) puts `.content.ts` beside each component and generates per-component dictionaries and types through a mandatory Vite plugin.

### 2. Compile-time vs runtime is the real fork

Runtime libraries — svelte-i18n, sveltekit-i18n, Tolgee, typesafe-i18n with a loader — keep a catalog in memory and resolve `t('a.b.c')` per render. That buys ergonomic syntax and a catalog replaceable at runtime, which is the feature that lets a TMS push new translations without a deploy. It also means the bundler cannot see which strings a route uses, so a loaded catalog carries every page's copy.

Compile-time libraries invert the trade. Paraglide emits one exported function per message, wuchale rewrites markup to index into a compiled array, svelte-intl-precompile turns each ICU string into a small closure over `Intl` helpers. Tree-shaking then drops what a route never calls — at the price of a build step, and, for Paraglide and typesafe-i18n, generated JS/TS committed into your source tree, which is a merge-conflict surface on parallel branches.

Paraglide's own comparison is the careful version of the claim: fewer bytes does not mean earlier paint, because a small catalog discovered at runtime sits in a serial waterfall behind app startup, while statically imported message functions are discovered at build time ([paraglidejs.com/comparison](https://paraglidejs.com/comparison)). Its headline "up to 70% smaller" states its basis — 47 KB vs 205 KB for 5 locales × 200 messages ([paraglidejs.com](https://paraglidejs.com/)).

### 3. Bundle size — the figures conflict because the methods do

| Source | Claim | What it measured |
| :--- | :--- | :--- |
| svelte-intl-precompile README | "<2 kB" vs "nearly 15 kB" for svelte-i18n | Library code only, gzip, unused helpers tree-shaken ([README](https://github.com/gigahatch/svelte-intl-precompile)) |
| Intlayer benchmark, updated 2026-09-26 | svelte-i18n ≈ 4.6× Intlayer's footprint; Tolgee ≈ 13.0 kB with "90% page leak" in static setups | Empty-component build, gzip, 10 pages × 10 locales ([benchmark](https://github.com/aymericzip/intlayer/blob/main/docs/docs/en/benchmark/svelte.md)) |
| Intlayer guide table | svelte-i18n ~16.6 kB, wuchale ~30.7 kB, Intlayer ~3.6 kB, Paraglide "near zero" | Same 10 × 10 app; Paraglide's zero is by construction — its runtime is generated into your repo ([guide](https://intlayer.org/blog/i18n-technologies/frameworks/svelte)) |
| Paraglide | up to 70% smaller i18n bundle | 5 locales × 200 messages: 47 KB vs 205 KB |

The two independent svelte-i18n figures — ≈15 kB and ≈16.6 kB — are the only cross-source check that holds. Paraglide's "near zero library size" is honest but not free: the bytes move from `node_modules` into your source tree, where they are yours to review and diff.

### 4. ICU is the compatibility axis, not the quality axis

If translations arrive as ICU MessageFormat — from a TMS, an agency, or a FormatJS codebase — the shortlist collapses to **svelte-i18n** (native, `intl-messageformat ^10.5.3` in its [manifest](https://registry.npmjs.org/svelte-i18n)), **svelte-intl-precompile** (ICU compiled at build time), and **sveltekit-i18n** with `@sveltekit-i18n/parser-icu` — one of four parsers beside Curly, `parser-mf2`, and `parser-i18next`, per its [architecture doc](https://sveltekit-i18n.github.io/docs/architecture).

Paraglide, typesafe-i18n, and wuchale each use their own syntax. Paraglide covers the same ground structurally — plural categories, selection, typed parameters — but an ICU string is not drop-in; it is converted once, at authoring time. Answer "who writes the translations" before comparing APIs.

### 5. SvelteKit's real trap is the module-level singleton

On SvelteKit a module-level store holding the locale is shared across concurrent requests in the server process, so one visitor's request can render in another's language. The library either solves this structurally or leaves it to you:

- **Paraglide** resolves messages inside `paraglideMiddleware`, with `AsyncLocalStorage` giving each request its own locale ([paraglidejs.com](https://paraglidejs.com/)). Locale is read per call rather than from a store, which is why `setLocale()` performs a **full document navigation** by default; a browser-only `setLocale(locale, { reload: false })` escape hatch moves the reactive and document-state duties onto your app.
- **sveltekit-i18n** builds one instance per request on the server and one per browser tab, hands state across with `snapshot()`/`hydrate()`, and fills `%lang%`/`%dir%` from the `handle` hook ([architecture](https://sveltekit-i18n.github.io/docs/architecture)). Its docs warn that the client-only `new I18n(config)` singleton is server-shared whenever SSR is on.
- **svelte-i18n** leaves the wiring — `hooks.server.ts`, `locals`, `load`, then `setContext` — to you, and its README carries a standing note that the singleton-to-instances rework "will be worked on when I find the time" ([README](https://github.com/kaisermann/svelte-i18n)).
- **typesafe-i18n** ships an SSR-capable store adapter; per-request isolation is your wiring.

The Svelte 5 corollary: whether the runtime is rune-aware matters, because `$state` in a plain `.ts` file compiles to an ordinary variable. A library whose `locale` is a `$state` field in `.svelte.ts` (sveltekit-i18n's design) stays reactive where a plain module store does not.

### 6. Maintenance status, from publish dates rather than reputation

| Package | Latest | Published | Signal |
| :--- | ---: | :--- | :--- |
| `@inlang/paraglide-js` | 3.2.2 | 2026-11-10 | Six releases in the three weeks before this research; v3.0.0 landed 2026-11-03 |
| `sveltekit-i18n` | 3.4.1 | 2026-10-07 | Five releases in nine days, 2026-09-29 → 2026-10-07 |
| `wuchale` | 0.26.7 | 2026-09-19 | Six patches across August–September; still pre-1.0 |
| `@tolgee/svelte` | 7.3.0 | 2026-10 | Vendor-backed by the Tolgee platform |
| `typesafe-i18n` | 5.27.1 | 2026-02-11 | Revived after a gap from 5.26.2 on 2023-08-25; repo moved to `codingcommons` |
| `svelte-i18n` | 4.0.1 | 2024-10-21 | No release in ~13 months; Crowdin-backed; maintainer states the rework is on hold |
| `svelte-intl-precompile` | 0.12.3 | 2023-08-09 | Dormant; community forks (`@gigahatch`, `@fullstax`, `@pz-mxu`) carry on |

Publish dates read from `registry.npmjs.org/<pkg>` on 2026-11-15. Download counts are deliberately absent: they track which library shipped first, not which fits a 2026 codebase.

Paraglide's v3 release is the one version jump worth knowing before pinning, since it changed the generated output's shape: virtual message modules keep message modules in memory instead of writing two files per key (a 5,000-key project went from 10,000 files to a fixed outdir), and direct `.d.ts` emission replaced running `tsc` over generated JavaScript. Reported gains on a 5,000-key × 5-locale project: first dev SSR 10.69 s → 0.66 s, build 7.09 s → 0.46 s ([v3 post](https://paraglidejs.com/blog/v3)). The same post records what v3 removed — `additionalFiles`, the old SDK compatibility path, and `experimentalMiddlewareLocaleSplitting` — and states that per-locale builds are not a drop-in replacement for the middleware splitting that went away.

### 7. Decision guide

| If this is true | Pick | Because |
| :--- | :--- | :--- |
| New SvelteKit app, no legacy translations | Paraglide (`npx sv add paraglide`) | Official add-on wires the Vite plugin, `reroute`/`handle` hooks, `lang`/`dir`, and `.gitignore` |
| ICU strings arrive from a TMS or an ICU codebase | `svelte-i18n` | Only mainstream runtime option native to ICU |
| ICU, plus build-time speed and per-route splitting | `svelte-intl-precompile` on a maintained fork | Fast and small; upstream dormant since 2023-08 |
| Many locales × many routes, and you want a parser choice | `sveltekit-i18n` | Loader and route machinery with Curly, ICU, MF2, or i18next underneath |
| Existing i18next catalogs, no appetite to convert | `sveltekit-i18n` `parser-i18next`, or a `svelte-i18next` binding | Catalog format survives either way |
| Non-developers must edit copy in place | `@tolgee/svelte` | In-context editing is the product; the library is its client |
| Generated files in the repo are unacceptable | `sveltekit-i18n`, `svelte-i18n`, or Intlayer | Paraglide and typesafe-i18n both generate into `src/` |
| Vite SPA, five pages, two locales | `svelte-i18n` | Thickest docs in the set, and none of the structural costs bite yet |

## Open Questions

- Does Paraglide's per-locale build strategy restore active-locale-only delivery now that `experimentalMiddlewareLocaleSplitting` is gone? The v3 post says per-locale builds are "not a drop-in replacement" for the middleware; what the gap costs in practice is unverified.
- The `svelte-intl-precompile` forks (`@gigahatch`, `@fullstax`, `@pz-mxu`) were not compared against each other or against upstream. Which one a new project should pin is open.
- No source found that measures Paraglide's per-call locale read (cookie or storage) against a store read on locale change. Intlayer asserts the cost; nobody published a number.
- Whether SvelteKit ever ships first-party i18n is open on [kit#553](https://github.com/sveltejs/kit/issues/553) after seven years. No roadmap statement found.

## Related

- [Which Locale to Add to i18n First — Language Priority Ranking](../business/i18n-locale-priority.md) — the *which locale* question, once the library is chosen.
- [Vite+ with SvelteKit — What Works, What Needs a Config Line](./vite-plus-with-sveltekit.md) — the toolchain layer under any of these; Paraglide's Vite plugin and sveltekit-i18n's typegen (Vite 8) each constrain it.
- [Modern JavaScript Video Player Libraries — 2026 Landscape](./js-video-player-libraries.md) — same file shape: wide table, consolidation story, decision guide.

## Changelog

- 2026-11-15 — created. Sources gathered via TinyFish search and fetch; versions and publish dates from `registry.npmjs.org`; the missing SvelteKit i18n documentation page confirmed by fetching three URL spellings (all 404) and by the two open tracking issues.
