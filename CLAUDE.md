# CLAUDE.md — readup-ios

Guidance for working in this repository. Keep this file current when the structure changes.

## What this is

The Xcode project for the **Readup iOS + macOS apps** (macOS is built from the iOS target via
**Mac Catalyst**). Readup is a social reading app. The app is essentially a **native Swift shell
around a WebView** that loads the Readup web app, plus a native "reader" mode that injects a bundled
JS reader script into fetched article HTML. Swift + `UIKit`/`WebKit`. Licensed AGPL-v3.

The web-side JS bundles injected into WebViews are built in the sibling **readup-web** repo and
copied in here (see "Bundled web builds" below).

## Targets & directory layout

- `IosApp/` — main app target: `AppDelegate.swift`, view controllers
  (`WebAppViewController`, `ArticleViewController`, …), `AppBundleInfo.swift`,
  `Scripts/ScriptUpdater.swift`, the bundled `reader.js`, `Debug.plist`/`Release.plist`,
  `IosApp.entitlements`.
- `ShareExtension/` — iOS share-sheet extension (save-to-Readup): `ShareViewController.swift`,
  bundled `share-extension.js`, `Debug.plist`/`Release.plist`.
- `SafariExtension/` — macOS Safari web extension: native handler + `Resources/` (the browser-
  extension bundle: `manifest.json`, content-scripts, `reader.html`), identical to the
  Chrome/Firefox/Edge builds from readup-web.
- `common/` — main shared Swift library: `SharedBundleInfo.swift` (config accessors),
  `APIServerURLSession.swift`, `SharedCookieStore.swift`, `LocalStorage.swift`,
  `WebViewMessaging/` (WKWebView bridge), models, semantic versioning.
- `Common/` — a **separate, smaller** group of shared models/errors (`Errors.swift`,
  `ProblemDetails.swift`, `Models/`). Distinct from lowercase `common/`.
- `Readup.xcodeproj/` — wires targets, build configs, and which plist each target/config uses.

## WebView model

- **Main app** loads a **remote URL** (`SharedBundleInfo.webServerURL`) in a `WKWebView`:
  `IosApp/ViewControllers/WebAppViewController.swift` → `loadWebApp()` (~line 154) → `loadURL(...)`.
  There is no locally-bundled HTML app build. `prepareURL()` (~lines 25-59) normalizes the URL to
  the configured web-server host, rewrites legacy `reallyread.it`/`readup.com` hosts, and **forces
  `https`** (`components.scheme = "https"`), then appends `clientType`/`appPlatform`/`appVersion`.
- **Reader / share** WebViews do NOT load a remote page: they `loadHTMLString(...)` the fetched
  article HTML and inject a **bundled JS** script (`ArticleViewController.swift`,
  `ShareViewController.swift`). Injection (bundled vs OTA-updated file) lives in
  `common/WebViewMessaging/MessageWebView.swift`.

## Configuration mechanism (server URLs)

Server URLs are **not hardcoded in Swift** — they live in **per-target Info.plists** and are read at
runtime via `Bundle.main.infoDictionary` (`common/SharedBundleInfo.swift`,
`IosApp/AppBundleInfo.swift`). The **Debug vs Release** build configuration is the dev/prod switch,
mapped to plists by `INFOPLIST_FILE` in `Readup.xcodeproj/project.pbxproj`:

- `IosApp/Debug.plist` / `IosApp/Release.plist`
- `ShareExtension/Debug.plist` / `ShareExtension/Release.plist`
- `SafariExtension/Info.plist` — **one file used for both Debug and Release**; currently holds
  **dev** values only (an asymmetry vs the other two targets).

Key plist config keys (per target):

| Key | Meaning |
|---|---|
| `ReadupWebServerURL` | Web app loaded in the main WKWebView |
| `ReadupAPIServerURL` | REST API + analytics/error reporting |
| `ReadupStaticContentServerURL` | Static/CDN host for OTA script updates |
| `ReadupAuthCookieDomain` / `ReadupAuthCookieName` | Auth cookie config |
| `ReadupClientID` | e.g. `ios/app`, `ios/share-extension`, `ios/safari-extension` |
| `Readup*ScriptVersion` | Bundled `reader.js` / `share-extension.js` versions |

Prod defaults: `readup.org` / `api.readup.org` / `static.readup.org` (dev: `*.dev.readup.org`).

**Hosts hardcoded OUTSIDE the plists** (change these too if repointing everything): universal-link
domains in `IosApp/IosApp.entitlements` (`readup.org`, `readup.com`, `reallyread.it`); the
`readup://` custom URL scheme; the `https://readup.org/*` content-script match in
`SafariExtension/Resources/manifest.json`; a legacy cookie-migration URL in
`common/SharedCookieStore.swift`; and `docs.readup.org` error-help links in `Common/Errors.swift`.

## Bundled web builds (from readup-web)

Production JS bundles from readup-web are **committed here** (not a submodule) and injected into
WebViews:

- `IosApp/reader.js` — native reader script (`ArticleViewController`); version pinned by
  `ReadupReaderScriptVersion`.
- `ShareExtension/share-extension.js` — share parser (`ShareViewController`); version
  `ReadupShareExtensionScriptVersion`.
- `SafariExtension/Resources/*` — full browser-extension bundle.

Sync = **manual copy + runtime OTA**: copy the latest `nativeClient/{reader,shareExtension}` build
from readup-web and bump the `Readup*ScriptVersion` plist key; separately, `ScriptUpdater.swift`
checks the static content server (`static[.dev].readup.org/native-client/*`) every ~20 min and
prefers a newer downloaded script over the bundled copy (`MessageWebView.swift`).
