# ChatGPT / Codex Changelog History

English | [简体中文](../zh-CN/codex/README.md) · **Highlight** | [Full Detail](../full/codex/README.md)

Complete multi-platform version index covering **447** unified version entries across `mac`, `win`, `ubuntu`, `ios`, and `android` (**237** in the `26.x` unified Codex/ChatGPT Desktop series + **210** in the `1.x` Mobile & pre-unification macOS series, plus standalone [android-1.2026.300](2026-10-31_android-1.2026.300.md)).

## Five-Platform Coverage Overview

| Platform | Distribution / Package | Tracked Releases | Version Range | Latest Version |
|---|---|---|---|---|
| `mac` | macOS (`ChatGPT.app` / `Codex.app` Sparkle & Cask) | 314 | `1.2024.136` → `26.1215.22330` | [26.1215.22330](2026-12-18_26.1215.22330.md) |
| `win` | Windows (`OpenAI.ChatGPT` / `OpenAI.Codex` MSIX & Winget) | 25 | `26.1013.4894.0` → `26.1215.2850.0` | [26.1215.2850.0](2026-12-18_26.1215.2850.0.md) |
| `ubuntu` | Ubuntu / Debian APT (`chatgpt` `.deb`) | 84 | `26.803.81509` → `26.1215.22330` | [26.1215.22330](2026-12-18_26.1215.22330.md) |
| `ios` | iOS App Store (`com.openai.chat`) | 136 | `1.2024.233` → `1.2026.307` | [1.2026.307](2026-11-09_1.2026.307.md) |
| `android` | Android (`com.openai.chatgpt`) | 139 | `1.0.0016` → `1.2026.342` | [android-1.2026.342](2026-12-13_android-1.2026.342.md) |

## `26.x` Desktop Series (`mac` / `win` / `ubuntu`, Newest → Oldest)

| Version | Platforms | Release Date | Highlights |
|---|---|---|---|
| [26.1215.2850.0](2026-12-18_26.1215.2850.0.md) | `win` | 2026-12-18 | Static Windows `x64` MSIX diff (`26.1212.5555.0 → 26.1215.2850.0`, internal `26.1212.42035` / `42895` → `26.1215.22330` / `43690`, `+5.12` MB MSIX / `+10.78` MB unpacked, `+13 / −0 / 209` changed): major same-day catch-up closing three-platform `22330` parity within `~6.5` hours of macOS/Linux (fixed MSIX promoted `18` s after versioned blob); ends Windows' two-release zero-engine-rebuild streak by upgrading **Codex CLI `0.178.0-alpha.5 → 0.179.0-alpha.5.1`** (`codex.exe` `+5.32` MB, `TimeDateStamp 0x6b1d9c86 → 0x6b2334b2`; `sandbox-service` `−1.23` MB; `sandbox-setup` `+18.9` KB; `code-mode-host` `+504` B; `rg.exe` equal-size rotation); keeps **Chromium `159.0.8154.108`** (Electron `42.3.0`) unchanged in version while shrinking **`chrome.dll` `−3.45` MB** with identical `TimeDateStamp 0x6b2077ac` (`55` `locales/*.pak`, `resources.pak`, and V8 snapshots untouched); updates all `12` top-level `.vite/build/*.js` (`app.asar` `+154.1` KB, `app-server-host.js` `+864.8` KB ≈ `+41.6%`), `64 / 65` `native-menu-locales` (`+native.ssh.remoteJobsUnconfirmed` / `−meetings.tray.listen`), and `windows-account.node` / `windows-updater.node` (macOS-only `Spot.app` / `Skydive.app` absent); full `webview.asar` rebuild (`+9.77` MB, primary chunk `785732.d12e4064ba → 749749.8be22a1a20` `+542.8` KB, entry scripts `6 → 24`, CSP `+app://fs/thread-images/`, closing Win↔macOS `15,227/15,229` & Win↔Linux `15,304/15,306`); adds `13` cross-platform `captchaGuidance` / CUA files, keeps `2` `.mcp.json` unchanged (`server.mjs` `+48` B three-platform identical `d5b5661d…` dropping `developer-message`), bumps `5` app-line plugins to `26.1215.22330` (`browser-service.mjs` `+21.8` KB), and updates `plan` (`0.45.2`) & `visualize` (`1.1.0`) |
| [26.1215.22330](2026-12-18_26.1215.22330.md) | `mac`, `ubuntu` | 2026-12-18 | Static macOS `arm64` & Linux `amd64` diff (`26.1212.42035` / `42895` → `26.1215.22330` / `43690`, Ed25519 & `gpgv` verified): major date-segment-advance release (`+27.31` MB / `+3.80%` macOS `.zip`, `150.30` MB delta ≈ `20.1%`; `+3.81` MB Linux `.deb` / `+12,048` KB `Installed-Size`) ending the three-release zero-engine-rebuild streak by upgrading **Codex CLI `0.178.0-alpha.5 → 0.179.0-alpha.5.1`** (`buildCommit 9776d3c2… → 57b32ed8…`, `+4.95` MB macOS / `+5.91` MB Linux; `rg` rotates on macOS only); bundles macOS-exclusive companion app **`Spot.app`** (`com.openai.sky.app`, `"ChatGPT Dot"`, `86` files / `54.5` MB, `26.1216.1002597`, `LSUIElement: true`, minOS `26.0`), rebuilds `Skydive.app` to `26.1216.1002597` (`−351.5` KB, `3` media assets removed), bumps `Codex Computer Use.app` & four macOS sky-line plugins to `1.0.1002597`, and retires `native/devicecheck.node` + `devicecheck` scripts + gate `586806084`; keeps **Chromium `159.0.8154.108`** (Electron `42.3.0`) unchanged in version while shrinking the main binary in place (`−3.56` MB macOS / `−3.58` MB Linux; Linux `.pak` & snapshots untouched); updates all `12` top-level `.vite/build/*.js` main-process bundles (`app-server-host.js` `+821.1` KB ≈ `+40%`) and `64 / 65` `native-menu-locales` (`+native.ssh.remoteJobsUnconfirmed` / `−meetings.tray.listen`); full `webview.asar` rebuild (`+10.55` MB macOS / `+9.77` MB Linux, `15,218 / 15,220` byte-identical, primary chunk `785732 → 749749`, entry scripts `6 → 24`, CSP adding `app://fs/thread-images/`, static strings for multi-tab app-shell chrome, Dot companion, wallet/credit purchase, Calpico messaging rooms, and `chatgptsci_*` SKUs); keeps `.mcp.json` unchanged (`server.mjs` `+48` B dropping `developer-message`), bumps `@oai/sky 0.8.8` / `@oai/cua 0.2.10` / `@oai/cua-repl 0.1.9` with `captchaGuidance` docs & `browser-service.mjs` (`+21.8` KB), and updates `plan` (`0.45.2`) & `visualize` (`1.1.0`) (shares `22330` line with Windows `26.1215.2850.0`) |
| [26.1212.5555.0](2026-12-17_26.1212.5555.0.md) | `win` | 2026-12-17 | Static Windows `x64` MSIX diff (`26.1212.4238.0 → 26.1212.5555.0`, skipping unlisted `26.1212.5073.0`; internal `26.1212.32238` / `41890` → `26.1212.42035` / `42895`, `+32.9` KB MSIX / `+162.5` KB unpacked, `+1 / −1 / 186` changed): shell-rebuild two-step catch-up closing three-platform `42035` parity (concurrent macOS Sparkle & Linux APT checks confirm both remain byte-identical on `26.1212.42035`); bumps **Chromium `159.0.8154.59 → 159.0.8154.108`** while keeping **Electron `42.3.0`** unchanged (`chrome.dll` `+268.3` KB, `ChatGPT.exe` `−33.3` KB, `7` other size-changed PEs net `−78.3` KB, `5` equal-size PE rebuilds, `resources.pak` `+152` B, both V8 snapshots, `55` `locales/*.pak` `+3.1` KB, `159.0.8154.59.manifest → .108.manifest`; `4` Microsoft redistributables pure re-signs; CA `G 022 [AOC] → G 028 [EOC]`); `app.asar` (`0` B delta, `55` changed) has zero `.js` source changes (`package.json`, `.owl-cjs-cache.json` + `49` regenerated `.owl-cjs-cache` files, `4` `.codex-native-module-build.json`); cumulative `webview.asar` rebuild (`+2,441` B, `+14/−14` renames, `2` HTML pointer diffs, zero CSP changes) aligns primary chunk `785732.d12e4064ba` (`+2,013` B, byte-identical to macOS `42035`) with renumbered `903295 → 735515` (`−858` B), absorbs `41233`'s `grpc_event` telemetry expansion (`+7` / `4` primary chunk; `+6` / `5` full tree; `7` other sets identical), adds `42035`'s sole code change `getMenuPortalContainer` preparatory hook in `832345` (`+421` B, provider unbundled), and closes Win↔macOS `15,104/15,106` & Win↔Linux `15,123/15,125`; zero engine rebuild for Codex CLI (`0.178.0-alpha.5`, `buildCommit 9776d3c2…`, second consecutive shipped Windows MSIX / fourth desktop wave) and zero MCP (`9` tools, `server.mjs` `167be62c…`) or `@oai` version/doc changes |
| [26.1212.42035](2026-12-16_26.1212.42035.md) | `mac`, `ubuntu` | 2026-12-16 | Static macOS `arm64` & Linux `amd64` diff (`26.1212.41233` / `42490` → `26.1212.42035` / `42895`, Ed25519 & `gpgv` verified; intermediate macOS `appcast.xml` entry `26.1212.41730` / `42668` not unpacked): shell-rebuild synchronized release bumping **Chromium `159.0.8154.59 → 159.0.8154.108`** (first substantive Chromium version change since `26.1209.21055`, `+846` upstream `8154` commits) while keeping **Electron `42.3.0`** unchanged; macOS renames `Codex Framework` (`+280 / −280`) and rebuilds the main binary (`+429.2` KB, full `.zip` `+185.7` KB, Sparkle delta `22.93` MB ≈ `3.19%`), Linux rebuilds `ChatGPT` (`+69.6` KB), `4` libs, `resources.pak`, `55` `locales/*.pak`, crashpad, and V8 snapshots (`.deb` `−7.4` KB / `+72` KB `Installed-Size`); main-process JS source is byte-unchanged (`app.asar` `+4` B macOS / `0` B Linux, `53` changed = `package.json`, `.codex-native-module-build.json` ×2, and `49` regenerated `.owl-cjs-cache` files + index); `webview.asar` (`+421` B on both platforms, `15,091 / 15,093` byte-identical for the third consecutive release) keeps all `8` string sets (including `grpc_event`) identical, with sole true code change `getMenuPortalContainer?.()` preparatory hook in `832345` (`+421` B, provider unbundled); third consecutive zero-engine-rebuild release for Codex CLI (`0.178.0-alpha.5`), with `Skydive.app`, `Codex Computer Use.app`, `cua_node` deps, and MCP (`9` tools, `server.mjs`) byte-unchanged (`browser-service.mjs` version literals only; Windows Store pointer jumped to `26.1212.5555.0`/`42035`, skipping unlisted `5073.0`, CDN MSIX 404) |
| [26.1212.41233](2026-12-16_26.1212.41233.md) | `mac`, `ubuntu` | 2026-12-16 | Static macOS `arm64` & Linux `amd64` diff (`26.1212.32238` / `41890` → `26.1212.41233` / `42490`, Ed25519 & `gpgv` verified): minimal synchronized release (`+5,577` B / `+0.0008%` macOS `.zip`, `2.85` MB delta ≈ `0.40%`; `−12,468` B Linux `.deb` / `+2` KB `Installed-Size`; zero file additions/removals on either platform, `132` changed macOS / `21` Linux with zero binary changes across the Linux `.deb`); sole substantive change is renderer telemetry expansion in `webview.asar` (`+2,020` B on both platforms, `15,091 / 15,093` shared paths byte-identical macOS↔Linux, primary chunk `785732` `+2,013` B, one renumbered chunk `903295 → 735515` `−858` B, zero CSP changes) with all `7` non-telemetry string sets unchanged even in occurrence count and **`+11` `grpc_event` names** spanning Artifacts (`artifact_session`, `codex_artifacts`, `execute_artifact_code`, `inspect_artifact`), Spaces Sheets / Office (`create_presentation`, `create_spaces_sheet`, `create_spreadsheet`, `import_spaces_sheet`), Desktop Routing (`desktop_routing_calls`, `desktop_routing_turn`), and Voice Chat (`voice_chat`); `app.asar` completely frozen (`0` B delta, sole changed file = `package.json` version/build lines, all `65` `native-menu-locales` unchanged); second consecutive zero-rebuild release for Codex CLI (`0.178.0-alpha.5`) and Chromium (`159.0.8154.59`), with macOS-exclusive `Skydive.app` / `Codex Computer Use.app` / `computer-*` plugins (`1.0.1002552`), `@oai/cua` / `@oai/cua-repl` docs, and MCP (`9` tools, `server.mjs`) all byte-unchanged (`browser-service.mjs` `2` version literals only; Windows Store pointer switched to `26.1212.5073.0`/`41233`, CDN MSIX 404) |
| [26.1212.4238.0](2026-12-15_26.1212.4238.0.md) | `win` | 2026-12-15 | Static Windows `x64` MSIX diff (`26.1212.2500.0 → 26.1212.4238.0`, internal `26.1212.21740` / `41015` → `26.1212.32238` / `41890`, `+457.4` KB MSIX / `+387.4` KB unpacked, zero file additions/removals, `129` changed): small catch-up release closing three-platform `32238` parity (concurrent macOS Sparkle & Linux APT checks confirm both remain byte-identical on `26.1212.32238`); first complete zero-binary-rebuild release on Windows — all `6` Codex/rg PE engines (`0.178.0-alpha.5`, `buildCommit 9776d3c2…`, identical `TimeDateStamp`/`.text`) and all `19` Chromium `159.0.8154.59` shell PEs (`chrome.dll` returning to pure re-sign, CA `G 024 [AOC] → G 022 [AOC]`) undergo pure Authenticode re-signing; `app.asar` (`−3,689` B, matching macOS/Linux) has zero main-process JS changes — removing `sidebarFeatureNavigation.space.newPage` across all `65` `native-menu-locales` with copy polish + refreshing `4` `.codex-native-module-build.json` SHA-256 manifests (macOS-only `Skydive.app` & `Codex Computer Use.app` `1002552` rebuilds absent on Windows); light `webview.asar` rebuild (`+391.3` KB, `+10` files, primary chunk `785732.dc176e03e0` `+637` B byte-identical to macOS `32238`, all `8` primary-chunk sets equal, full-tree `data-*` model-picker power-slider orbit/lenses attributes `+5` & telemetry `burst_canceled`/`persistent_mode`, zero CSP changes, closing Win↔macOS `15,104/15,106` & Win↔Linux `15,123/15,125`); updates `@oai/cua` (`read_core` removing CAPTCHA addendum & `CONFIRMATION_ADDENDUM`) and `@oai/cua-repl` instructions to run `await cua.rewriteDocumentation()` on model change announcements; zero MCP changes (`9` tools, `server.mjs` three-platform identical SHA-256 `167be62c…`) |
| [26.1212.32238](2026-12-15_26.1212.32238.md) | `mac`, `ubuntu` | 2026-12-15 | Static macOS `arm64` & Linux `amd64` diff (`26.1212.21740` / `41015` → `26.1212.32238` / `41890`, Ed25519 & `gpgv` verified): small synchronized release (`+525.9` KB macOS `.zip`, `55.5` MB delta ≈ `7.7%`; `+765.0` KB Linux `.deb` / `+378` KB `Installed-Size`; zero bundle additions/removals on either platform) rebuilding macOS-exclusive companion app `Skydive.app` (`26.1213.1002518 → 26.1214.1002552`, `MacOS/Skydive` `+71.2` KB, refreshed `DockArtwork` plists & icons) alongside lockstep `1002552` bumps for `Codex Computer Use.app` and the four macOS-only `computer-*` plugins; removes `sidebarFeatureNavigation.space.newPage` across all `65` `native-menu-locales` and polishes update/About/recovery/quit copy with zero main-process JS code changes (`app.asar` `−3,689` B on both platforms); light `webview.asar` rebuild keeping primary chunk `785732` (`+637` B, all `8` primary-chunk sets equal; `15,091/15,093` shared paths byte-identical macOS↔Linux), adding full-tree `data-*` model-picker power-slider orbit/lenses attributes (`+5`) and telemetry events (`burst_canceled`/`persistent_mode`) with zero CSP changes; updates `@oai/cua` documentation emission and `@oai/cua-repl` instructions to run `await cua.rewriteDocumentation()` on model change announcements; zero Codex CLI (`0.178.0-alpha.5`), Electron/Chromium (`159.0.8154.59`), or MCP functional changes (Windows Store pointer switched to `26.1212.4238.0`/`32238`, CDN MSIX 404) |
| [26.1212.2500.0](2026-12-15_26.1212.2500.0.md) | `win` | 2026-12-15 | Static Windows `x64` MSIX diff (`26.1209.5187.0 → 26.1212.2500.0`, internal `26.1209.41427` / `40556` → `26.1212.21740` / `41015`, `+2.38` MB MSIX / `+3.37` MB unpacked, `+217 / −24 / 270` changed): medium-large catch-up release closing three-platform `21740` parity (concurrent macOS Sparkle & Linux APT checks confirm both remain byte-identical on `26.1212.21740`); brings local PDF/XLSX stack (`cmaps/` ×169 + `standard_fonts/` ×16 + `unpdf`/`ssf`/`sax` + `document-search-worker.js` `65.2` KB → `1.78` MB) and overhauls `visualize` plugin (`−19` `charts/*` → `components/*` ×9 + `acorn.mjs`/`check.mjs`/`save.py`; macOS-only `Skydive.app` & four `1.0.1002518` plugins absent); shifts all `5` Codex PE engines to `0.177.4 → 0.178.0-alpha.5` (`codex.exe` `+11.09` MB, `buildCommit 50c90d2e… → 9776d3c2…`, zero new built-in tools) alongside Chromium `159.0.8154.59` same-version rebuilds (`chrome.dll` `+28.2` KB, `libEGL.dll` `−8` B; `16` pure re-signs, CA `G 028 [EOC] → G 024 [AOC]`); adds MCP tool `create_side_chat` (`approval_mode: "prompt"`) with `server.mjs` (`+3.4` KB, six-channel `renderModelContext` encoder) re-converging to three-platform identical SHA-256 `167be62c…`; full `webview.asar` rebuild (`+210` files, primary chunk `448563 → 785732.4ce485c45f` `+453.9` KB byte-identical to macOS `21740`, entry `5 → 6`, three-platform identical `_octane/data-worker.js`, dropping `wss://realtime.*.com/phone` CSP, `grpc_event +214/−83`, closing Win↔macOS `15,079/15,081` & Win↔Linux `15,113/15,115`); expands `app.asar` (`+1.90` MB, `codex_desktop:*` IPC `18 ↔ 18`, cloud environments protobuf, `codex-app-{turn-metadata,sidebar-sync}` without `codex-app-skydive`, `65` menu locales) and consolidates `cua_node` `sharp 0.35.6` (`−12.38` MB, `bin/node_repl.exe` `−13.18` MB, `@oai/sky 0.8.6`) |
| [26.1212.21740](2026-12-15_26.1212.21740.md) | `mac`, `ubuntu` | 2026-12-15 | Static macOS `arm64` & Linux `amd64` diff (`26.1209.41427` / `40556` → `26.1212.21740` / `41015`, Ed25519 & `gpgv` verified): medium-large release (`+30.4` MB macOS `.zip`, `174.4` MB delta ≈ `24.3%`; `+1.36` MB Linux `.deb` / `+16` MB `Installed-Size`) bundling macOS-exclusive companion app `Skydive.app` (`42` files, `com.openai.sky.dive` `26.1213.1002518`, `LiveKitWebRTC.framework`, `SkydiveHelper.plist` LaunchAgent, paired with `codex-app-skydive` RPC while retiring `native-companion`); adds local PDF/XLSX stack (`cmaps/` ×169 + `standard_fonts/` ×16 + `unpdf`/`ssf`/`sax`) and overhauls `visualize` plugin (`−19` single-chart docs → modular `components/*` + `acorn.mjs`/`check.mjs`/`save.py`); shifts Codex CLI engine to alpha line `0.177.4 → 0.178.0-alpha.5` (`+6.3` MB macOS / `+7.5` MB Linux, `buildCommit 50c90d2e… → 9776d3c2…`, zero new top-level built-in tools; Chromium `159.0.8154.59` same-version shell rebuild); adds MCP tool `create_side_chat` (`approval_mode: "prompt"`) and `server.mjs` model-context encoder (`+3.4` KB); expands `app.asar` (`+7.0%`/`+6.8%`) with `projectTurnMetadata` (module `335`), rebuilt `AsbRpcClient`/`PortalProtocol` (`584 → 428`), and `codex-app-{turn-metadata,sidebar-sync}` RPCs; full `webview.asar` rebuild (`15,066/15,068` shared paths byte-identical, primary chunk `448563 → 785732` `+5.1%`, `workers/` `5` audio worklets, `_octane/data-worker.js`, `33` `System.*` `.NET WASM` assemblies, dropping `wss://realtime.*.com/phone` CSP, `grpc_event +214/−83`); bumps `@oai/sky 0.8.6`, Node `v24.24.0`, and `sharp 0.35.6` (Windows Store pointer switched to `26.1212.2500.0`/`21740`, CDN MSIX 404) |
| [26.1209.5187.0](2026-12-13_26.1209.5187.0.md) | `win` | 2026-12-13 | Static Windows `x64` MSIX diff (`26.1209.4107.0 → 26.1209.5187.0`, internal `26.1209.32027` / `39845` → `26.1209.41427` / `40556`, `+56.5` KB MSIX / `+418.9` KB unpacked, zero file additions/removals, `123` changed): synchronized small-patch release rebuilding all `5` Codex PE engines `0.177.3 → 0.177.4` (`codex.exe` `+391.2` KB, `sandbox-service` `+28.2` KB, `code-mode-host` `−6.1` KB, `buildCommit 58a34cde… → 50c90d2e…`, zero built-in tool changes) while keeping Chromium unchanged at `159.0.8154.59` (`18` shell PEs pure re-signs, CA `G 026 [EOC] → G 028 [EOC]`); moves `codex_onboarding` & `workspace_lookup_result` out of primary chunk `448563.52dbe3f1e8` (`−1,756` B, byte-identical to macOS `41427`; closing three-platform `41427` parity: Win↔macOS `14,920/14,921`, Win↔Linux `14,903/14,905`) into three async chunks (`942151`, `968828`, renumbered `295540 → 896463`, `+2.2` KB each) with `hideFirstNewThreadOnboardingPromos` on `"/"`; adds main-process global-state key `local-work-originator-cutoff-at-ms` (`early-bootstrap-868` `+137` B / `916` `+169` B) and work-mode `defaultToEveryday` (`STEPS_PROSE` fallback, mirrored in renderer `925098` `+68` B); keeps MCP, skills, and `cua_node` versions unchanged |
| [26.1209.41427](2026-12-13_26.1209.41427.md) | `mac`, `ubuntu` | 2026-12-13 | Static macOS `arm64` & Linux `amd64` diff (`26.1209.32027` / `39845` → `26.1209.41427` / `40556`, Ed25519 & `gpgv` verified): synchronized small-to-medium patch wave (`+168.3` KB macOS `.zip`, `26.79` MB delta ≈ `3.9%`; `+92.8` KB Linux `.deb`; zero file additions/removals) closing the Sparkle `41427 ↔ 40556` version-vs.-build split and upgrading Codex CLI engine `0.177.3 → 0.177.4` (`buildCommit 58a34cde… → 50c90d2e…`, zero built-in tool changes; Chromium pinned at `159.0.8154.59`); moves `codex_onboarding` & `workspace_lookup_result` out of primary chunk `448563` (`−1,756` B; `14,903/14,905` shared `webview.asar` paths byte-identical macOS↔Linux) into three async chunks (`942151`, `968828`, renumbered `295540 → 896463`, `+2.2` KB each) with outcome-based onboarding telemetry and `hideFirstNewThreadOnboardingPromos` on `"/"`; adds main-process global-state key `local-work-originator-cutoff-at-ms` (`early-bootstrap-868` `+137` B / `916` `+169` B) and work-mode `defaultToEveryday` (`STEPS_PROSE` fallback, mirrored in renderer `925098` `+68` B); keeps MCP (`server.mjs` & `.mcp.json`), skills, and `cua_node` versions unchanged |
| [26.1209.4107.0](2026-12-13_26.1209.4107.0.md) | `win` | 2026-12-13 | Static Windows `x64` MSIX diff (`26.1209.2770.0 → 26.1209.4107.0`, internal `26.1209.22210` / `38863` → `26.1209.32027` / `39845`, `+80.9` KB MSIX / `+124.4` KB unpacked, zero file additions/removals, `123` changed): synchronized small-patch catch-up rebuilding all `5` Codex PE engines `0.177.1 → 0.177.3` (skipping `0.177.2`, `codex.exe` `+95.2` KB, zero net built-in tool changes) while keeping Chromium unchanged at `159.0.8154.59` (`18` shell PEs pure re-signs, CA `G 022 [AOC] → G 026 [EOC]`); adds renderer DeviceCheck fallback surface (Statsig gate `586806084` = `deviceCheckFallbackEnabled()`, `devicecheck_native_unavailable`/`devicecheck_unsupported_device` mirrored in main bundle `916` `+482` B) and `usage_based` seat recognition in primary chunk `448563.33b4b6548c` (`+10,175` B, byte-identical to macOS `32027`; closing three-platform `32027` parity: Win↔macOS `14,918/14,920`, Win↔Linux `14,903/14,905`); adds main-process SQLite migration `20261212005100` (`local_thread_catalog.originator TEXT` + local sync-state/checkpoint reset); keeps MCP, skills, and `cua_node` versions unchanged (concurrent probes observe next `26.1209.41427` line listed on macOS/Linux and `windows-store-update.json` at `5187.0` with CDN MSIX 404, not analyzed here) |
| [26.1209.32027](2026-12-12_26.1209.32027.md) | `mac`, `ubuntu` | 2026-12-12 | Static macOS `arm64` & Linux `amd64` diff (`26.1209.22210` / `38863` → `26.1209.32027` / `39845`, Ed25519 & `gpgv` verified): synchronized small-patch wave (`+51.0` KB macOS `.zip`, `19.98` MB delta ≈ `2.9%`; `+90.0` KB Linux `.deb`; zero file additions/removals) upgrading Codex CLI engine `0.177.1 → 0.177.3` (skipping `0.177.2`, `buildCommit 68bee04c… → 58a34cde…`, zero built-in tool changes; Chromium pinned at `159.0.8154.59`); adds renderer DeviceCheck fallback & cooldown retry surface (Statsig gate `586806084` = `deviceCheckFallbackEnabled()`, `retryDeviceCheckAt`/`deviceCheckCoolingDown()`, structured `devicecheck_*` error taxonomy mirrored in main bundle `916` `+481` B) and `usage_based` seat_type recognition in primary chunk `448563` (`+10,175` B; `14,903/14,905` shared `webview.asar` paths byte-identical macOS↔Linux); adds main-process SQLite migration `20261212005100_add_local_thread_catalog_originator` adding `originator TEXT` to `local_thread_catalog` across three isomorphic files with local sync-state reset; keeps MCP (`server.mjs` & `.mcp.json`), skills, and `cua_node` versions unchanged (Windows Store pointer switched to `26.1209.4107.0` / `32027`, CDN MSIX 404) |
| [26.1209.2770.0](2026-12-12_26.1209.2770.0.md) | `win` | 2026-12-12 | Static Windows `x64` MSIX diff (`26.1209.2433.0 → 26.1209.2770.0`, internal `26.1209.21633` / `38623` → `26.1209.22210` / `38863`, `−42.1` KB MSIX / `−65.6` KB unpacked, zero file additions/removals, `123` changed): synchronized small-patch wave graduating all `5` Codex PE engines from pre-release to stable (`0.177.0-alpha.2.1 → 0.177.1`, `codex.exe` `−78.3` KB, zero built-in tool changes) while keeping Chromium unchanged at `159.0.8154.59` (`18` shell PEs pure re-signs, CA `G 023 → G 022 [AOC]`); adds `getRequestAuthenticatedPrincipal("transport") → getConnectedTransportPrincipal()` in `app-server-host.js` (`+373` B) + three `app-server-host-240` pagination/resume guards, adds `+activity_label` token-usage telemetry fallback in primary chunk `448563.6989a96064` (`+688` B, byte-identical to macOS `22210`; closing three-platform `22210` parity: Win↔macOS `14,920/14,921`, Win↔Linux `14,903/14,905`), and keeps MCP, skills, and `cua_node` versions unchanged |
| [26.1209.22210](2026-12-12_26.1209.22210.md) | `mac`, `ubuntu` | 2026-12-12 | Static macOS `arm64` & Linux `amd64` diff (`26.1209.21633` / `38623` → `26.1209.22210` / `38863`, Ed25519 & `gpgv` verified): synchronized small-patch wave (`+8.8` KB macOS `.zip`, `19.9` MB delta ≈ `2.9%`; `−1.8` KB Linux `.deb`; zero file additions/removals) whose sole structural change is promoting Codex CLI engine from pre-release to stable (`0.177.0-alpha.2.1 → 0.177.1`, rebuilt on both platforms with `CodexCLI.app` refreshed on macOS and zero built-in tool changes; Chromium unchanged at `159.0.8154.59`); adds transport-scoped authenticated principal (`getRequestAuthenticatedPrincipal("transport") → getConnectedTransportPrincipal()`) plus three `app-server-host-691` pagination/resume guards in main process, adds a single `+activity_label` token-usage telemetry label fallback in primary renderer chunk `448563` (`+688` B, `14,903/14,905` shared `webview.asar` paths byte-identical macOS↔Linux), and keeps MCP (`server.mjs` & `.mcp.json`), skills, and `cua_node` versions unchanged |
| [26.1209.2433.0](2026-12-11_26.1209.2433.0.md) | `win` | 2026-12-11 | Static Windows `x64` MSIX diff (`26.1201.5006.0` → `26.1209.2433.0`, internal `26.1201.41126` / `33981` → `26.1209.21633` / `38623`, superseding unlisted `2095.0`/`21055`): major two-cycle catch-up (`+45.8` MB MSIX / `+82.0` MB unpacked) upgrading all `5` Codex PE engines `0.174.0-alpha.17 → 0.177.0-alpha.2.1` (`codex.exe` `+2.96%`) & Chromium `158.0.8127.108 → 159.0.8154.59` (`12` rebuilt PEs + `55` `locales/*.pak`; CA `G 028 [EOC] → G 023 [AOC]`), shipping `native/browser-use-peer-authorization.node` on Windows for the first time, halving main-process `codex_desktop:*` IPC (`30 → 18`, matching Linux) while backfilling `app-data.js` & `document-search-worker.js`, rebuilding `webview.asar` `+64.2` MB (`+graphics-prewarmer.html`, Sentinel CSP, closing three-platform `21633` convergence: Win↔macOS `14,920/14,921` & Win↔Linux `14,903/14,905` byte-identical), adding `CODEX_MCP_PARENT_BINDING_ID` to Windows `.mcp.json` for the first time (+`server.mjs` three-platform byte-identical, `−desktop-review`, reworked `hatch-pet`), and aligning `cua_node` across all three platforms |
| [26.1209.21633](2026-12-11_26.1209.21633.md) | `mac` | 2026-12-11 | Static macOS `arm64` diff (`26.1209.21055` / `38415` → `26.1209.21633` / `38623`, Ed25519 verified): small alignment patch (`+9.82` MB `.zip`, `10.3` MB delta ≈ `1.5%`) closing the macOS / Linux version split (`14,903/14,905` shared `webview.asar` files byte-identical to Linux `21633`; Linux APT confirmed unchanged on `21633`), restoring the full `plugin-signatures/openai-bundled/` tree (`+37` files, reversing `21055` removal to match Linux), updating primary chunk `448563` `+1,768` B (`+local-computer-disabled`, `+location-unavailable`, `−persistent-mode-tip-seen-v1` aligning macOS/Linux persistence sets), and leaving Codex engine (`0.177.0-alpha.2.1`), Chromium (`159.0.8154.59`), `cua_node`, main process, and MCP tools functionally unchanged under `121` equal-size batch re-signs |
| [26.1209.21055](2026-12-11_26.1209.21055.md) / `26.1209.21633` (`ubuntu`) | `mac`, `ubuntu` | 2026-12-11 | Static macOS `arm64` & Linux `amd64` diff (`26.1204.51411` → macOS `26.1209.21055` / Linux `26.1209.21633`, build `38415`, first cross-platform version divergence with isomorphic same-source build): major release (`+12.7` MB macOS `.zip`, `182.0` MB delta; `+23.3` MB Linux `.deb`) upgrading Chromium `158.0.8127.108 → 159.0.8154.59` (full Linux shell + `55` `locales/*.pak`, macOS `Codex Framework` retiring `PrivacySandboxAttestationsPreloaded`) & Codex CLI `0.176.0-alpha.10 → 0.177.0-alpha.2.1` (`+2.4%` macOS / `+2.25%` Linux), halving main-process `codex_desktop:*` IPC (`32 → 18`, `−15 / +1` `+connect-browser-page`, renderer `+app-server-window-port`) and retiring legacy event families, adding persistent `document-search-worker.js` (`65.2` KB local full-text search; lazy extractor chunk absent from `app.asar`), rebuilding `webview.asar` `+35.7` MB (`14,591/14,594` byte-identical macOS↔Linux; Sentinel CSP/tokens across `3` HTMLs, `codex-app-octane-shell` → numeric gates + `data-octane-*`, `617`-file `orbit-character` pack, `.NET WASM` rebuild, model slugs `57 → 55`), updating `codex_app` `.mcp.json` (`−omit_tools_from`, `+CODEX_APP_TOOLS_CALLER_HOST_ID`) & `server.mjs` `+12.3` KB (`heartbeat` + `cron` automation; net MCP tool-set delta inconclusive statically pending `tools/list`), removing `desktop-review`, reworking `hatch-pet` (`+19 / −9`), bumping `@oai/sky 0.8.5` / `plan 0.44.1` / `visualize 1.0.132`, and splitting `plugin-signatures` (removed on macOS, retained/re-signed on Linux; Windows Store pointer switched to `26.1209.2095.0` / `21055`, CDN MSIX 404) |
| [26.1204.51411](2026-12-09_26.1204.51411.md) | `mac`, `ubuntu` | 2026-12-09 | Static macOS `arm64` & Linux `amd64` diff (`26.1201.41126` → `26.1204.51411`, build `36969`): medium-sized release reversing shrinkage (`+16.6` MB macOS `.zip`, `123.6` MB delta; `+16.7` MB Linux `.deb`) upgrading Codex engine `0.174.0-alpha.17 → 0.176.0-alpha.10` (skipping `0.175`) with a targeted same-version Chromium `158.0.8127.108` rebuild (`0` `.pak`/snapshot changes), expanding `webview.asar` by `+28.5` MB (`42`-language local dictation `.dict` dictionaries + `en_US.trie.gz`, `13` business-upgrade `.glb` 3D models, `graphics-prewarmer.html`, `1.65` MB root CSS, `agent-live.mp4`, `trusted-access` AWS PDF; `codex-app-octane-shell` + `data-octane-*`, `chatgpt-meetings`; pruning `11` internal `-priority`/`-ultrafast`/`-wm` model slugs `68 → 57`), adding `app-data.js` UtilityProcess host + `connect-app-data-worker` & `record-meeting-click` IPCs (`30 → 32`), zero MCP tool changes (`server.mjs` `+14` B opening sentence `"Schedule reminders and automations."`), unifying `9` app-line plugins onto `26.1204.51411` (`visualize` `1.0.131`), and rebounding `cua_node` (`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.3`; Windows remains on `26.1201.5006.0`) |
| [26.1201.5006.0](2026-12-05_26.1201.5006.0.md) | `win` | 2026-12-05 | Static Windows `x64` MSIX diff (`26.1123.13983.0` → `26.1201.5006.0`, internal `26.1123.101703` → `26.1201.41126` / build `33981`): major release (`−8.0` MB MSIX / `−25.6` MB unpacked) bringing Windows to `41126` parity with all `5` Codex PE engines upgraded `0.173.0-alpha.4.1 → 0.174.0-alpha.17` (`−26.6` MB combined), Chromium `158.0.8127.89 → .108` shell rebuild (`14` PEs + `53` `locales/*.pak`), first net MCP tool addition (`+set_thread_speed` in `codex-app-tools`, confirmed plugin-only) + `desktop-review` skill, new `runtime-probe-worker`/`windows-appshot-worker`, `computer-use-app-icons.node` rebuild, and full `webview.asar` rebuild closing three-platform parity (`14,496/14,497` Win↔macOS & `14,479/14,481` Win↔Linux byte-identical; macOS/Linux remain on `26.1201.41126`) |
| [26.1201.41126](2026-12-05_26.1201.41126.md) | `mac`, `ubuntu` | 2026-12-05 | Static macOS `arm64` & Linux `amd64` diff (`26.1123.101703` → `26.1201.41126`, build `33981`): major release (`169.6` MB macOS delta, `−6.3` MB Linux `.deb`) upgrading Codex engine `0.173.0-alpha.4.1 → 0.174.0-alpha.17` & rebuilding Chromium `158.0.8127.89 → .108`, adding the first net MCP tool (`+set_thread_speed` in `codex-app-tools` with `CODEX_MCP_PARENT_BINDING_ID=app-tools-v1`) + new `desktop-review` Agent skill, introducing `runtime-probe-worker`/`windows-appshot-worker` & Linux-exclusive `native/browser-use-peer-authorization.node`, updating `65` menu locales (`managedConfig.signIn`, `native.ssh`), and rebuilding `webview.asar` (primary chunk `−14.7%`, `581` simulation JSONs → `.codex-gzip`, `−gpt-6-instant`) |
| [26.1123.101703](2026-12-03_26.1123.101703.md) | `mac`, `ubuntu` | 2026-12-03 | Static macOS `arm64` & Linux `amd64` diff (`26.1123.92249` → `26.1123.101703`, build `33106`): small renderer-only patch (`2.88` MB macOS delta, `−7.5` KB Linux `.deb`, zero file additions/removals) shipping the same four task/activity panel updates as Windows `13983.0` (date-grouped non-collapsible headers, `automation_id` visible under `hide_scheduled`, activity pill `isActiveSidebar`, personal-dot setup refactor); closes three-platform `webview.asar` parity (`14,517/14,517` byte-identical between Win `13983.0` & macOS `101703`, isolating the `4` B macOS/Linux primary-chunk delta to `,U:o`) while keeping main process, `65` locales, MCP tools, Codex engine (`0.173.0-alpha.4.1`), and Chromium (`158.0.8127.89`) unchanged |
| [26.1123.13983.0](2026-12-03_26.1123.13983.0.md) | `win` | 2026-12-03 | Static Windows `x64` MSIX diff (`26.1123.12889.0` → `26.1123.13983.0`, internal `26.1123.92249` → `26.1123.101703` / build `33106`): small renderer-only patch (`−9.2` KB MSIX, `122` changed / `0` added / `0` removed) replacing collapsible activity panel headers with date-grouped headings, showing scheduled (`automation_id`) tasks under `hide_scheduled`, adding `isActiveSidebar` on the activity pill, refactoring personal-dot setup preparation, and keeping main process, `65` locales, MCP tools, Codex engines (`0.173.0-alpha.4.1`), and Chromium (`158.0.8127.89`) functionally unchanged |
| [26.1123.12889.0](2026-12-03_26.1123.12889.0.md) | `win` | 2026-12-03 | Static Windows `x64` MSIX diff (`26.1120.6357.0` → `26.1123.12889.0`, internal `26.1120.50957` → `26.1123.92249` / build `32874`): splits renderer into `webview.asar` (`app.asar` `−93.7%`, dual-entry `ChatGPT.exe` `.rsrc` integrity), upgrades PE engines `0.171.0-alpha.13.2 → 0.173.0-alpha.4.1` with crate pruning (`−39.5` MB) & `cua_node` deduplication (`−57.4` MB; `−99.6` MB unpacked), merges `50957 → 91003 → 92249` semantics (`dot_cua_confirmation_policy`, `/dots` `message_id`, `gpt-instant-fallback`, zero MCP changes), adds `windows-account.node` `observeWallpaperChanges` (`wallpaper tint preview`), and rebuilds `chrome.dll` with an ANGLE patch (`158.0.8127.89`) |
| [26.1123.92249](2026-12-02_26.1123.92249.md) | `mac`, `ubuntu` | 2026-12-02 | Static macOS `arm64` & Linux `amd64` diff (`26.1123.91003` → `26.1123.92249`, build `32874`): small patch (`5.3` MB macOS delta, zero file additions/removals on both platforms) wiring `dot_cua_confirmation_policy` (`append_dot_policy` in `cua_node`, `gpt-next` exempt, `aeon` SKU coverage), adding optional `message_id` on `/dots` deep links across entry and three workers, removing `codex/desktopIabPreview`, restoring cross-platform byte parity for `early-bootstrap-916`, and keeping Codex engine (`0.173.0-alpha.4.1`), Chromium (`158.0.8127.89`), renderer semantics, and MCP tools unchanged |
| [26.1123.91003](2026-12-02_26.1123.91003.md) | `mac` | 2026-12-02 | Static macOS `arm64` diff (`26.1120.50957` → `26.1123.91003`, build `32706`): splits renderer into new `webview.asar` (`app.asar` `−93.7%`, dual-entry `ElectronAsarIntegrity`), upgrades Codex engine `0.171.0-alpha.13.2 → 0.173.0-alpha.4.1` (Chromium unchanged at `158.0.8127.89`), adds `codex_desktop_idle_updates_default_on` / `client-session` lifecycle / `gpt-instant-fallback`, retires `copy-conversation-path`, and keeps the MCP tool surface unchanged |
| [26.1111.2228.0](2026-11-14_26.1111.2228.0.md) | `win` | 2026-11-14 | Static MSIX diff (internal `26.1111.21308` line): MSIX `StartupTask` manifest default `Enabled="true" → "false"`, Codex engine `0.169.0-alpha.11.1` & Chromium `157.0.8103.78`, MCP Apps Web Worker/WebSocket preloads, Windows `window3` automation API, and gated/string-level skill import, Cloud Previews & Worktrees |
| [26.1111.21308](2026-11-13_26.1111.21308.md) | `mac`, `ubuntu` | 2026-11-13 | Claude Code & Cursor skill import, Cloud Previews, expanded Git Worktree settings/modals, automation run inbox, Global Search & Spaces, Web Worker MCP Apps, and lazy local MCP startup |
| [26.1106.51428](2026-11-11_26.1106.51428.md) | `mac`, `ubuntu` | 2026-11-11 | Multi-account switching with seamless transition screen, Code Review PR pinning, Pages collaborative docs, in-image text editing, wide-mode charts, and gpt-5-t-mini support |
| [26.1106.6628.0](2026-11-11_26.1106.6628.0.md) | `win` | 2026-11-11 | `TODO` (`win`) — _highlights pending_ |
| [26.1103.7773.0](2026-11-10_26.1103.7773.0.md) | `win` | 2026-11-10 | `TODO` (`win`) — _highlights pending_ |
| [26.1103.60933](2026-11-09_26.1103.60933.md) | `mac`, `ubuntu` | 2026-11-09 | Safer multi-account sidebar state sync, clearer composer enterprise policy notices, Page/artifact text annotations, and thread deletion confirmation |
| [26.1103.41825](2026-11-07_26.1103.41825.md) | `mac` | 2026-11-07 | `TODO` (`mac`) — _highlights pending_ |
| [26.1103.4239.0](2026-11-07_26.1103.4239.0.md) | `win` | 2026-11-07 | `TODO` (`win`) — _highlights pending_ |
| [26.1103.32239](2026-11-06_26.1103.32239.md) | `mac`, `ubuntu` | 2026-11-06 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.1103.3517.0](2026-11-06_26.1103.3517.0.md) | `win` | 2026-11-06 | `TODO` (`win`) — _highlights pending_ |
| [26.1103.31037](2026-11-05_26.1103.31037.md) | `mac`, `ubuntu` | 2026-11-05 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.1029.70936](2026-11-04_26.1029.70936.md) | `mac` | 2026-11-04 | `TODO` (`mac`) — _highlights pending_ |
| [26.1029.7803.0](2026-11-04_26.1029.7803.0.md) | `win` | 2026-11-04 | `TODO` (`win`) — _highlights pending_ |
| [26.1029.61003](2026-11-03_26.1029.61003.md) | `mac`, `ubuntu` | 2026-11-03 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.1027.6604.0](2026-11-03_26.1027.6604.0.md) | `win` | 2026-11-03 | `TODO` (`win`) — _highlights pending_ |
| [26.1027.61615](2026-11-02_26.1027.61615.md) | `mac` | 2026-11-02 | `TODO` (`mac`) — _highlights pending_ |
| [26.1027.51404](2026-10-31_26.1027.51404.md) | `mac`, `ubuntu` | 2026-10-31 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.1027.3384.0](2026-10-30_26.1027.3384.0.md) | `win` | 2026-10-30 | `TODO` (`win`) — _highlights pending_ |
| [26.1027.30824](2026-10-29_26.1027.30824.md) | `mac`, `ubuntu` | 2026-10-29 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.1023.6621.0](2026-10-29_26.1023.6621.0.md) | `win` | 2026-10-29 | `TODO` (`win`) — _highlights pending_ |
| [26.1023.51421](2026-10-28_26.1023.51421.md) | `mac`, `ubuntu` | 2026-10-28 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.1023.50603](2026-10-27_26.1023.50603.md) | `mac`, `ubuntu` | 2026-10-27 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.1023.6123.0](2026-10-27_26.1023.6123.0.md) | `win` | 2026-10-27 | `TODO` (`win`) — _highlights pending_ |
| [26.1021.31345](2026-10-24_26.1021.31345.md) | `mac` | 2026-10-24 | `TODO` (`mac`) — _highlights pending_ |
| [26.1021.3705.0](2026-10-24_26.1021.3705.0.md) | `win` | 2026-10-24 | `TODO` (`win`) — _highlights pending_ |
| [26.1021.2667.0](2026-10-24_26.1021.2667.0.md) | `win` | 2026-10-24 | `TODO` (`win`) — _highlights pending_ |
| [26.1016.8622.0](2026-10-24_26.1016.8622.0.md) | `win` | 2026-10-24 | `TODO` (`win`) — _highlights pending_ |
| [26.1013.4894.0](2026-10-24_26.1013.4894.0.md) | `win` | 2026-10-24 | `TODO` (`win`) — _highlights pending_ |
| [26.1021.22027](2026-10-23_26.1021.22027.md) | `mac`, `ubuntu` | 2026-10-23 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.1016.62342](2026-10-22_26.1016.62342.md) | `mac` | 2026-10-22 | `TODO` (`mac`) — _highlights pending_ |
| [26.1016.61520](2026-10-22_26.1016.61520.md) | `mac`, `ubuntu` | 2026-10-22 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.1016.51333](2026-10-21_26.1016.51333.md) | `mac`, `ubuntu` | 2026-10-21 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.1013.40934](2026-10-16_26.1013.40934.md) | `mac`, `ubuntu` | 2026-10-16 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.1013.31256](2026-10-15_26.1013.31256.md) | `mac`, `ubuntu` | 2026-10-15 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.1007.71326](2026-10-14_26.1007.71326.md) | `mac`, `ubuntu` | 2026-10-14 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.1007.41230](2026-10-13_26.1007.41230.md) | `mac` | 2026-10-13 | `TODO` (`mac`) — _highlights pending_ |
| [26.1007.30912](2026-10-10_26.1007.30912.md) | `mac` | 2026-10-10 | `TODO` (`mac`) — _highlights pending_ |
| [26.1007.21159](2026-10-08_26.1007.21159.md) | `mac` | 2026-10-08 | `TODO` (`mac`) — _highlights pending_ |
| [26.1002.52244](2026-10-07_26.1002.52244.md) | `mac`, `ubuntu` | 2026-10-07 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.1002.51308](2026-10-06_26.1002.51308.md) | `mac`, `ubuntu` | 2026-10-06 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.930.61225](2026-10-06_26.930.61225.md) | `mac`, `ubuntu` | 2026-10-06 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.930.51102](2026-10-04_26.930.51102.md) | `mac`, `ubuntu` | 2026-10-04 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.930.41038](2026-10-03_26.930.41038.md) | `mac`, `ubuntu` | 2026-10-03 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.930.31730](2026-10-03_26.930.31730.md) | `mac`, `ubuntu` | 2026-10-03 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.930.31428](2026-10-03_26.930.31428.md) | `mac`, `ubuntu` | 2026-10-03 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.930.21537](2026-10-02_26.930.21537.md) | `mac`, `ubuntu` | 2026-10-02 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.928.40906](2026-10-01_26.928.40906.md) | `mac`, `ubuntu` | 2026-10-01 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.928.31416](2026-09-30_26.928.31416.md) | `mac`, `ubuntu` | 2026-09-30 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.928.21956](2026-09-30_26.928.21956.md) | `mac`, `ubuntu` | 2026-09-30 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.928.20755](2026-09-29_26.928.20755.md) | `mac`, `ubuntu` | 2026-09-29 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.924.51851](2026-09-29_26.924.51851.md) | `mac`, `ubuntu` | 2026-09-29 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.924.22138](2026-09-26_26.924.22138.md) | `mac`, `ubuntu` | 2026-09-26 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.924.20706](2026-09-25_26.924.20706.md) | `mac`, `ubuntu` | 2026-09-25 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.917.71314](2026-09-23_26.917.71314.md) | `mac`, `ubuntu` | 2026-09-23 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.917.62051](2026-09-23_26.917.62051.md) | `mac`, `ubuntu` | 2026-09-23 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.917.61114](2026-09-22_26.917.61114.md) | `mac`, `ubuntu` | 2026-09-22 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.917.51856](2026-09-22_26.917.51856.md) | `mac`, `ubuntu` | 2026-09-22 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.915.31945](2026-09-18_26.915.31945.md) | `mac`, `ubuntu` | 2026-09-18 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.915.31029](2026-09-17_26.915.31029.md) | `mac`, `ubuntu` | 2026-09-17 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.911.61220](2026-09-16_26.911.61220.md) | `mac`, `ubuntu` | 2026-09-16 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.908.70816](2026-09-14_26.908.70816.md) | `mac`, `ubuntu` | 2026-09-14 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.908.61612](2026-09-14_26.908.61612.md) | `mac`, `ubuntu` | 2026-09-14 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.908.40834](2026-09-11_26.908.40834.md) | `mac`, `ubuntu` | 2026-09-11 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.908.40401](2026-09-11_26.908.40401.md) | `mac`, `ubuntu` | 2026-09-11 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.908.31748](2026-09-11_26.908.31748.md) | `mac`, `ubuntu` | 2026-09-11 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.908.31457](2026-09-11_26.908.31457.md) | `mac` | 2026-09-11 | `TODO` (`mac`) — _highlights pending_ |
| [26.903.71938](2026-09-10_26.903.71938.md) | `mac`, `ubuntu` | 2026-09-10 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.903.61454](2026-09-09_26.903.61454.md) | `mac`, `ubuntu` | 2026-09-09 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.901.51231](2026-09-05_26.901.51231.md) | `mac`, `ubuntu` | 2026-09-05 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.901.41600](2026-09-05_26.901.41600.md) | `mac`, `ubuntu` | 2026-09-05 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.901.41123](2026-09-04_26.901.41123.md) | `mac`, `ubuntu` | 2026-09-04 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.901.31953](2026-09-04_26.901.31953.md) | `mac`, `ubuntu` | 2026-09-04 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.901.22334](2026-09-03_26.901.22334.md) | `mac` | 2026-09-03 | `TODO` (`mac`) — _highlights pending_ |
| [26.901.20858](2026-09-02_26.901.20858.md) | `mac`, `ubuntu` | 2026-09-02 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.831.21537](2026-09-02_26.831.21537.md) | `mac`, `ubuntu` | 2026-09-02 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.831.20005](2026-09-01_26.831.20005.md) | `mac`, `ubuntu` | 2026-09-01 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.831.11858](2026-09-01_26.831.11858.md) | `mac` | 2026-09-01 | `TODO` (`mac`) — _highlights pending_ |
| [26.825.51511](2026-08-30_26.825.51511.md) | `mac`, `ubuntu` | 2026-08-30 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.825.41651](2026-08-29_26.825.41651.md) | `mac`, `ubuntu` | 2026-08-29 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.825.32147](2026-08-28_26.825.32147.md) | `mac`, `ubuntu` | 2026-08-28 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.825.31414](2026-08-27_26.825.31414.md) | `mac`, `ubuntu` | 2026-08-27 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.820.80927](2026-08-27_26.820.80927.md) | `mac`, `ubuntu` | 2026-08-27 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.820.71523](2026-08-27_26.820.71523.md) | `mac`, `ubuntu` | 2026-08-27 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.820.60940](2026-08-25_26.820.60940.md) | `mac`, `ubuntu` | 2026-08-25 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.818.61809](2026-08-24_26.818.61809.md) | `mac`, `ubuntu` | 2026-08-24 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.818.41705](2026-08-22_26.818.41705.md) | `mac`, `ubuntu` | 2026-08-22 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.818.41509](2026-08-21_26.818.41509.md) | `mac`, `ubuntu` | 2026-08-21 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.818.32112](2026-08-21_26.818.32112.md) | `mac` | 2026-08-21 | `TODO` (`mac`) — _highlights pending_ |
| [26.818.31338](2026-08-20_26.818.31338.md) | `mac`, `ubuntu` | 2026-08-20 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.818.22352](2026-08-20_26.818.22352.md) | `mac`, `ubuntu` | 2026-08-20 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.818.21641](2026-08-20_26.818.21641.md) | `mac`, `ubuntu` | 2026-08-20 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.814.41957](2026-08-18_26.814.41957.md) | `mac`, `ubuntu` | 2026-08-18 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.814.41407](2026-08-18_26.814.41407.md) | `mac`, `ubuntu` | 2026-08-18 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.810.52044](2026-08-15_26.810.52044.md) | `mac`, `ubuntu` | 2026-08-15 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.810.50856](2026-08-14_26.810.50856.md) | `mac`, `ubuntu` | 2026-08-14 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.810.41047](2026-08-13_26.810.41047.md) | `mac`, `ubuntu` | 2026-08-13 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.803.81509](2026-08-11_26.803.81509.md) | `mac`, `ubuntu` | 2026-08-11 | `TODO` (`mac`, `ubuntu`) — _highlights pending_ |
| [26.803.61601](2026-08-10_26.803.61601.md) | `mac` | 2026-08-10 | `TODO` (`mac`) — _highlights pending_ |
| [26.803.41515](2026-08-07_26.803.41515.md) | `mac` | 2026-08-07 | `TODO` (`mac`) — _highlights pending_ |
| [26.730.61639](2026-08-05_26.730.61639.md) | `mac` | 2026-08-05 | `TODO` (`mac`) — _highlights pending_ |
| [26.730.61309](2026-08-05_26.730.61309.md) | `mac` | 2026-08-05 | `TODO` (`mac`) — _highlights pending_ |
| [26.727.51351](2026-08-01_26.727.51351.md) | `mac` | 2026-08-01 | `TODO` (`mac`) — _highlights pending_ |
| [26.727.40816](2026-07-30_26.727.40816.md) | `mac` | 2026-07-30 | `TODO` (`mac`) — _highlights pending_ |
| [26.721.81911](2026-07-29_26.721.81911.md) | `mac` | 2026-07-29 | `TODO` (`mac`) — _highlights pending_ |
| [26.721.41059](2026-07-24_26.721.41059.md) | `mac` | 2026-07-24 | `TODO` (`mac`) — _highlights pending_ |
| [26.721.31836](2026-07-24_26.721.31836.md) | `mac` | 2026-07-24 | `TODO` (`mac`) — _highlights pending_ |
| [26.721.30844](2026-07-23_26.721.30844.md) | `mac` | 2026-07-23 | `TODO` (`mac`) — _highlights pending_ |
| [26.715.72359](2026-07-22_26.715.72359.md) | `mac` | 2026-07-22 | `TODO` (`mac`) — _highlights pending_ |
| [26.715.72028](2026-07-22_26.715.72028.md) | `mac` | 2026-07-22 | `TODO` (`mac`) — _highlights pending_ |
| [26.715.71837](2026-07-22_26.715.71837.md) | `mac` | 2026-07-22 | `TODO` (`mac`) — _highlights pending_ |
| [26.715.70719](2026-07-21_26.715.70719.md) | `mac` | 2026-07-21 | `TODO` (`mac`) — _highlights pending_ |
| [26.715.61943](2026-07-21_26.715.61943.md) | `mac` | 2026-07-21 | `TODO` (`mac`) — _highlights pending_ |
| [26.715.52143](2026-07-20_26.715.52143.md) | `mac` | 2026-07-20 | `TODO` (`mac`) — _highlights pending_ |
| [26.715.31925](2026-07-18_26.715.31925.md) | `mac` | 2026-07-18 | `TODO` (`mac`) — _highlights pending_ |
| [26.715.31251](2026-07-17_26.715.31251.md) | `mac` | 2026-07-17 | `TODO` (`mac`) — _highlights pending_ |
| [26.715.21425](2026-07-17_26.715.21425.md) | `mac` | 2026-07-17 | `TODO` (`mac`) — _highlights pending_ |
| [26.715.21316](2026-07-17_26.715.21316.md) | `mac` | 2026-07-17 | `TODO` (`mac`) — _highlights pending_ |
| [26.707.91948](2026-07-16_26.707.91948.md) | `mac` | 2026-07-16 | `TODO` (`mac`) — _highlights pending_ |
| [26.707.72221](2026-07-14_26.707.72221.md) | `mac` | 2026-07-14 | `TODO` (`mac`) — _highlights pending_ |
| [26.707.71524](2026-07-14_26.707.71524.md) | `mac` | 2026-07-14 | `TODO` (`mac`) — _highlights pending_ |
| [26.707.62119](2026-07-13_26.707.62119.md) | `mac` | 2026-07-13 | `TODO` (`mac`) — _highlights pending_ |
| [26.707.61608](2026-07-13_26.707.61608.md) | `mac` | 2026-07-13 | `TODO` (`mac`) — _highlights pending_ |
| [26.707.51957](2026-07-12_26.707.51957.md) | `mac` | 2026-07-12 | `TODO` (`mac`) — _highlights pending_ |
| [26.623.141536](2026-07-07_26.623.141536.md) | `mac` | 2026-07-07 | `TODO` (`mac`) — _highlights pending_ |
| [26.623.101652](2026-07-03_26.623.101652.md) | `mac` | 2026-07-03 | `TODO` (`mac`) — _highlights pending_ |
| [26.623.81905](2026-07-01_26.623.81905.md) | `mac` | 2026-07-01 | `TODO` (`mac`) — _highlights pending_ |
| [26.623.70822](2026-06-29_26.623.70822.md) | `mac` | 2026-06-29 | `TODO` (`mac`) — _highlights pending_ |
| [26.623.61825](2026-06-29_26.623.61825.md) | `mac` | 2026-06-29 | `TODO` (`mac`) — _highlights pending_ |
| [26.623.42026](2026-06-27_26.623.42026.md) | `mac` | 2026-06-27 | `TODO` (`mac`) — _highlights pending_ |
| [26.623.41415](2026-06-27_26.623.41415.md) | `mac` | 2026-06-27 | `TODO` (`mac`) — _highlights pending_ |
| [26.623.31921](2026-06-26_26.623.31921.md) | `mac` | 2026-06-26 | `TODO` (`mac`) — _highlights pending_ |
| [26.623.31443](2026-06-26_26.623.31443.md) | `mac` | 2026-06-26 | `TODO` (`mac`) — _highlights pending_ |
| [26.623.30605](2026-06-25_26.623.30605.md) | `mac` | 2026-06-25 | `TODO` (`mac`) — _highlights pending_ |
| [26.616.81150](2026-06-24_26.616.81150.md) | `mac` | 2026-06-24 | `TODO` (`mac`) — _highlights pending_ |
| [26.616.71553](2026-06-23_26.616.71553.md) | `mac` | 2026-06-23 | `TODO` (`mac`) — _highlights pending_ |
| [26.616.51431](2026-06-21_26.616.51431.md) | `mac` | 2026-06-21 | `TODO` (`mac`) — _highlights pending_ |
| [26.616.41845](2026-06-20_26.616.41845.md) | `mac` | 2026-06-20 | `TODO` (`mac`) — _highlights pending_ |
| [26.616.32156](2026-06-19_26.616.32156.md) | `mac` | 2026-06-19 | `TODO` (`mac`) — _highlights pending_ |
| [26.616.31447](2026-06-18_26.616.31447.md) | `mac` | 2026-06-18 | `TODO` (`mac`) — _highlights pending_ |
| [26.616.30709](2026-06-18_26.616.30709.md) | `mac` | 2026-06-18 | `TODO` (`mac`) — _highlights pending_ |
| [26.611.62324](2026-06-17_26.611.62324.md) | `mac` | 2026-06-17 | `TODO` (`mac`) — _highlights pending_ |
| [26.611.61753](2026-06-17_26.611.61753.md) | `mac` | 2026-06-17 | `TODO` (`mac`) — _highlights pending_ |
| [26.611.61049](2026-06-16_26.611.61049.md) | `mac` | 2026-06-16 | `TODO` (`mac`) — _highlights pending_ |
| [26.609.71450](2026-06-16_26.609.71450.md) | `mac` | 2026-06-16 | `TODO` (`mac`) — _highlights pending_ |
| [26.609.41114](2026-06-15_26.609.41114.md) | `mac` | 2026-06-15 | `TODO` (`mac`) — _highlights pending_ |
| [26.609.30741](2026-06-11_26.609.30741.md) | `mac` | 2026-06-11 | `TODO` (`mac`) — _highlights pending_ |
| [26.608.12217](2026-06-09_26.608.12217.md) | `mac` | 2026-06-09 | `TODO` (`mac`) — _highlights pending_ |
| [26.602.71036](2026-06-09_26.602.71036.md) | `mac` | 2026-06-09 | `TODO` (`mac`) — _highlights pending_ |
| [26.602.40724](2026-06-05_26.602.40724.md) | `mac` | 2026-06-05 | `TODO` (`mac`) — _highlights pending_ |
| [26.602.30954](2026-06-04_26.602.30954.md) | `mac` | 2026-06-04 | `TODO` (`mac`) — _highlights pending_ |
| [26.601.21317](2026-06-02_26.601.21317.md) | `mac` | 2026-06-02 | `TODO` (`mac`) — _highlights pending_ |
| [26.601.20914](2026-06-02_26.601.20914.md) | `mac` | 2026-06-02 | `TODO` (`mac`) — _highlights pending_ |
| [26.527.60818](2026-06-01_26.527.60818.md) | `mac` | 2026-06-01 | `TODO` (`mac`) — _highlights pending_ |
| [26.527.31326](2026-05-29_26.527.31326.md) | `mac` | 2026-05-29 | `TODO` (`mac`) — _highlights pending_ |
| [26.527.30818](2026-05-29_26.527.30818.md) | `mac` | 2026-05-29 | `TODO` (`mac`) — _highlights pending_ |
| [26.519.41501](2026-05-23_26.519.41501.md) | `mac` | 2026-05-23 | `TODO` (`mac`) — _highlights pending_ |
| [26.519.31651](2026-05-22_26.519.31651.md) | `mac` | 2026-05-22 | `TODO` (`mac`) — _highlights pending_ |
| [26.519.22136](2026-05-21_26.519.22136.md) | `mac` | 2026-05-21 | `TODO` (`mac`) — _highlights pending_ |
| [26.513.31313](2026-05-16_26.513.31313.md) | `mac` | 2026-05-16 | `TODO` (`mac`) — _highlights pending_ |
| [26.513.20950](2026-05-14_26.513.20950.md) | `mac` | 2026-05-14 | `TODO` (`mac`) — _highlights pending_ |
| [26.506.31421](2026-05-08_26.506.31421.md) | `mac` | 2026-05-08 | `TODO` (`mac`) — _highlights pending_ |
| [26.506.31004](2026-05-08_26.506.31004.md) | `mac` | 2026-05-08 | `TODO` (`mac`) — _highlights pending_ |
| [26.506.21252](2026-05-07_26.506.21252.md) | `mac` | 2026-05-07 | `TODO` (`mac`) — _highlights pending_ |
| [26.429.61741](2026-05-05_26.429.61741.md) | `mac` | 2026-05-05 | `TODO` (`mac`) — _highlights pending_ |
| [26.429.30905](2026-05-01_26.429.30905.md) | `mac` | 2026-05-01 | `TODO` (`mac`) — _highlights pending_ |
| [26.429.20946](2026-04-30_26.429.20946.md) | `mac` | 2026-04-30 | `TODO` (`mac`) — _highlights pending_ |
| [26.422.71525](2026-04-29_26.422.71525.md) | `mac` | 2026-04-29 | `TODO` (`mac`) — _highlights pending_ |
| [26.422.62136](2026-04-28_26.422.62136.md) | `mac` | 2026-04-28 | `TODO` (`mac`) — _highlights pending_ |
| [26.422.30944](2026-04-24_26.422.30944.md) | `mac` | 2026-04-24 | `TODO` (`mac`) — _highlights pending_ |
| [26.422.21637](2026-04-24_26.422.21637.md) | `mac` | 2026-04-24 | `TODO` (`mac`) — _highlights pending_ |
| [26.422.21459](2026-04-23_26.422.21459.md) | `mac` | 2026-04-23 | `TODO` (`mac`) — _highlights pending_ |
| [26.422.20832](2026-04-23_26.422.20832.md) | `mac` | 2026-04-23 | `TODO` (`mac`) — _highlights pending_ |
| [26.417.41555](2026-04-20_26.417.41555.md) | `mac` | 2026-04-20 | `TODO` (`mac`) — _highlights pending_ |
| [26.417.40842](2026-04-20_26.417.40842.md) | `mac` | 2026-04-20 | `TODO` (`mac`) — _highlights pending_ |
| [26.415.40636](2026-04-18_26.415.40636.md) | `mac` | 2026-04-18 | `TODO` (`mac`) — _highlights pending_ |
| [26.415.32059](2026-04-18_26.415.32059.md) | `mac` | 2026-04-18 | `TODO` (`mac`) — _highlights pending_ |
| [26.415.30602](2026-04-17_26.415.30602.md) | `mac` | 2026-04-17 | `TODO` (`mac`) — _highlights pending_ |
| [26.415.21839](2026-04-17_26.415.21839.md) | `mac` | 2026-04-17 | `TODO` (`mac`) — _highlights pending_ |
| [26.415.20818](2026-04-16_26.415.20818.md) | `mac` | 2026-04-16 | `TODO` (`mac`) — _highlights pending_ |
| [26.409.20454](2026-04-11_26.409.20454.md) | `mac` | 2026-04-11 | `TODO` (`mac`) — _highlights pending_ |
| [26.406.40811](2026-04-10_26.406.40811.md) | `mac` | 2026-04-10 | `TODO` (`mac`) — _highlights pending_ |
| [26.406.31014](2026-04-08_26.406.31014.md) | `mac` | 2026-04-08 | `TODO` (`mac`) — _highlights pending_ |
| [26.325.31654](2026-03-28_26.325.31654.md) | `mac` | 2026-03-28 | `TODO` (`mac`) — _highlights pending_ |
| [26.325.21211](2026-03-26_26.325.21211.md) | `mac` | 2026-03-26 | `TODO` (`mac`) — _highlights pending_ |
| [26.324.21641](2026-03-26_26.324.21641.md) | `mac` | 2026-03-26 | `TODO` (`mac`) — _highlights pending_ |
| [26.324.21329](2026-03-25_26.324.21329.md) | `mac` | 2026-03-25 | `TODO` (`mac`) — _highlights pending_ |
| [26.323.20928](2026-03-24_26.323.20928.md) | `mac` | 2026-03-24 | `TODO` (`mac`) — _highlights pending_ |
| [26.318.11754](2026-03-19_26.318.11754.md) | `mac` | 2026-03-19 | `TODO` (`mac`) — _highlights pending_ |
| [26.317.21539](2026-03-19_26.317.21539.md) | `mac` | 2026-03-19 | `TODO` (`mac`) — _highlights pending_ |
| [26.313.41514](2026-03-17_26.313.41514.md) | `mac` | 2026-03-17 | `TODO` (`mac`) — _highlights pending_ |
| [26.313.41036](2026-03-16_26.313.41036.md) | `mac` | 2026-03-16 | `TODO` (`mac`) — _highlights pending_ |
| [26.311.21342](2026-03-12_26.311.21342.md) | `mac` | 2026-03-12 | `TODO` (`mac`) — _highlights pending_ |
| [26.309.31024](2026-03-12_26.309.31024.md) | `mac` | 2026-03-12 | `TODO` (`mac`) — _highlights pending_ |
| [26.305.950](2026-03-05_26.305.950.md) | `mac` | 2026-03-05 | `TODO` (`mac`) — _highlights pending_ |
| [26.303.1606](2026-03-04_26.303.1606.md) | `mac` | 2026-03-04 | `TODO` (`mac`) — _highlights pending_ |
| [26.228.1430](2026-02-28_26.228.1430.md) | `mac` | 2026-02-28 | `TODO` (`mac`) — _highlights pending_ |
| [26.227.1448](2026-02-28_26.227.1448.md) | `mac` | 2026-02-28 | `TODO` (`mac`) — _highlights pending_ |
| [26.226.940](2026-02-26_26.226.940.md) | `mac` | 2026-02-26 | `TODO` (`mac`) — _highlights pending_ |
| [26.224.1209](2026-02-24_26.224.1209.md) | `mac` | 2026-02-24 | `TODO` (`mac`) — _highlights pending_ |
| [26.217.1959](2026-02-18_26.217.1959.md) | `mac` | 2026-02-18 | `TODO` (`mac`) — _highlights pending_ |
| [26.212.1823](2026-02-13_26.212.1823.md) | `mac` | 2026-02-13 | `TODO` (`mac`) — _highlights pending_ |
| [260212.1136](2026-02-12_260212.1136.md) | `mac` | 2026-02-12 | `TODO` (`mac`) — _highlights pending_ |
| [260210.1703](2026-02-11_260210.1703.md) | `mac` | 2026-02-11 | `TODO` (`mac`) — _highlights pending_ |
| [260208.1016](2026-02-08_260208.1016.md) | `mac` | 2026-02-08 | `TODO` (`mac`) — _highlights pending_ |
| [260206.1448](2026-02-06_260206.1448.md) | `mac` | 2026-02-06 | `TODO` (`mac`) — _highlights pending_ |
| [260206.1259](2026-02-06_260206.1259.md) | `mac` | 2026-02-06 | `TODO` (`mac`) — _highlights pending_ |
| [260205.1301](2026-02-05_260205.1301.md) | `mac` | 2026-02-05 | `TODO` (`mac`) — _highlights pending_ |
| [260205.0946](2026-02-05_260205.0946.md) | `mac` | 2026-02-05 | `TODO` (`mac`) — _highlights pending_ |
| [260204.1342](2026-02-04_260204.1342.md) | `mac` | 2026-02-04 | `TODO` (`mac`) — _highlights pending_ |
| [260203.1501](2026-02-03_260203.1501.md) | `mac` | 2026-02-03 | `TODO` (`mac`) — _highlights pending_ |
| [260202.0859](2026-02-02_260202.0859.md) | `mac` | 2026-02-02 | `TODO` (`mac`) — _highlights pending_ |

## `1.x` Mobile & Legacy macOS Series (`ios` / `android` / `mac`, Newest → Oldest)

| Version | Platforms | Release Date | Highlights |
|---|---|---|---|
| [android-1.2026.342](2026-12-13_android-1.2026.342.md) | `android` | 2026-12-13 (Play) | Static XAPK diff (`2633521 → 2634224`, client readiness only): completes ad personalization consent UI (`"Choose your ads experience"`, Bazaar consent Lottie, `4` ads events), removes live multiplayer / collaborative editor (`117` classes, `2` Valdi modules), slims Codex Remote (`53 → 5` classes, Slingshot transport/pairing/history telemetry pruned; `codex://threads/` & MCP `2026-07-28` preserved), repacks all `119` Valdi modules with minified JS / `.valdi-sha256` (~50% smaller) + `quickjs-2026-06-04-valdi-v4` / JS bytecode cache / CSS animations, bundles `libconscrypt_jni.so` (`2.83` MB, MTC + post-quantum), and wires Passkeys, virtual-card Wallet, Credits checkout, approved-purchase / data-removal actions, Santa voice, Dot-gated screen reading, Workbook (`"Never infer A1"`), Topics, Community pin/try, image Layers, Pages Trash, `42+`-language KMP dictation `.cvr`, and `/skills` + `/persimmon/reward` deep links |
| [android-1.2026.335](2026-12-05_android-1.2026.335.md) | `android` | 2026-12-05 (Play) | Static XAPK diff (`2632815 → 2633521`, client readiness only): lowers `minSdkVersion 32 → 29` (Android 10+), strips `kotlin-reflect` (`1,379 → 0` classes, `11 → 10` DEX, `base` `−35 KB`) while upgrading Compose `1.13.0` / Material 3 `1.5.0` / Emoji2 `1.7.0`, lands Codex History host bridge (`codex://threads/`, `threadAccess`, subagent read-only copy; JS bundle absent/OTA), wires Community posts/public profiles, Team chat + SMS approval, workspace screen-access consent, Dot color themes & Cloud Environments UI, Usage Insights, Fast mode, Credits purchase outcome events, and SQLite `outboxRow` + `OutboxDrainWorker` |
| [android-1.2026.328](2026-11-28_android-1.2026.328.md) | `android` | 2026-11-28 (Play) | Static XAPK diff (`2632129 → 2632815`, client readiness only): Android Executor shifts from `exec_server.relay` / `/system/bin/sh` to `OfflineRelay` + RMCP plugin access (`android_phone_plugin_ids`), MCP `2026-07-28` parity + `thread/reverted` RPC, full Codex Computer Use (`NOVNC`/`WEBRTC`, `DOTS`/`WORK`) wiring, materialized `chatgpt_maltese` media player, `CREDENTIAL_MANAGER_QUERY_CANDIDATE_CREDENTIALS` Passkey pre-query, `chatgpt_finance_connections` `+355 KB`, Valdi keystore/QR/`dil_plot`, `/health` deep links, Dots V2 voice & AI-call disclaimer, in-image text editing / Sketch / Image Checkout, and College Plan |
| [android-1.2026.314](2026-11-16_android-1.2026.314.md) | `android` | 2026-11-16 (APKPure) | Static XAPK diff (`2630718 → 2631431`, client wiring only): `RmcpHttp2Server` + Netty `4.1.140.Final` & signed RMCP grant strings, MCP Discovery/Skills types, `thread/delete` RPC & mobile Codex Remote UI strings, `CALL_PHONE` / `FOREGROUND_SERVICE_MEDIA_PLAYBACK` + `DeviceNotificationListener` / `ReadAloudPlaybackService` manifest entries, QR login copy, Wallet/commerce/learning Valdi modules, and `"dot"` strings |
| [1.2026.307](2026-11-09_1.2026.307.md) | `ios`, `android` | 2026-11-09 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.300](2026-11-05_1.2026.300.md) | `ios`, `android` | 2026-11-05 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [android-1.2026.300](2026-10-31_android-1.2026.300.md) | `android` | 2026-10-31 | Use Android phone as a paired remote Codex execution environment, interactive mobile approval prompts, Health Connect integration, shopping assistant, and 1Password/OTP autofill |
| [1.0.0028](2026-10-30_1.0.0028.md) | `android` | 2026-10-30 | `TODO` (`android`) — _highlights pending_ |
| [1.2026.286](2026-10-24_1.2026.286.md) | `ios`, `android` | 2026-10-24 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.293](2026-10-23_1.2026.293.md) | `ios`, `android` | 2026-10-23 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.279](2026-10-17_1.2026.279.md) | `ios`, `android` | 2026-10-17 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.272](2026-10-08_1.2026.272.md) | `ios`, `android` | 2026-10-08 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.267](2026-10-03_1.2026.267.md) | `ios` | 2026-10-03 | `TODO` (`ios`) — _highlights pending_ |
| [1.2026.266](2026-10-01_1.2026.266.md) | `ios` | 2026-10-01 | `TODO` (`ios`) — _highlights pending_ |
| [1.2026.265](2026-09-30_1.2026.265.md) | `ios`, `android` | 2026-09-30 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2024.094](2026-09-29_1.2024.094.md) | `android` | 2026-09-29 | `TODO` (`android`) — _highlights pending_ |
| [1.2026.258](2026-09-24_1.2026.258.md) | `ios`, `android` | 2026-09-24 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.251](2026-09-20_1.2026.251.md) | `ios`, `android` | 2026-09-20 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.244](2026-09-10_1.2026.244.md) | `ios`, `android` | 2026-09-10 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.237](2026-09-03_1.2026.237.md) | `ios`, `android` | 2026-09-03 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.230](2026-08-28_1.2026.230.md) | `ios`, `android` | 2026-08-28 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.216](2026-08-28_1.2026.216.md) | `android` | 2026-08-28 | `TODO` (`android`) — _highlights pending_ |
| [1.2026.224](2026-08-23_1.2026.224.md) | `ios` | 2026-08-23 | `TODO` (`ios`) — _highlights pending_ |
| [1.2026.223](2026-08-20_1.2026.223.md) | `ios`, `android` | 2026-08-20 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.209](2026-08-09_1.2026.209.md) | `ios`, `android` | 2026-08-09 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.174](2026-08-06_1.2026.174.md) | `android` | 2026-08-06 | `TODO` (`android`) — _highlights pending_ |
| [1.2026.202](2026-07-28_1.2026.202.md) | `ios`, `android` | 2026-07-28 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.090](2026-07-25_1.2026.090.md) | `android` | 2026-07-25 | `TODO` (`android`) — _highlights pending_ |
| [1.2026.195](2026-07-22_1.2026.195.md) | `ios`, `android` | 2026-07-22 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2023.285](2026-07-13_1.2023.285.md) | `android` | 2026-07-13 | `TODO` (`android`) — _highlights pending_ |
| [1.2026.188](2026-07-12_1.2026.188.md) | `ios`, `android` | 2026-07-12 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.183](2026-07-09_1.2026.183.md) | `mac`, `ios` | 2026-07-09 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2026.182](2026-07-09_1.2026.182.md) | `ios` | 2026-07-09 | `TODO` (`ios`) — _highlights pending_ |
| [1.0.0016](2026-07-09_1.0.0016.md) | `android` | 2026-07-09 | `TODO` (`android`) — _highlights pending_ |
| [1.2026.181](2026-07-07_1.2026.181.md) | `ios`, `android` | 2026-07-07 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2024.010](2026-06-30_1.2024.010.md) | `android` | 2026-06-30 | `TODO` (`android`) — _highlights pending_ |
| [1.2026.167](2026-06-21_1.2026.167.md) | `ios`, `android` | 2026-06-21 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.160](2026-06-17_1.2026.160.md) | `mac`, `ios`, `android` | 2026-06-17 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2026.153](2026-06-10_1.2026.153.md) | `mac`, `ios`, `android` | 2026-06-10 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2026.146](2026-06-02_1.2026.146.md) | `ios`, `android` | 2026-06-02 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.119](2026-06-01_1.2026.119.md) | `mac` | 2026-06-01 | `TODO` (`mac`) — _highlights pending_ |
| [1.2026.139](2026-05-29_1.2026.139.md) | `ios`, `android` | 2026-05-29 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.020](2026-05-27_1.2026.020.md) | `android` | 2026-05-27 | `TODO` (`android`) — _highlights pending_ |
| [1.2026.132](2026-05-20_1.2026.132.md) | `ios` | 2026-05-20 | `TODO` (`ios`) — _highlights pending_ |
| [1.2026.125](2026-05-12_1.2026.125.md) | `ios`, `android` | 2026-05-12 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.118](2026-05-06_1.2026.118.md) | `mac`, `ios`, `android` | 2026-05-06 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2026.111](2026-04-27_1.2026.111.md) | `android` | 2026-04-27 | `TODO` (`android`) — _highlights pending_ |
| [1.2026.104](2026-04-21_1.2026.104.md) | `mac`, `ios`, `android` | 2026-04-21 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2026.099](2026-04-20_1.2026.099.md) | `mac` | 2026-04-20 | `TODO` (`mac`) — _highlights pending_ |
| [1.2026.098](2026-04-18_1.2026.098.md) | `mac` | 2026-04-18 | `TODO` (`mac`) — _highlights pending_ |
| [1.2026.097](2026-04-16_1.2026.097.md) | `mac`, `ios`, `android` | 2026-04-16 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2026.051](2026-04-10_1.2026.051.md) | `mac` | 2026-04-10 | `TODO` (`mac`) — _highlights pending_ |
| [1.2026.079](2026-04-03_1.2026.079.md) | `ios` | 2026-04-03 | `TODO` (`ios`) — _highlights pending_ |
| [1.2026.078](2026-04-02_1.2026.078.md) | `ios` | 2026-04-02 | `TODO` (`ios`) — _highlights pending_ |
| [1.2026.083](2026-03-30_1.2026.083.md) | `android` | 2026-03-30 | `TODO` (`android`) — _highlights pending_ |
| [1.2026.077](2026-03-28_1.2026.077.md) | `ios` | 2026-03-28 | `TODO` (`ios`) — _highlights pending_ |
| [1.2026.049](2026-03-27_1.2026.049.md) | `mac` | 2026-03-27 | `TODO` (`mac`) — _highlights pending_ |
| [1.2026.076](2026-03-25_1.2026.076.md) | `ios`, `android` | 2026-03-25 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.069](2026-03-18_1.2026.069.md) | `ios`, `android` | 2026-03-18 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.062](2026-03-11_1.2026.062.md) | `ios`, `android` | 2026-03-11 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2026.055](2026-03-04_1.2026.055.md) | `ios`, `android` | 2026-03-04 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2024.131](2026-03-02_1.2024.131.md) | `android` | 2026-03-02 | `TODO` (`android`) — _highlights pending_ |
| [1.2025.364](2026-02-28_1.2025.364.md) | `android` | 2026-02-28 | `TODO` (`android`) — _highlights pending_ |
| [1.2026.048](2026-02-25_1.2026.048.md) | `mac`, `ios`, `android` | 2026-02-25 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2026.041](2026-02-18_1.2026.041.md) | `mac`, `ios`, `android` | 2026-02-18 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2026.034](2026-02-08_1.2026.034.md) | `ios`, `android` | 2026-02-08 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2023.319](2026-02-08_1.2023.319.md) | `android` | 2026-02-08 | `TODO` (`android`) — _highlights pending_ |
| [1.2023.340](2026-02-02_1.2023.340.md) | `android` | 2026-02-02 | `TODO` (`android`) — _highlights pending_ |
| [1.2026.027](2026-01-30_1.2026.027.md) | `mac`, `ios`, `android` | 2026-01-30 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2026.014](2026-01-29_1.2026.014.md) | `mac` | 2026-01-29 | `TODO` (`mac`) — _highlights pending_ |
| [1.2026.013](2026-01-16_1.2026.013.md) | `mac`, `ios`, `android` | 2026-01-16 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2026.006](2026-01-09_1.2026.006.md) | `mac`, `ios`, `android` | 2026-01-09 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.358](2026-01-09_1.2025.358.md) | `ios` | 2026-01-09 | `TODO` (`ios`) — _highlights pending_ |
| [1.2025.357](2025-12-27_1.2025.357.md) | `ios`, `android` | 2025-12-27 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2025.350](2025-12-23_1.2025.350.md) | `mac`, `ios`, `android` | 2025-12-23 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2023.307](2025-12-19_1.2023.307.md) | `android` | 2025-12-19 | `TODO` (`android`) — _highlights pending_ |
| [1.2025.343](2025-12-16_1.2025.343.md) | `mac`, `ios`, `android` | 2025-12-16 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.336](2025-12-13_1.2025.336.md) | `ios`, `android` | 2025-12-13 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2023.352](2025-12-11_1.2023.352.md) | `android` | 2025-12-11 | `TODO` (`android`) — _highlights pending_ |
| [1.2025.330](2025-12-06_1.2025.330.md) | `mac`, `ios` | 2025-12-06 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2025.329](2025-12-03_1.2025.329.md) | `mac`, `ios`, `android` | 2025-12-03 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.322](2025-11-25_1.2025.322.md) | `mac`, `ios`, `android` | 2025-11-25 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.315](2025-11-17_1.2025.315.md) | `mac`, `ios`, `android` | 2025-11-17 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.283](2025-11-17_1.2025.283.md) | `android` | 2025-11-17 | `TODO` (`android`) — _highlights pending_ |
| [1.2025.308](2025-11-10_1.2025.308.md) | `mac`, `ios`, `android` | 2025-11-10 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.301](2025-11-04_1.2025.301.md) | `mac`, `ios` | 2025-11-04 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2025.302](2025-11-03_1.2025.302.md) | `android` | 2025-11-03 | `TODO` (`android`) — _highlights pending_ |
| [1.2025.294](2025-10-27_1.2025.294.md) | `mac`, `ios`, `android` | 2025-10-27 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.287](2025-10-23_1.2025.287.md) | `ios`, `android` | 2025-10-23 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2025.281](2025-10-18_1.2025.281.md) | `ios` | 2025-10-18 | `TODO` (`ios`) — _highlights pending_ |
| [1.2025.280](2025-10-15_1.2025.280.md) | `mac`, `ios` | 2025-10-15 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2025.274](2025-10-11_1.2025.274.md) | `ios` | 2025-10-11 | `TODO` (`ios`) — _highlights pending_ |
| [1.2025.273](2025-10-04_1.2025.273.md) | `mac`, `ios`, `android` | 2025-10-04 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.266](2025-10-01_1.2025.266.md) | `ios`, `android` | 2025-10-01 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2025.261](2025-09-26_1.2025.261.md) | `ios` | 2025-09-26 | `TODO` (`ios`) — _highlights pending_ |
| [1.2025.260](2025-09-23_1.2025.260.md) | `mac`, `ios` | 2025-09-23 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2025.259](2025-09-23_1.2025.259.md) | `ios`, `android` | 2025-09-23 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2023.256](2025-09-23_1.2023.256.md) | `android` | 2025-09-23 | `TODO` (`android`) — _highlights pending_ |
| [1.2025.252](2025-09-16_1.2025.252.md) | `mac`, `ios`, `android` | 2025-09-16 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.245](2025-09-09_1.2025.245.md) | `mac`, `ios`, `android` | 2025-09-09 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.238](2025-09-03_1.2025.238.md) | `mac`, `ios` | 2025-09-03 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2025.232](2025-08-29_1.2025.232.md) | `ios` | 2025-08-29 | `TODO` (`ios`) — _highlights pending_ |
| [1.2025.231](2025-08-26_1.2025.231.md) | `mac`, `ios`, `android` | 2025-08-26 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.0.0031](2025-08-24_1.0.0031.md) | `android` | 2025-08-24 | `TODO` (`android`) — _highlights pending_ |
| [1.2025.224](2025-08-19_1.2025.224.md) | `mac`, `ios`, `android` | 2025-08-19 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.218](2025-08-13_1.2025.218.md) | `mac` | 2025-08-13 | `TODO` (`mac`) — _highlights pending_ |
| [1.2025.217](2025-08-08_1.2025.217.md) | `mac`, `ios`, `android` | 2025-08-08 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.211](2025-08-08_1.2025.211.md) | `ios` | 2025-08-08 | `TODO` (`ios`) — _highlights pending_ |
| [1.2025.210](2025-08-05_1.2025.210.md) | `mac`, `ios`, `android` | 2025-08-05 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.204](2025-08-01_1.2025.204.md) | `ios` | 2025-08-01 | `TODO` (`ios`) — _highlights pending_ |
| [1.2025.203](2025-07-29_1.2025.203.md) | `mac`, `ios` | 2025-07-29 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2025.196](2025-07-22_1.2025.196.md) | `mac`, `ios`, `android` | 2025-07-22 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.189](2025-07-13_1.2025.189.md) | `mac`, `ios`, `android` | 2025-07-13 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.182](2025-07-11_1.2025.182.md) | `android` | 2025-07-11 | `TODO` (`android`) — _highlights pending_ |
| [1.2025.175](2025-06-29_1.2025.175.md) | `mac`, `ios`, `android` | 2025-06-29 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.168](2025-06-23_1.2025.168.md) | `mac`, `ios`, `android` | 2025-06-23 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2024.080](2025-06-20_1.2024.080.md) | `android` | 2025-06-20 | `TODO` (`android`) — _highlights pending_ |
| [1.2025.161](2025-06-17_1.2025.161.md) | `mac`, `ios`, `android` | 2025-06-17 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.155](2025-06-12_1.2025.155.md) | `ios` | 2025-06-12 | `TODO` (`ios`) — _highlights pending_ |
| [1.2025.154](2025-06-10_1.2025.154.md) | `mac`, `ios`, `android` | 2025-06-10 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2024.212](2025-06-10_1.2024.212.md) | `android` | 2025-06-10 | `TODO` (`android`) — _highlights pending_ |
| [1.2024.066](2025-06-10_1.2024.066.md) | `android` | 2025-06-10 | `TODO` (`android`) — _highlights pending_ |
| [1.2025.147](2025-06-03_1.2025.147.md) | `mac`, `ios`, `android` | 2025-06-03 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.140](2025-05-23_1.2025.140.md) | `mac`, `ios`, `android` | 2025-05-23 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.133](2025-05-19_1.2025.133.md) | `mac`, `ios`, `android` | 2025-05-19 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.126](2025-05-14_1.2025.126.md) | `mac`, `ios`, `android` | 2025-05-14 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.119](2025-05-06_1.2025.119.md) | `mac`, `ios`, `android` | 2025-05-06 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.112](2025-04-29_1.2025.112.md) | `mac`, `ios`, `android` | 2025-04-29 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.105](2025-04-16_1.2025.105.md) | `mac`, `ios`, `android` | 2025-04-16 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.098](2025-04-13_1.2025.098.md) | `mac`, `ios`, `android` | 2025-04-13 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.091](2025-04-02_1.2025.091.md) | `mac`, `ios`, `android` | 2025-04-02 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.0.0035](2025-03-30_1.0.0035.md) | `android` | 2025-03-30 | `TODO` (`android`) — _highlights pending_ |
| [1.2025.084](2025-03-27_1.2025.084.md) | `mac`, `ios`, `android` | 2025-03-27 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.078](2025-03-26_1.2025.078.md) | `mac` | 2025-03-26 | `TODO` (`mac`) — _highlights pending_ |
| [1.2025.077](2025-03-21_1.2025.077.md) | `mac`, `ios`, `android` | 2025-03-21 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.070](2025-03-18_1.2025.070.md) | `mac`, `ios`, `android` | 2025-03-18 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2024.303](2025-03-17_1.2024.303.md) | `android` | 2025-03-17 | `TODO` (`android`) — _highlights pending_ |
| [1.2024.366](2025-03-16_1.2024.366.md) | `android` | 2025-03-16 | `TODO` (`android`) — _highlights pending_ |
| [1.2024.352](2025-03-16_1.2024.352.md) | `android` | 2025-03-16 | `TODO` (`android`) — _highlights pending_ |
| [1.2025.028](2025-03-15_1.2025.028.md) | `android` | 2025-03-15 | `TODO` (`android`) — _highlights pending_ |
| [1.2025.063](2025-03-11_1.2025.063.md) | `mac`, `ios`, `android` | 2025-03-11 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.057](2025-03-05_1.2025.057.md) | `mac`, `ios` | 2025-03-05 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2025.056](2025-03-04_1.2025.056.md) | `ios`, `android` | 2025-03-04 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2025.049](2025-02-21_1.2025.049.md) | `mac`, `ios`, `android` | 2025-02-21 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.043](2025-02-20_1.2025.043.md) | `mac`, `ios` | 2025-02-20 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2025.042](2025-02-20_1.2025.042.md) | `ios`, `android` | 2025-02-20 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2025.036](2025-02-12_1.2025.036.md) | `mac`, `ios` | 2025-02-12 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2025.035](2025-02-12_1.2025.035.md) | `ios`, `android` | 2025-02-12 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2025.032](2025-02-08_1.2025.032.md) | `mac` | 2025-02-08 | `TODO` (`mac`) — _highlights pending_ |
| [1.2025.031](2025-02-04_1.2025.031.md) | `mac`, `ios` | 2025-02-04 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2025.030](2025-02-04_1.2025.030.md) | `ios` | 2025-02-04 | `TODO` (`ios`) — _highlights pending_ |
| [1.2025.029](2025-02-03_1.2025.029.md) | `ios` | 2025-02-03 | `TODO` (`ios`) — _highlights pending_ |
| [1.2025.021](2025-01-28_1.2025.021.md) | `mac`, `ios`, `android` | 2025-01-28 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2025.014](2025-01-22_1.2025.014.md) | `mac`, `ios` | 2025-01-22 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2023.347](2025-01-22_1.2023.347.md) | `android` | 2025-01-22 | `TODO` (`android`) — _highlights pending_ |
| [1.2023.279](2025-01-22_1.2023.279.md) | `android` | 2025-01-22 | `TODO` (`android`) — _highlights pending_ |
| [1.0.0023](2025-01-22_1.0.0023.md) | `android` | 2025-01-22 | `TODO` (`android`) — _highlights pending_ |
| [1.0.0022](2025-01-22_1.0.0022.md) | `android` | 2025-01-22 | `TODO` (`android`) — _highlights pending_ |
| [1.2025.009](2025-01-17_1.2025.009.md) | `mac` | 2025-01-17 | `TODO` (`mac`) — _highlights pending_ |
| [1.2025.007](2025-01-14_1.2025.007.md) | `mac`, `ios`, `android` | 2025-01-14 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2024.348](2025-01-08_1.2024.348.md) | `mac`, `ios` | 2025-01-08 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2024.359](2025-01-06_1.2024.359.md) | `android` | 2025-01-06 | `TODO` (`android`) — _highlights pending_ |
| [1.2024.347](2024-12-20_1.2024.347.md) | `ios` | 2024-12-20 | `TODO` (`ios`) — _highlights pending_ |
| [1.2024.346](2024-12-18_1.2024.346.md) | `mac`, `ios` | 2024-12-18 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2024.345](2024-12-17_1.2024.345.md) | `ios` | 2024-12-17 | `TODO` (`ios`) — _highlights pending_ |
| [1.0.0026](2024-12-14_1.0.0026.md) | `android` | 2024-12-14 | `TODO` (`android`) — _highlights pending_ |
| [1.2024.339](2024-12-12_1.2024.339.md) | `mac`, `ios` | 2024-12-12 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2024.338](2024-12-11_1.2024.338.md) | `ios` | 2024-12-11 | `TODO` (`ios`) — _highlights pending_ |
| [1.2024.332](2024-12-06_1.2024.332.md) | `mac`, `ios` | 2024-12-06 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2024.325](2024-11-26_1.2024.325.md) | `mac`, `ios` | 2024-11-26 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2024.324](2024-11-26_1.2024.324.md) | `ios` | 2024-11-26 | `TODO` (`ios`) — _highlights pending_ |
| [1.2024.318](2024-11-22_1.2024.318.md) | `ios` | 2024-11-22 | `TODO` (`ios`) — _highlights pending_ |
| [1.2024.317](2024-11-20_1.2024.317.md) | `mac`, `ios`, `android` | 2024-11-20 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2024.310](2024-11-14_1.2024.310.md) | `mac`, `ios`, `android` | 2024-11-14 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2024.304](2024-11-05_1.2024.304.md) | `mac`, `ios` | 2024-11-05 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2024.297](2024-10-31_1.2024.297.md) | `ios` | 2024-10-31 | `TODO` (`ios`) — _highlights pending_ |
| [1.2024.296](2024-10-30_1.2024.296.md) | `mac`, `ios` | 2024-10-30 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2024.289](2024-10-22_1.2024.289.md) | `mac`, `ios` | 2024-10-22 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2024.282](2024-10-15_1.2024.282.md) | `mac`, `ios`, `android` | 2024-10-15 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2024.275](2024-10-08_1.2024.275.md) | `mac`, `ios` | 2024-10-08 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2024.268](2024-10-01_1.2024.268.md) | `mac`, `ios` | 2024-10-01 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2024.262](2024-09-26_1.2024.262.md) | `ios`, `android` | 2024-09-26 | `TODO` (`ios`, `android`) — _highlights pending_ |
| [1.2024.261](2024-09-23_1.2024.261.md) | `mac`, `ios`, `android` | 2024-09-23 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2024.254](2024-09-17_1.2024.254.md) | `mac`, `ios` | 2024-09-17 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2024.247](2024-09-10_1.2024.247.md) | `mac`, `ios`, `android` | 2024-09-10 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2024.240](2024-09-05_1.2024.240.md) | `mac`, `ios`, `android` | 2024-09-05 | `TODO` (`mac`, `ios`, `android`) — _highlights pending_ |
| [1.2024.233](2024-08-27_1.2024.233.md) | `mac`, `ios` | 2024-08-27 | `TODO` (`mac`, `ios`) — _highlights pending_ |
| [1.2024.227](2024-08-21_1.2024.227.md) | `mac` | 2024-08-21 | `TODO` (`mac`) — _highlights pending_ |
| [1.2024.226](2024-08-20_1.2024.226.md) | `mac`, `android` | 2024-08-20 | `TODO` (`mac`, `android`) — _highlights pending_ |
| [1.2024.219](2024-08-13_1.2024.219.md) | `mac`, `android` | 2024-08-13 | `TODO` (`mac`, `android`) — _highlights pending_ |
| [1.2024.206](2024-07-31_1.2024.206.md) | `mac` | 2024-07-31 | `TODO` (`mac`) — _highlights pending_ |
| [1.2024.199](2024-07-23_1.2024.199.md) | `mac` | 2024-07-23 | `TODO` (`mac`) — _highlights pending_ |
| [1.2024.179](2024-07-08_1.2024.179.md) | `mac` | 2024-07-08 | `TODO` (`mac`) — _highlights pending_ |
| [1.2024.177](2024-07-05_1.2024.177.md) | `android` | 2024-07-05 | `TODO` (`android`) — _highlights pending_ |
| [1.2024.171](2024-07-03_1.2024.171.md) | `mac` | 2024-07-03 | `TODO` (`mac`) — _highlights pending_ |
| [1.2024.170](2024-06-25_1.2024.170.md) | `mac` | 2024-06-25 | `TODO` (`mac`) — _highlights pending_ |
| [1.2024.163](2024-06-17_1.2024.163.md) | `mac` | 2024-06-17 | `TODO` (`mac`) — _highlights pending_ |
| [1.2024.157](2024-06-12_1.2024.157.md) | `mac` | 2024-06-12 | `TODO` (`mac`) — _highlights pending_ |
| [2.0](2024-06-10_2.0.md) | `mac` | 2024-06-10 | `TODO` (`mac`) — _highlights pending_ |
| [1.2024.152](2024-06-05_1.2024.152.md) | `mac` | 2024-06-05 | `TODO` (`mac`) — _highlights pending_ |
| [1.2024.144](2024-05-30_1.2024.144.md) | `mac` | 2024-05-30 | `TODO` (`mac`) — _highlights pending_ |
| [1.2024.143](2024-05-28_1.2024.143.md) | `android` | 2024-05-28 | `TODO` (`android`) — _highlights pending_ |
| [1.2024.139](2024-05-24_1.2024.139.md) | `android` | 2024-05-24 | `TODO` (`android`) — _highlights pending_ |
| [1.2024.138](2024-05-23_1.2024.138.md) | `mac` | 2024-05-23 | `TODO` (`mac`) — _highlights pending_ |
| [1.2024.137](2024-05-22_1.2024.137.md) | `mac` | 2024-05-22 | `TODO` (`mac`) — _highlights pending_ |
| [1.2024.136](2024-05-21_1.2024.136.md) | `mac`, `android` | 2024-05-21 | `TODO` (`mac`, `android`) — _highlights pending_ |
| [1.2024.115](2024-04-30_1.2024.115.md) | `android` | 2024-04-30 | `TODO` (`android`) — _highlights pending_ |
| [1.2024.003](2024-01-08_1.2024.003.md) | `android` | 2024-01-08 | `TODO` (`android`) — _highlights pending_ |
| [1.2023.275](2023-10-03_1.2023.275.md) | `android` | 2023-10-03 | `TODO` (`android`) — _highlights pending_ |
| [1.2023.270](2023-09-28_1.2023.270.md) | `android` | 2023-09-28 | `TODO` (`android`) — _highlights pending_ |
| [1.0.0030](2023-08-09_1.0.0030.md) | `android` | 2023-08-09 | `TODO` (`android`) — _highlights pending_ |
