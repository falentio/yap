---
title: Shipping a PWA as an Android APK Without Capacitor or Kotlin
category: technology
tags: [pwa, android, apk, trusted-web-activity, bubblewrap, tauri, google-play]
status: complete
created: 2026-11-26
updated: 2026-12-10
sources:
  - https://developer.chrome.com/docs/android/trusted-web-activity/overview
  - https://developer.android.com/develop/ui/views/layout/webapps/trusted-web-activities
  - https://github.com/GoogleChromeLabs/bubblewrap/blob/main/packages/cli/README.md
  - https://github.com/GoogleChromeLabs/bubblewrap/releases
  - https://developer.chrome.com/docs/android/trusted-web-activity/quick-start
  - https://raw.githubusercontent.com/pwa-builder/pwabuilder/main/docs/builder/android.md
  - https://github.com/GoogleChrome/android-browser-helper
  - https://developers.google.com/web/android/trusted-web-activity/receive-payments-play-billing/
  - https://developer.chrome.com/docs/android/trusted-web-activity/web-share-target/
  - https://v2.tauri.app/reference/config/
  - https://v2.tauri.app/start/prerequisites/
  - https://v2.tauri.app/start/frontend/
  - https://capacitorjs.com/docs/getting-started/environment-setup
  - https://capacitorjs.com/docs/config
  - https://support.google.com/googleplay/android-developer/answer/9899034?hl=en
  - https://support.google.com/googleplay/android-developer/answer/9898783?hl=en
  - https://support.google.com/googleplay/android-developer/answer/14993590?hl=en
  - https://developer.android.com/google/play/requirements/target-sdk
  - https://support.google.com/googleplay/android-developer/answer/9859372?hl=en
  - https://support.google.com/googleplay/android-developer/answer/14151465?hl=en
  - https://developers.googleblog.com/upcoming-security-changes-to-googles-oauth-20-authorization-endpoint-in-embedded-webviews
  - https://support.google.com/accounts/answer/16668185?hl=en
  - https://web.dev/learn/pwa/installation
  - https://median.co/pricing
  - https://github.com/niels-emmer/pwa-maker-android
  - https://raw.githubusercontent.com/GoogleChrome/android-browser-helper/main/demos/twa-custom-launcher/src/main/java/com/google/androidbrowserhelper/launchtwa/LaunchTwaActivity.java
  - https://developer.chrome.com/docs/android/trusted-web-activity/android-browser-helper-migration
  - https://github.com/GoogleChromeLabs/bubblewrap/issues/830
confidence: high
---

# Shipping a PWA as an Android APK Without Capacitor or Kotlin

## TL;DR

- **The decision that matters is who renders your page**, not which framework builds the shell: Chrome via a **Trusted Web Activity (TWA)** or an **embedded WebView** (Capacitor, Tauri, Kotlin, Median). Everything downstream — storage, offline, Google sign-in, Play policy risk, update semantics — follows from that one choice.
- **Bubblewrap builds the TWA APK/AAB with zero Kotlin.** `bubblewrap init --manifest=https://you/manifest.json` then `bubblewrap build` emits `app-release-signed.apk` and an `.aab`, and the generated project is ordinary Gradle that you never have to open ([Bubblewrap CLI README](https://github.com/GoogleChromeLabs/bubblewrap/blob/main/packages/cli/README.md)).
- **The TWA path is also the one Play's anti-wrapper policy spares**, because the page is Chrome, not a WebView. The "Webviews and Affiliate Spam" clause targets apps whose primary purpose is to "provide a webview of a website without permission from the website owner or administrator" ([Play policy](https://support.google.com/googleplay/android-developer/answer/9899034?hl=en)).
- **Tauri v2 is the credible non-Capacitor native shell**, and its `frontendDist` even accepts a remote URL, so it can host your live PWA — but it is still a WebView, so it inherits the Play clause and Google's embedded-webview OAuth block, and it adds a Rust toolchain to save nothing over a TWA ([Tauri config](https://v2.tauri.app/reference/config/), [Google OAuth block](https://developers.googleblog.com/upcoming-security-changes-to-googles-oauth-20-authorization-endpoint-in-embedded-webviews)).

## Context

Asked for a PWA already running in the browser that has to exist as an Android APK, with Capacitor and hand-written Kotlin both rejected. The question is really three questions stacked: (1) how the APK is produced without native code, (2) whether it can be *distributed* (Play listing, or just a link people tap), and (3) what stops working when the page leaves the browser.

Note that "ship it as an APK" splits immediately:

| Destination | Artifact | Store rules apply | What you need |
| --- | --- | --- | --- |
| Tap-to-install / MDM / internal | `.apk` you sign yourself | No | Bubblewrap build, or `bubblewrap build --skipSigning` plus your own key |
| Google Play | `.aab` uploaded to a track | Yes, all of them | Play Console ($25), asset links, closed test if the account is new |

Also worth separating from both: **a PWA installed through Chrome on Android is already a native app** — Chrome has a `WebAPK` minted in the cloud, which gets a launcher icon, Recents entry and share target ([web.dev on installation](https://web.dev/learn/pwa/installation)). That is not an APK you can hand anyone and not a Play listing, so it does not answer "ship it as an APK" — but it is why the TWA shell is so thin: the mechanism already exists, Bubblewrap just puts your signature and a store listing on it.

## Findings

### 1. The real fork: browser-rendered versus WebView-rendered

| | TWA (Bubblewrap / PWABuilder) | Tauri v2 | Capacitor 8 | Raw Kotlin WebView | Median.co |
| --- | --- | --- | --- | --- | --- |
| Renderer | user's Chrome, full Custom Tabs stack | Android System WebView | Android System WebView | Android System WebView | Android System WebView |
| Your code runs | unchanged, on your origin | bundled assets or a remote URL | bundled assets, `server.url` discouraged | whatever URL you load | unchanged, hosted |
| Update path | deploy the web app, no resubmission | rebuild for asset changes | rebuild for asset changes | rebuild | redeploy; SDK updates via vendor |
| Offline | service worker in Chrome's storage | needs a service worker inside the WebView | service worker inside the WebView | your problem | service worker |
| Play wrapper risk | low | same clause as any WebView | same clause | highest, it is the archetype | vendor handles submissions |
| Google sign-in | works (real browser) | `disallowed_useragent` | `disallowed_useragent` | `disallowed_useragent` | depends on their bridge |
| Native bridge | URL params + intents, or a delegating service | full Rust/JS IPC | full plugin IPC | full, and you write it | JavaScript bridge |
| Toolchain | Node + JDK 17 + Android cmdline tools | Node + Rust + Android Studio + NDK + JDK | Node 22 + Android Studio 2025.2.1 | Android Studio | none, web UI |
| Output | signed `.apk` + `.aab` | `.apk` / `.aab` via Gradle | `.apk` / `.aab` | `.apk` / `.aab` | `.apk` / `.aab` built for you |
| Cost | free, Apache-2.0 | free | free | free, your time | $229 activation + $179/yr and up |

Sources per column: TWA ([overview](https://developer.android.com/develop/ui/views/layout/webapps/trusted-web-activities), [README](https://github.com/GoogleChromeLabs/bubblewrap/blob/main/packages/cli/README.md)), Tauri ([config](https://v2.tauri.app/reference/config/), [prerequisites](https://v2.tauri.app/start/prerequisites/)), Capacitor ([environment setup](https://capacitorjs.com/docs/getting-started/environment-setup), [config](https://capacitorjs.com/docs/config)), Median ([pricing](https://median.co/pricing)).

Two rows carry the whole argument. **Renderer** decides policy and auth; **update path** decides whether shipping a bug fix costs a review cycle. A TWA is the only column where both come out clean.

### 2. Trusted Web Activity: what the APK actually contains

A TWA is a Custom Tab with the browser UI removed. The app binds to the browser's `CustomTabsService`, the browser fetches `/.well-known/assetlinks.json` and checks that your package name and signing fingerprint are listed, and only then hides the toolbar ([TWA overview](https://developer.chrome.com/docs/android/trusted-web-activity/overview)). The APK holds a launcher activity, icons, a splash screen, colours and the asset statement — the page, its cookies, `localStorage`, IndexedDB and service workers stay in the browser's profile, outside your reach.

Consequences that surprise people:

- **You cannot read the DOM or the web storage from the app.** Coordination is by URL query parameters and intent URIs on the way in; everything else needs a delegation service ([Android overview](https://developer.android.com/develop/ui/views/layout/webapps/trusted-web-activities)).
- **Verification failure is soft.** A wrong fingerprint does not crash: the app opens your site in a Custom Tab with a URL bar. That is the single most common "my TWA is broken" symptom and it is nearly always the signing key ([quick start](https://developer.chrome.com/docs/android/trusted-web-activity/quick-start)).
- **Play App Signing re-signs your bundle**, so `assetlinks.json` has to list the Play fingerprint as well as your upload key, served from `.well-known/assetlinks.json` as `application/json`, HTTP 200, no redirects.
- **Optional capabilities are opt-in features** in `twa-manifest.json`: `playBilling`, `locationDelegation`, notification delegation (on by default), AppsFlyer. Each drags extra Android dependencies into the APK ([Bubblewrap feature table](https://github.com/GoogleChromeLabs/bubblewrap/blob/main/packages/cli/README.md)).
- **`fallbackType` decides what happens on a device without a TWA-capable browser**: `customtabs` (default, URL bar visible) or `webview` ([same README](https://github.com/GoogleChromeLabs/bubblewrap/blob/main/packages/cli/README.md)). The `webview` fallback quietly re-introduces every WebView problem in §4 on those devices only.
- **Some features need manifest surgery the CLI does not do for you.** Web Share Target works in a TWA from Chrome 86 but wants a `share_target` JSON string, a `meta-data` tag and intent filters in `AndroidManifest.xml` ([Chrome doc](https://developer.chrome.com/docs/android/trusted-web-activity/web-share-target/)). File handlers shipped in Bubblewrap 1.22.6 ([releases](https://github.com/GoogleChromeLabs/bubblewrap/releases)).

Tooling state as of this writing: Bubblewrap **v1.27.0** is the latest release, raising the Node engine floor to 18 and bundling `android-browser-helper` 2.7.4 (pulled at 2.8.0 from `main`); v1.25.0 bumped `targetSdkVersion` to 36, which is exactly what Play demands from 2026-08-31 ([releases](https://github.com/GoogleChromeLabs/bubblewrap/releases), [target API rules](https://developer.android.com/google/play/requirements/target-sdk)).

### 3. The Bubblewrap recipe, honestly costed

Prerequisites: Node (README still says 14.15.0+, the 1.27.0 release note says 18), **JDK 17 exactly** — "lower than 17 will make it impossible to compile … higher versions are incompatible with the Android command line tools" — and the Android command line tools, which Bubblewrap can download for you ([README, manual setup](https://github.com/GoogleChromeLabs/bubblewrap/blob/main/packages/cli/README.md)). If you already have a JDK and an SDK, `bubblewrap updateConfig --jdkPath=… --androidSdkPath=…` and `bubblewrap doctor` pin and verify them.

```bash
npm i -g @bubblewrap/cli          # never with sudo
bubblewrap init --manifest=https://app.example.com/manifest.json
bubblewrap build                  # -> app-release-signed.apk, app-release-bundle.aab
bubblewrap install                # adb install onto a connected device
```

Then the part that is not a command: publish `.well-known/assetlinks.json` on the host. `bubblewrap fingerprint generateAssetLinks` writes it from the key used at `init`, and `bubblewrap fingerprint add` takes the extra Play signing fingerprint later ([README](https://github.com/GoogleChromeLabs/bubblewrap/blob/main/packages/cli/README.md)).

Two things the CLI will not save you from:

1. **The keystore is forever.** Lose it and you cannot update the app — Play App Signing can rescue the *upload* key, not the whole identity.
2. **The generated project is disposable.** Bubblewrap warns that files added to the Android project by hand are deleted on the next `bubblewrap update`; only `twa-manifest.json` survives. That is the boundary that keeps "no Kotlin" true — the moment you need real native code, you leave the tool.

PWABuilder is the same engine behind a web form: it generates Bubblewrap projects, defaults to `minSdkVersion` 24 (Android 7), lets you set package id, versions, colours and the icon, and can include the Android source ([PWABuilder Android docs](https://raw.githubusercontent.com/pwa-builder/pwabuilder/main/docs/builder/android.md)). Useful when you want the APK today and read the Gradle later. It cannot dodge any policy — same renderer, same rules.

### 4. The WebView family, and the specific things that break

Every non-TWA option renders in the **Android System WebView**, a different engine surface from Chrome-the-browser even though both are Chromium. Three failures are structural rather than incidental:

**Google sign-in is blocked.** Google OAuth requests from embedded webviews have been refused since 2021-09-30 with `403: disallowed_useragent` ([Google Developers Blog](https://developers.googleblog.com/upcoming-security-changes-to-googles-oauth-20-authorization-endpoint-in-embedded-webviews), [account help](https://support.google.com/accounts/answer/16668185?hl=en)). If your PWA has a "Sign in with Google" button, a WebView shell breaks onboarding for the majority of Android users, and the fix is a Custom Tab or a native OAuth client — i.e. you are back to writing the shell you were avoiding.

**Play's wrapper clause.** The live policy text is: "We don't allow apps whose primary purpose is to drive affiliate traffic to a website or provide a webview of a website without permission from the website owner or administrator" ([Spam policy, "Webviews and Affiliate Spam"](https://support.google.com/googleplay/android-developer/answer/9899034?hl=en)). Note the qualifier — owning the site is the permission the clause asks for, and this wording was tightened in the 2024-07-17 policy update ([announcement](https://support.google.com/googleplay/android-developer/answer/14993590?hl=en)). Rejection mails circulating in forums still quote an older, broader phrasing: "regardless of ownership" ([reported](https://support.google.com/googleplay/thread/23526709/app-rejected-because-it-is-based-on-a-webview?hl=en), [reported](https://github.com/pwa-builder/PWABuilder/issues/1752)). Treat the live policy page as the contract and the emails as [unverified] history.

Separately, "Limited Functionality and Content" bars apps with no app-specific utility — text-only, single-wallpaper, "apps designed to do nothing" ([Functionality, Content, and User Experience](https://support.google.com/googleplay/android-developer/answer/9898783?hl=en)). A wrapper that only reproduces a public site is the shape both clauses describe.

**Capacitor's own docs disown the hosted-URL mode.** `server.url` is documented as "intended for use with live-reload servers… not intended for use in production" ([Capacitor config](https://capacitorjs.com/docs/config)). So "use Capacitor, just point it at my site" is not a supported configuration, it is a debug trick — which is the strongest technical argument for your reluctance, independent of taste.

Tauri is the one WebView option that is not just a wrapper: it is a Rust binary with an IPC layer, a capability ACL and its own plugin ecosystem, and it can genuinely own native work. But its docs say plainly that when `frontendDist` is a URL, "the application won't have bundled assets and the application will load that URL by default" ([config reference](https://v2.tauri.app/reference/config/)) — meaning the hosted-PWA use of Tauri gives up its best property (the app works with no network) and keeps the WebView liabilities. Its docs also state it does not support SSR and acts as a static web host ([frontend configuration](https://v2.tauri.app/start/frontend/)), so Next/Nuxt server rendering is off the table either way.

**Payoff rule:** if the reason you are not using Capacitor is "I don't want a second codebase to maintain", Tauri and Kotlin have the same problem and are strictly more work than Bubblewrap. If the reason is "I need native capability the web cannot do", Tauri is the right non-Capacitor answer and the TWA is not, because a TWA's native surface is a fixed set of delegations.

### 5. Distribution gates that apply no matter which shell you pick

| Gate | Requirement | Source |
| --- | --- | --- |
| Target API | New apps and updates must target API 36 from 2026-08-31 (already in force); existing apps need API 35+ for visibility to new users; extension available to 2026-11-01 | [target SDK rules](https://developer.android.com/google/play/requirements/target-sdk) |
| Artifact format | App Bundles required for new apps since August 2021; APKs keep the legacy 100 MB cap | [app size limits](https://support.google.com/googleplay/android-developer/answer/9859372?hl=en) |
| Size | Base module 500 MB, asset packs 1.5 GB, 4 GB install-time total; a >200 MB install shows a warning | [app size limits](https://support.google.com/googleplay/android-developer/answer/9859372?hl=en) |
| New personal accounts | Closed test with **12 testers opted in continuously for 14 days** before production access; accounts opened after 2023-11-13 | [testing requirements](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en) |
| Digital goods | Must use Play Billing; in a TWA via the Digital Goods API + Payment Request API, Chrome 101+, `playBilling` feature enabled, purchases acknowledged within 3 days or auto-refunded | [Play Billing in a TWA](https://developers.google.com/web/android/trusted-web-activity/receive-payments-play-billing/) |
| Account | $25 developer registration | [PWABuilder docs](https://raw.githubusercontent.com/pwa-builder/pwabuilder/main/docs/builder/android.md) |

The closed-test rule is the one that reshapes a schedule: a fresh personal account cannot reach production for at least two weeks after the build is ready, and the clock restarts if opt-ins dip.

### 6. Pick by requirement

| If you… | Do this | Because |
| --- | --- | --- |
| just want an installable APK to hand out | `bubblewrap init` + `build`, skip Play | no store rules, one keystore, 20 minutes |
| want a Play listing with the least work and no native code | Bubblewrap TWA | renderer is Chrome, so the wrapper clause does not bite |
| want a GUI and a package today | PWABuilder, download the Android package | same Bubblewrap engine, plus a signed key and options form |
| need Google sign-in to keep working | TWA, or a Custom Tab hand-off | embedded webviews are refused by Google ([source](https://developers.googleblog.com/upcoming-security-changes-to-googles-oauth-20-authorization-endpoint-in-embedded-webviews)) |
| need Bluetooth, USB, NFC, background sync, widgets | Tauri or Capacitor, accept a rebuild per change | a TWA cannot reach those; its delegations are a fixed list |
| sell subscriptions inside the app | TWA + `playBilling` feature, or pay the 15–30% | Play Billing is mandatory for digital goods ([source](https://developers.google.com/web/android/trusted-web-activity/receive-payments-play-billing/)) |
| target devices without Chrome / GMS | test `fallbackType`, or accept a WebView shell and its liabilities | TWA needs a TWA-capable browser on device ([overview](https://developer.chrome.com/docs/android/trusted-web-activity/overview)) |
| need native capability beyond the TWA protocol | Tauri, or Bubblewrap's generated project opened in Android Studio | the wrapper is the floor, the native code is an addition ([§8](#8-why-bubblewrap-instead-of-raw-kotlin)) |
| refuse to maintain a build toolchain | Median.co Starter ($229 + $179/yr) or a self-hosted generator | a vendor or a small web tool owns the build ([pricing](https://median.co/pricing), [pwa-maker-android](https://github.com/niels-emmer/pwa-maker-android)) |

### 7. Commercial and no-build alternatives

- **Median.co** (formerly GoNative): Free tier with a "Powered by Median.co" watermark, Starter at $229 one-time activation then $179/yr from month 12, Plus at $990 then $669/yr, Business from $7,200/yr for fully managed publishing ([pricing](https://median.co/pricing)). It is WebView-based with a JavaScript bridge, so §4's OAuth and policy points still apply to your app even though the vendor handles the store.
- **pwa-maker-android**: self-hosted, wraps any HTTPS PWA in a TWA and emits a signed APK for sideloading with no Android Studio ([GitHub](https://github.com/niels-emmer/pwa-maker-android)). It is a small third-party project, so treat it as a shortcut for internal distribution, not a Play pipeline.

### 8. Why Bubblewrap instead of raw Kotlin

The obvious objection: the APK is so thin that writing its ~150 lines of Kotlin by hand should be cheaper than adopting a code generator. It is worth separating what the Kotlin actually is, because it is not the app.

```text
what the shipped APK contains [1]
├── LauncherActivity [1a] ← the entire "app"; android-browser-helper supplies it
├── Asset statements + intent filter [1b] ← must mirror your signing fingerprints
├── Icons, splash, theme colours [1c] ← derived from your web manifest
├── DelegationService [1d] ← notifications, location, Play Billing, share target
└── versionCode / versionName [1e] ← must increase on every upload
```

| Marker | Context |
| --- | --- |
| [1a] | With the library this is one line, `new TwaLauncher(this).launch(uri)`, but it still lives in an Activity you wrote, registered and themed. Google's own custom-launcher demo is ~100 non-comment lines for its four launch variants. |
| [1d] | `DelegationService` is registered in `AndroidManifest.xml`, exported, and gated on `POST_NOTIFICATIONS`; getting it wrong silently drops notifications to the browser. |

So the hand-written path is not "a small amount of Kotlin". It is **the same four derivations Bubblewrap performs, done by hand, every release**:

1. **Digital Asset Links.** Bubblewrap mints the key and emits `assetlinks.json` from it (`bubblewrap fingerprint generateAssetLinks`). By hand, you compute the SHA-256 of your keystore, remember that Play App Signing re-signs the bundle and adds a *second* fingerprint, and hand-edit JSON.
2. **Upstream version coupling.** `androidbrowser-helper` is on 2.8.0; Bubblewrap 1.27.0 pins 2.7.4 and v1.25.0 raised `targetSdkVersion` to 36. By hand, you read release notes and bump Gradle yourself — including the Play-Billing-library 8.3.0 move that needs `minSdkVersion` 23.
3. **Manifest-to-Android projection.** App name, short name, theme/nav/splash colours, maskable icon, version name and code all come from the web manifest; by hand they are separate edits that drift.
4. **Fallback policy.** `fallbackType` (`customtabs` or `webview`) is one JSON key in Bubblewrap and a `TwaLauncher`-vs-`WebViewFallbackActivity` decision when hand-written.

The honest counter-argument: **the code is not what you are avoiding, the maintenance is** — and maintenance is real but small, a couple of Gradle bumps a year. Two facts decide it:

- **Raw Kotlin does not raise the ceiling.** A hand-written TWA is subject to exactly the same constraints as a Bubblewrap one: no DOM access, fixed delegations, Play Billing base plans flattened to the backwards-compatible one ([bubblewrap#830](https://github.com/GoogleChromeLabs/bubblewrap/issues/830), still open), Google OAuth fine but only because it is Chrome. Choosing Kotlin changes *who* wrote the launcher, not what the app can do.
- **Kotlin only starts paying once you leave the TWA.** Native FCM push instead of web push, a second Activity for a settings screen, a foreground service, a widget — each is a real reason, and each makes the app a TWA *plus* an Android app, not a replacement for the wrapper. At that point Bubblewrap is still the right starting point: `bubblewrap init` then open the generated project in Android Studio, which is a supported move because the output is a normal Gradle project.

The one-way door is documented: "Any files added manually to the Android project will be deleted or overwritten when `update` is executed. Changes to `twa-manifest.json` are preserved" ([README](https://github.com/GoogleChromeLabs/bubblewrap/blob/main/packages/cli/README.md)). That warning is not a limitation to route around — it is the fork in the road. While the app is a wrapper, regenerate; the moment it needs bespoke Android code, stop running `bubblewrap update` and own the Gradle project. PWABuilder's "include source code" option hands you that same project on day one if you would rather start there ([PWABuilder docs](https://raw.githubusercontent.com/pwa-builder/pwabuilder/main/docs/builder/android.md)).

**Verdict:** Bubblewrap is the right default not because Kotlin is hard but because Kotlin buys nothing while the app is still a wrapper. Write Kotlin the day you need something the TWA protocol cannot do, and take the generated project with you.

## Open Questions

- Whether Play rejection messaging still quotes the older "regardless of ownership" wording in practice — the live policy page says otherwise, but reviewers follow enforcement tooling, not the HTML. [unverified]
- Whether non-Chrome TWA providers (Samsung Internet, Edge) support Play Billing and the other delegations identically; the docs are written as Chrome-first. [unverified]
- Actual `minSdk` and APK size for a Bubblewrap 1.27.0 build were not measured here — the CLI reports them at `init` time.
- Whether a Tauri app pointing at a remote `frontendDist` URL survives Play's minimum-functionality review better or worse than a TWA. No policy text distinguishes them; both are judged on content. [unverified]

## Related

- [Technology index](./README.md)
- [Vite CLI Dependencies](./vite-cli-dependencies.md) — which bundler actually produces the `dist/` a shell would embed
- [Pi Packaging Into Your App](./pi-packaging-into-your-app.md) — the same "wrap an existing program" decision, one layer down
- [TWA vs WebView App](./twa-vs-webview-app.md) — the conceptual companion: what the renderer choice decides (cookies, sign-in, push, storage, policy) rather than how to build and ship it

## Changelog

- 2026-12-10 — cross-linked [TWA vs WebView App](./twa-vs-webview-app.md), the conceptual companion that explains what the renderer choice decides.

- 2026-11-26 — created. Read from the live Play policy pages, Bubblewrap README and releases, Tauri v2 config reference, Capacitor 8 docs and Median pricing.
- 2026-11-26 — added §8, the Bubblewrap-versus-raw-Kotlin argument, after measuring Google's own TWA custom-launcher demo (103 non-comment lines) and checking the still-open Play Billing base-plan issue.
