# ChatGPT / Codex Changelog History

English | [简体中文](../../zh-CN/full/codex/README.md) · [Highlight](../../codex/README.md) | **Full Detail**

Complete multi-platform version index covering **438** unified version entries across `mac`, `win`, `ubuntu`, `ios`, and `android` (**228** in the `26.x` unified Codex/ChatGPT Desktop series + **210** in the `1.x` Mobile & pre-unification macOS series, plus standalone [android-1.2026.300](2026-10-31_android-1.2026.300.md)).

## Five-Platform Coverage Overview

| Platform | Distribution / Package | Tracked Releases | Version Range | Latest Version |
|---|---|---|---|---|
| `mac` | macOS (`ChatGPT.app` / `Codex.app` Sparkle & Cask) | 309 | `1.2024.136` → `26.1209.41427` | [26.1209.41427](2026-12-13_26.1209.41427.md) |
| `win` | Windows (`OpenAI.ChatGPT` / `OpenAI.Codex` MSIX & Winget) | 21 | `26.1013.4894.0` → `26.1209.5187.0` | [26.1209.5187.0](2026-12-13_26.1209.5187.0.md) |
| `ubuntu` | Ubuntu / Debian APT (`chatgpt` `.deb`) | 79 | `26.803.81509` → `26.1209.41427` | [26.1209.41427](2026-12-13_26.1209.41427.md) |
| `ios` | iOS App Store (`com.openai.chat`) | 136 | `1.2024.233` → `1.2026.307` | [1.2026.307](2026-11-09_1.2026.307.md) |
| `android` | Android (`com.openai.chatgpt`) | 139 | `1.0.0016` → `1.2026.342` | [android-1.2026.342](2026-12-13_android-1.2026.342.md) |

## `26.x` Desktop Series (`mac` / `win` / `ubuntu`, Newest → Oldest)

| Version | Platforms | Release Date | Key Changes |
|---|---|---|---|
| [26.1209.5187.0](2026-12-13_26.1209.5187.0.md) | `win` | 2026-12-13 | Static Windows `x64` MSIX diff (`26.1209.4107.0 → 26.1209.5187.0`, internal `26.1209.32027` / `39845` → `26.1209.41427` / `40556`, `+56,454` B MSIX / `+418,900` B unpacked, `2,933 → 2,933`, `+0 / −0 / 123` changed): all `5` Codex PE engines genuinely rebuild `0.177.3 → 0.177.4` (`codex.exe` `+391,168` B / `.text +315,456` B, `sandbox-service` `+28,160` B, `code-mode-host` `−6,144` B, `sandbox-setup`/`command-runner` equal-size TDS rotations, `buildCommit 58a34cde… → 50c90d2e…`; `rg.exe` pure re-sign; zero built-in tool changes, `apply_patch_tool_type` `22 → 22`); Chromium `159.0.8154.59` zero rebuilds (`18` shell PEs equal-size + `TimeDateStamp`-identical pure re-signs, verified `ChatGPT.exe` dual `.rsrc` SHA-256 `f7998ef3…`/`5ff054b3…`; `AppxSignature.p7x` `CA G 026 [EOC] → G 028 [EOC]`); `webview.asar` (`+4,958` B matching macOS/Linux delta, `+111/−111` renames, `1` HTML changed) shrinks primary chunk `448563.52dbe3f1e8` (`−1,756` B, Win == macOS `41427` byte-identical, `grpc_event −2` moving `codex_onboarding`/`workspace_lookup_result` into `942151` `+2,208` B, `968828` `+2,208` B, and renumbered `295540 → 896463` `+2,230` B [`hideFirstNewThreadOnboardingPromos` on `"/"`], plus `925098` `+68` B `defaultToEveryday`, closing three-platform `41427` parity: Win↔macOS `14,920/14,921`, Win↔Linux `14,903/14,905`); `app.asar` (`+306` B, `+4/−4` `2` rename pairs [`868`, `916`], `8` changed; `app-server-host.js`/`sqlite-writer.js`/`thread-catalog-entry-worker.js` unchanged) adds global-state key `local-work-originator-cutoff-at-ms` (`early-bootstrap-868` `+137` B, `916` `+169` B `fbd0c8985807da7d` reading `localWorkOriginatorCutoffAtMs`) and work-mode Zod `defaultToEveryday` (`STEPS_PROSE` fallback); MCP (`server.mjs` `05b114c1…`, `2` `.mcp.json`, `artifact-template-picker/server.mjs`), skills & `cua_node` versions (`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.5`/`@oai/browser-desktop 0.1.1`) unchanged (`53` `cua_node` `pnpm` churn, `8` `native/` & `8` `app.asar.unpacked` equal-size hash rotations, `11` `plugin-signatures` re-signed) |
| [26.1209.41427](2026-12-13_26.1209.41427.md) | `mac`, `ubuntu` | 2026-12-13 | Static macOS `arm64` `.zip` (Ed25519 verified, `+168,255` B, `26.79` MB `40556-39845` delta ≈ `3.9%`) & Linux `amd64` `.deb` (`gpgv`-verified `InRelease` → `Packages`, `+92,812` B) diff (`26.1209.32027` / `39845` → `26.1209.41427` / `40556`, zero file additions/removals on both platforms, closing Sparkle `41427 ↔ 40556` split): Codex CLI engine patch rebuild `0.177.3 → 0.177.4` (`buildCommit 58a34cde… → 50c90d2e…`: macOS `MacOS/codex` `+671,424` B, `code-mode-host` `+560` B, equal-size `rg` & voice refreshes; Linux `codex` `+248,832` B, `code-mode-host` `−4,096` B, `rg` `e62198eb…` & Electron shell unchanged; Chromium pinned at `159.0.8154.59`); `webview.asar` (`+4,958` B on both platforms, `+112/−112` macOS / `+111/−111` Linux hash renames, macOS↔Linux `14,903/14,905` byte-identical, macOS `357055 → 246c53b848` aligning with Windows) shrinks primary chunk `448563` `−1,756` B (`52dbe3f1e8` macOS / `1b7af03fb0` Linux, `grpc_event −2` `codex_onboarding`/`workspace_lookup_result`, `7` other sets equal), moving onboarding funnel telemetry into `942151` (`+2,208` B), `968828` (`+2,208` B), and renumbered `295540 → 896463` (`+2,230` B, `hideFirstNewThreadOnboardingPromos` on `"/"`), plus `925098` (`+68` B, `defaultToEveryday`); `app.asar` (`+314` B on both platforms, `+4/−4` `2` rename pairs [`868`, `916`], `4` changed; `app-server-host.js`/`sqlite-writer.js`/`thread-catalog-entry-worker.js` unchanged) adds global-state key `local-work-originator-cutoff-at-ms` (`early-bootstrap-868` `+137` B, `916` `+169` B byte-identical `d7f9461fabeceed4` reading `localWorkOriginatorCutoffAtMs`) and work-mode Zod `defaultToEveryday` (`STEPS_PROSE` fallback); MCP (`server.mjs` `05b114c1…`, `.mcp.json`), skills & `cua_node` versions (`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.5`/`@oai/browser-desktop 0.1.1`) unchanged; macOS `3,251 → 3,251` (`433` changed incl. `426` equal-size) / Linux `2,843 → 2,843` (`23` changed incl. `17` equal-size) |
| [26.1209.4107.0](2026-12-13_26.1209.4107.0.md) | `win` | 2026-12-13 | Static Windows `x64` MSIX diff (`26.1209.2770.0 → 26.1209.4107.0`, internal `26.1209.22210` / `38863` → `26.1209.32027` / `39845`, `+80,929` B MSIX / `+124,404` B unpacked, `2,933 → 2,933`, `+0 / −0 / 123` changed): all `5` Codex PE engines genuinely rebuild `0.177.1 → 0.177.3` (skipping `0.177.2`: `codex.exe` `+95,232` B / `.text +9,984` B, `code-mode-host` `−2,048` B, `sandbox-setup` `−1,024` B, `sandbox-service` `−512` B, `command-runner` equal-size TDS rotation; `rg.exe` pure re-sign; zero net built-in tool changes, `apply_patch` `+2` preset strings corroborated on Linux `0.177.3`); Chromium `159.0.8154.59` zero rebuilds (`18` shell PEs equal-size + `TimeDateStamp 0x6b0f627c`-family pure re-signs, verified `ChatGPT.exe` dual `.rsrc` SHA-256 `933ae758…`/`44935760…`; `AppxSignature.p7x` `CA G 022 [AOC] → G 026 [EOC]`); `webview.asar` (`+29,572` B matching macOS delta, `+128/−128` renames, `3` HTMLs changed) grows primary chunk `448563.33b4b6548c` (`+10,175` B, Win == macOS `32027` byte-identical, adding `gate 586806084` [`deviceCheckFallbackEnabled()`] + `grpc_event` `devicecheck_native_unavailable`/`devicecheck_unsupported_device`/`usage_based`, closing three-platform `32027` parity: Win↔macOS `14,918/14,920`, Win↔Linux `14,903/14,905`); `app.asar` (`+3,065` B, `+6/−6` `3` rename pairs [`719`, `868`, `916`], `14` changed, `916` `+482` B `f97620819b` expanding `com.apple.devicecheck.error` `2 → 3`) adds SQLite migration `20261212005100` across `app-server-host.js` (`+369` B, local sync-state/checkpoint reset), `sqlite-writer.js` (`+740` B, `originator TEXT` column), `early-bootstrap-868` (`+367` B), and `thread-catalog-entry-worker.js` (`+71` B, Zod `originator`); MCP (`server.mjs` `05b114c1…`, `2` `.mcp.json`, `artifact-template-picker/server.mjs`), skills & `cua_node` versions (`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.5`/`@oai/browser-desktop 0.1.1`) unchanged (`53` `cua_node` `pnpm` churn, `8` `native/` & `8` `app.asar.unpacked` equal-size hash rotations, `11` `plugin-signatures` re-signed; concurrent probes observe next `26.1209.41427` line listed on macOS [build `40556`]/Linux and Windows Store pointer `5187.0` with CDN MSIX 404, unanalyzed) |
| [26.1209.32027](2026-12-12_26.1209.32027.md) | `mac`, `ubuntu` | 2026-12-12 | Static macOS `arm64` `.zip` (Ed25519 verified, `+50,993` B, `19.98` MB `39845-38863` delta ≈ `2.9%`) & Linux `amd64` `.deb` (`gpgv`-verified `InRelease` → `Packages`, `+89,964` B) diff (`26.1209.22210` / `38863` → `26.1209.32027` / `39845`, zero file additions/removals on both platforms): Codex CLI engine patch rebuild `0.177.1 → 0.177.3` (skipping `0.177.2`, `buildCommit 68bee04c… → 58a34cde…`: macOS `MacOS/codex` `+122,096` B, `code-mode-host` `−624` B, equal-size `rg` & voice `.dylib` refreshes; Linux `codex` `+62,592` B, `code-mode-host` `+4,096` B, `rg` & Electron shell unchanged; Chromium pinned at `159.0.8154.59`); `webview.asar` (`+29,572` B macOS / `+29,544` B Linux, `+128/−128` renames, `3` HTMLs changed, macOS↔Linux `14,903/14,905` byte-identical, CSS `9e999ec9564d` `+109` B) grows primary chunk `448563` `+10,175` B (`33b4b6548c` macOS / `bcb3a3cdfd` Linux) adding `gate 586806084` (`deviceCheckFallbackEnabled()` + `retryDeviceCheckAt`/`deviceCheckCoolingDown()`), `grpc_event` `+devicecheck_native_unavailable`/`+devicecheck_unsupported_device`/`+usage_based` (`account_user.seat_type === "usage_based"`), and a `7`-code DeviceCheck error enum (`6` other sets equal); `app.asar` (`+3,071` B on both platforms, `+4/−4` `2` rename pairs [`868`, `916`], `10` changed) adds SQLite migration `20261212005100_add_local_thread_catalog_originator` across `app-server-host.js` (`+368` B, `originator TEXT` + local sync-state/checkpoint reset), `sqlite-writer.js` (`+740` B, byte-identical), and `thread-catalog-entry-worker.js` (`+71` B, byte-identical, Zod `originator`), while main bundle `916` (`+481` B, byte-identical `154008c1c4a0eeaa`) mirrors DeviceCheck errors (`com.apple.devicecheck.error` `2 → 3`); MCP (`server.mjs` `05b114c1…`, `.mcp.json`), skills & `cua_node` versions (`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.5`/`@oai/browser-desktop 0.1.1`) unchanged; macOS `3,251 → 3,251` (`165` changed incl. `157` equal-size) / Linux `2,843 → 2,843` (`23` changed incl. `15` equal-size; Windows Store pointer `26.1209.4107.0`/`32027`, CDN MSIX 404) |
| [26.1209.2770.0](2026-12-12_26.1209.2770.0.md) | `win` | 2026-12-12 | Static Windows `x64` MSIX diff (`26.1209.2433.0 → 26.1209.2770.0`, internal `26.1209.21633` / `38623` → `26.1209.22210` / `38863`, `−42,130` B MSIX / `−65,600` B unpacked, `2,933 → 2,933`, `+0 / −0 / 123` changed): all `5` Codex PE engines genuinely rebuild for stable promotion `0.177.0-alpha.2.1 → 0.177.1` (`codex.exe` `−78,336` B / `.text −55,626`, `sandbox-service` `+27,648` B, `code-mode-host` `+2,560` B, `sandbox-setup` `+1,024` B, `command-runner` equal-size TDS rotation; `rg.exe` pure re-sign; built-in tool string counts identical); Chromium `159.0.8154.59` zero rebuilds (`18` shell PEs equal-size + `TimeDateStamp 0x6b0f627c` pure re-signs, verified `ChatGPT.exe` dual `.rsrc` SHA-256 `bb0c6e41…`/`4ce72489…`; `AppxSignature.p7x` `CA G 023 → G 022 [AOC]`); `app.asar` (`+3,332` B, `+6/−6` `3` rename pairs, `10` changed, `916` `+2,831` B `5ea20aa3…`) adds `getRequestAuthenticatedPrincipal("transport") → getConnectedTransportPrincipal()` in `app-server-host.js` (`+373` B) + three `app-server-host-240` pagination/resume guards (IPC/RPC sets equal); `webview.asar` (`−21,697` B matching macOS delta, `+136/−136` renames, `1` HTML changed) updates primary chunk `448563.6989a96064` (`+688` B, Win == macOS `22210` byte-identical, sole string-set increment `grpc_event +activity_label`, closing three-platform parity: Win↔macOS `14,920/14,921`, Win↔Linux `14,903/14,905`); MCP (`server.mjs` `05b114c1…`, `2` `.mcp.json`), skills & `cua_node` versions (`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.5`/`@oai/browser-desktop 0.1.1`) unchanged (`53` `cua_node` `pnpm` churn, `8` `native/` & `8` `app.asar.unpacked` equal-size hash rotations, `11` `plugin-signatures` re-signed) |
| [26.1209.22210](2026-12-12_26.1209.22210.md) | `mac`, `ubuntu` | 2026-12-12 | Static macOS `arm64` `.zip` (Ed25519 verified, `+8,755` B, `19.9` MB `38863-38623` delta ≈ `2.9%`) & Linux `amd64` `.deb` (`gpgv`-verified `InRelease` → `Packages`, `−1,840` B) diff (`26.1209.21633` / `38623` → `26.1209.22210` / `38863`, zero file additions/removals on both platforms): sole structural change is Codex CLI engine promotion to stable (`0.177.0-alpha.2.1 → 0.177.1`, genuine rebuilds: macOS `CodexCLI.app` `33` files refreshed [`MacOS/codex` `−3,472` B, `code-mode-host` `+144` B, `buildCommit 39d015fb… → 68bee04c…`], Linux `codex` `+29,952` B + equal-size `code-mode-host`, `rg` & Electron shell unchanged; Chromium pinned at `159.0.8154.59`); `app.asar` (`+2,949` B on both platforms, `+20/−20` `10` rename pairs, `18` changed, `916` `+2,275` B byte-identical `acea3364…`) adds `getRequestAuthenticatedPrincipal("transport") → getConnectedTransportPrincipal()` in `app-server-host.js` (`+373` B) + three `app-server-host-691` pagination/resume guards (IPC/RPC sets equal); `webview.asar` (`−21,697` B macOS / `−21,677` B Linux, `+136/−136` renames, `1` HTML changed, macOS↔Linux `14,903/14,905` byte-identical) updates primary chunk `448563` `+688` B with sole string-set increment `grpc_event +activity_label` (`CodexEphemeralGenerationTokenUsage`; `7` other sets equal); MCP (`server.mjs` `05b114c1…`, `.mcp.json`), skills & `cua_node` versions (`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.5`/`@oai/browser-desktop 0.1.1`) unchanged; macOS `3,251 → 3,251` (`165` changed incl. `156` equal-size under CMS batch `2026-12-11 07:24–07:26 UTC`, `Codex Framework` tail-only pure re-sign, `sky.node` non-tail exception) / Linux `2,843 → 2,843` (`23` changed, `cua_node` binaries unchanged) |
| [26.1209.2433.0](2026-12-11_26.1209.2433.0.md) | `win` | 2026-12-11 | Static Windows `x64` MSIX diff (`26.1201.5006.0 → 26.1209.2433.0`, internal `26.1201.41126` / `33981` → `26.1209.21633` / `38623`, `+45,793,711` B MSIX / `+82,011,780` B unpacked, `2,920 → 2,933`, `+25 / −12 / 321` changed, superseding unlisted `2095.0`/`21055`): all `5` Codex PE engines genuinely rebuilt `0.174.0-alpha.17 → 0.177.0-alpha.2.1` (`codex.exe` `+2.96%` / `+11.2` MB; `rg.exe` re-sign); Chromium cross-major `158.0.8127.108 → 159.0.8154.59` (`12` rebuilt shell/Chromium PEs incl. `chrome.dll` `+3.5` MB & `ChatGPT.exe` `+537` KB with verified dual `.rsrc` SHA-256, `58` `.pak` [`55` locales + `3` top-level], snapshots/`icudtl.dat`, `2` Blink `.txt`; `5` PEs & `node.exe` pure re-signs; `AppxSignature.p7x` `CA G 028 [EOC] → G 023 [AOC]`); `webview.asar` full rebuild `+64.2` MB (`+424` files, `+8,955/−8,531`, `+graphics-prewarmer.html`, Sentinel CSP, primary chunk `448563.36528c8104` byte-identical to macOS `21633`, closing three-platform parity: Win↔macOS `14,920/14,921` & Win↔Linux `14,903/14,905`); `app.asar` `+16` files (`+60/−44`, `101` changed, IPC `30 → 18` `−15/+3` matching Linux `21633`, three-platform byte-identical `app-data.js` & `document-search-worker.js`, `916` `+104.2` KB); first Windows `native/browser-use-peer-authorization.node` (`767` KB) & rebuilt `windows-account.node` (`+2,048` B); `codex-app-tools/.mcp.json` gains `CODEX_MCP_PARENT_BINDING_ID=app-tools-v1` on Windows (`−omit_tools_from`, `+CODEX_APP_TOOLS_CALLER_HOST_ID`) + three-platform byte-identical `server.mjs` (`05b114c1…`, `−desktop-review`, `hatch-pet` rework, `plan 0.44.1`, `visualize 1.0.132`); `cua_node` (`130` changed) aligned across all three platforms (`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.5`, `tab-cleanup-orbit.md`) |
| [26.1209.21633](2026-12-11_26.1209.21633.md) | `mac` | 2026-12-11 | Static macOS `arm64` `.zip` diff (`26.1209.21055` / `38415` → `26.1209.21633` / `38623`, Ed25519 verified, `+9,823,780` B / `+1.45%`, `10.3` MB `38623-38415` delta ≈ `1.5%`): closes macOS / Linux version split (`14,903/14,905` shared `webview.asar` paths byte-identical to Linux `21633`; Linux APT `InRelease`/`Packages` confirmed byte-identical on `26.1209.21633`); restores full `plugin-signatures/openai-bundled/` tree (`+37/−0` files, reversing `21055` removal to match Linux); `webview.asar` (`−13,895` B, `+324/−324` hash renames, `3` HTMLs changed) updates primary chunk `448563.6b69e23036 → 448563.36528c8104` (`+1,768` B, SHA-256 `88eb8356…`, kebab `+local-computer-disabled`/`+location-unavailable`, persist `−persistent-mode-tip-seen-v1` aligning macOS/Linux persistence sets, `7` other sets equal); `app.asar` equal size (`27,274,793` B, `package.json` `2` keys only, header SHA-256 `25ad0995…` matching `ElectronAsarIntegrity`, main bundle `916` unchanged); MCP (`server.mjs` `05b114c1…` & `5` `.mcp.json`), Codex CLI (`0.177.0-alpha.2.1`, `CodexCLI.app` `0` changes), Chromium (`159.0.8154.59`), and `cua_node` versions unchanged; `ChatGPT.app` `3,214 → 3,251` (`+37/−0`, `123` changed incl. `121` equal-size batch re-signs `2026-12-11 01:11–01:14 UTC`) |
| [26.1209.21055](2026-12-11_26.1209.21055.md) / `26.1209.21633` (`ubuntu`) | `mac`, `ubuntu` | 2026-12-11 | Static macOS `arm64` `.zip` (Ed25519 verified, `+12.7` MB, `182.0` MB delta) & Linux `amd64` `.deb` (`gpgv`-verified `InRelease` → `Packages`, `+23.3` MB) diff (`26.1204.51411` / `36969` → macOS `26.1209.21055` & Linux `26.1209.21633` / `38415`, first cross-platform version divergence with same-source parity): Chromium cross-major `158.0.8127.108 → 159.0.8154.59` (`SCMRevision` `8127@{#2964} → 8154@{#2443}`; macOS `Codex Framework` `+280/−282` retiring `2` `PrivacySandboxAttestationsPreloaded` files, main binary `+398` KB; Linux `71`-file shell rebuild incl. `ChatGPT` `+2.32` MB + `55` `locales/*.pak` + `2` leaked Blink validation `.txt`); Codex CLI `0.176.0-alpha.10 → 0.177.0-alpha.2.1` (macOS `+2.4%` + `25` rebuilt voice/GStreamer dylibs + `rg` equal-size byte diff; Linux `+2.25%`, `rg` unchanged); `app.asar` `+11` files (`+3.2%`/`+3.1%`, `forge:make` → `node ./scripts/package.mjs --make`, `codex_desktop:*` IPC halved `32 → 18` `−15/+1` `+connect-browser-page`, new `document-search-worker.js` `65.2` KB [lazy `webpack 285` extractor absent], `294`/`404` → `120`/`351`/`573`/`586`/`868`/`869`/`691`, `916` `+9.6` KB & `app-data.js` byte-identical across platforms); `webview.asar` full rebuild `+35.7` MB (`+161` files, `±8.6k/±8.7k` churn, `14,591/14,594` byte-identical macOS↔Linux, `448563` `+2.5%`, `buildCommitSha` split per platform `50feb2af…`/`69b50380…`, Sentinel CSP/tokens ×7 across `3` HTMLs, `−codex-app-octane-shell` → numeric gates `53 → 54` + `data-octane-*`, `617`-file `orbit-character`, `14` rebuilt `.NET WASM`, slugs `57 → 55`, `+app-server-window-port` `3 → 4`); first `codex_app` `.mcp.json` change (`−omit_tools_from`, `+CODEX_APP_TOOLS_CALLER_HOST_ID`) & `server.mjs` `+12.3` KB (`heartbeat` + `cron` automation; `6` thread tool literals absent while `.mcp.json` keeps `8` tools — net tool-set delta inconclusive statically pending `tools/list`); `−desktop-review`, `hatch-pet` rework (`+19/−9`), `@oai/sky 0.8.5`, `plan 0.44.1`, `visualize 1.0.132`; `plugin-signatures` removed on macOS (`−37`) vs. retained/re-signed on Linux (`13`); macOS `3,244 → 3,214` (`+299/−329`, `245` changed) / Linux `2,832 → 2,843` (`+21/−10`, `171` changed; Windows Store pointer `26.1209.2095.0`/`21055`, CDN MSIX 404) |
| [26.1204.51411](2026-12-09_26.1204.51411.md) | `mac`, `ubuntu` | 2026-12-09 | Static macOS `arm64` `.zip` (Ed25519 verified, `+16.6` MB, `123.6` MB delta) & Linux `amd64` `.deb` (`gpgv`-verified `InRelease` → `Packages`, `+16.7` MB) diff (`26.1201.41126` / `33981` → `26.1204.51411` / `36969`): Codex engine `0.174.0-alpha.17 → 0.176.0-alpha.10` (skipping `0.175`; macOS `+0.4%` + `24` rebuilt voice/GStreamer dylibs, Linux `+0.6%`); Chromium same-version `158.0.8127.108` rebuild (macOS main `Codex Framework` `+16,672` B `89%` diff, Linux `ChatGPT` `−4,096` B sole shell delta, `0` `.pak`/snapshot changes); `webview.asar` full rebuild `+28.48` MB (`+263` files, `14,742/14,744` macOS↔Linux byte-identical, primary chunk `710843 → 952782` `−0.4%`, `buildCommitSha` `23b4f696… → 74449641…`, `42`-language dictation `.dict` + `en_US.trie.gz`, `13` business-upgrade `.glb` 3D models, `graphics-prewarmer.html`, `1.65` MB root CSS, `agent-live.mp4`, `trusted-access` AWS PDF, model slugs `68 → 57` `−11` `-priority`/`-ultrafast`/`-wm`, gate `+codex-app-octane-shell` `52 → 53` + `data-octane-*`, `chatgpt-meetings`); `app.asar` `+5` files (`−318,296` B on both platforms, new `app-data.js` UtilityProcess host + splits `294`/`584`/`95`, `early-bootstrap-916` `+81.5` KB byte-identical across macOS & Linux, IPC `30 → 32` `+connect-app-data-worker`/`+record-meeting-click`, Linux `browser-use-peer-authorization.node` unchanged); `0` MCP tool changes (`codex_app` `server.mjs` `+14` B opening sentence `"Schedule reminders and automations."`, engine built-ins/`9` protocol dates equal); `9` app-line plugins unified onto `26.1204.51411` (`visualize` `1.0.131`, `.bundle-id` rotated); `cua_node` rebound (`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.3`, `tinysky_alt`, `tab-cleanup-cloud.md → tab-cleanup-orbit.md`); macOS `3,243 → 3,244` (`+2/−1`, `308` changed) / Linux `2,831 → 2,832` (`+2/−1`, `123` changed, `resources/` `122`; Windows stays on `26.1201.5006.0`) |
| [26.1201.5006.0](2026-12-05_26.1201.5006.0.md) | `win` | 2026-12-05 | Static Windows `x64` MSIX diff (`26.1123.13983.0 → 26.1201.5006.0`, internal `26.1123.101703` / `33106` → `26.1201.41126` / `33981`, `−8,011,321` B MSIX / `−25,562,358` B unpacked, `2,917 → 2,920`, `+6 / −3 / 260` changed): all `5` Codex PE engines genuinely rebuilt `0.173.0-alpha.4.1 → 0.174.0-alpha.17` (`−26.65` MB combined: `codex.exe` `−4.45%`, `sandbox-setup` `−25.5%`; `rg.exe` pure re-sign); Chromium `158.0.8127.89 → .108` real rebuild (`14` shell/Chromium PEs incl. `ChatGPT.exe` `−460` KB with verified dual `.rsrc` SHA-256 & `chrome.dll` `+2.21` MB, `53` `locales/*.pak`, `resources.pak`, V8 snapshots; `4` auxiliary PEs & `node.exe` pure re-signs; `AppxSignature.p7x` `CA G 027 → G 028`); `webview.asar` full rebuild (`−2.36` MB, primary chunk `400187 → 710843.f4148803f3` `−14.7%` byte-identical to macOS, `581` simulation JSONs → `.codex-gzip`, `−gpt-6-instant`, closes three-platform parity: Win↔macOS `14,496/14,497` & Win↔Linux `14,479/14,481`); `app.asar` `+12` files (`+5.34%`, `runtime-probe-worker` `6` B module-ID variant, `windows-appshot-worker` three-platform byte-identical, `app-server-host` splits `3 → 4`, Windows-variant `916` `+38.6` KB, `−config/mcpServer/reload`, `65` locales); first net MCP tool addition (`+set_thread_speed` in `codex-app-tools/server.mjs` three-platform byte-identical, `0` hits in `codex.exe`, omitting `CODEX_MCP_PARENT_BINDING_ID` env; new `desktop-review` skill); `computer-use-app-icons.node` (`+8,192` B) sole genuine `native/` rebuild; `cua_node` (`108` changed) aligns `@oai/cua 0.2.8`/`@oai/cua-repl 0.1.7`/`@oai/sky 0.8.1`; no `browser-use-peer-authorization.node` on Windows |
| [26.1201.41126](2026-12-05_26.1201.41126.md) | `mac`, `ubuntu` | 2026-12-05 | Static macOS `arm64` `.zip` (Ed25519 verified, `−5.7` MB, `169.6` MB delta) & Linux `amd64` `.deb` (`gpgv`-verified `InRelease` → `Packages`, `−6.3` MB) diff (`26.1123.101703` / `33106` → `26.1201.41126` / `33981`): Codex engine `0.173.0-alpha.4.1 → 0.174.0-alpha.17` (macOS `−3.8%` + voice/GStreamer rebuild, Linux `−3.5%`, `code-mode-host` `−5.5%`); Chromium `158.0.8127.89 → .108` real rebuild (`83` files in macOS `Codex Framework`, Linux `ChatGPT` binary + `65` `locales/*.pak`); `webview.asar` full rebuild (`14,479/14,481` byte-identical macOS↔Linux, primary chunk `400187 → 710843` `−14.7%`, `581` simulation JSONs → `.codex-gzip`, content-hash async CSS, `−gpt-6-instant`, `+gpt-5.6-luna-wm`/`gpt-reserve` in primary chunk, `buildCommitSha` `36522b12… → 23b4f696…`); `app.asar` `+12` files (`runtime-probe-worker`, `windows-appshot-worker`, `app-server-host` splits `2 → 3`, `early-bootstrap-916` `+43.1` KB still byte-identical across macOS & Linux, `−config/mcpServer/reload`, `65` locales updated); first net MCP tool addition (`+set_thread_speed` in `codex-app-tools` + `CODEX_MCP_PARENT_BINDING_ID=app-tools-v1`, new `desktop-review` skill, `computer-use` plugins `1.0.1002056 → 1.0.1002118`); Linux-exclusive `native/browser-use-peer-authorization.node`; macOS `268` changed / Linux `171` changed (`resources/` `107`) |
| [26.1123.101703](2026-12-03_26.1123.101703.md) | `mac`, `ubuntu` | 2026-12-03 | Static macOS `arm64` `.zip` (Ed25519 verified, `−2,226` B, `2.88` MB delta) & Linux `amd64` `.deb` (`gpgv`-verified `InRelease` → `Packages`, `−7,496` B) diff (`26.1123.92249` / `32874` → `26.1123.101703` / `33106`): renderer `webview.asar` (`−1,103` B macOS / `−1,107` B Linux, `12` renamed chunks + `index.html`) is sole functional surface (`796764` non-collapsible date-grouped headers, `391101`/`643123` unfilter `automation_id` under `hide_scheduled`, `300246` `isActiveSidebar`, `436206` personal-dot setup refactor, `400187` `buildCommitSha` `e937634f… → 36522b12…`), three-platform `webview.asar` check confirms `14,517/14,517` byte-identical between Win `13983.0` & macOS `101703` and isolates the `4` B macOS/Linux `400187` delta to `,U:o`, main process (`app.asar` `+1` B, `early-bootstrap-916` `8cf69aec…` identical across both versions & platforms), `65` locales, MCP tools (`computer-use` stays `1.0.1002056`), Codex engine (`0.173.0-alpha.4.1`) & Chromium (`158.0.8127.89`) byte-unchanged; macOS `132` changed / Linux `21` changed (`cua_node` native binaries byte-identical; `0` added / `0` removed) |
| [26.1123.13983.0](2026-12-03_26.1123.13983.0.md) | `win` | 2026-12-03 | Static Windows `x64` MSIX diff (`26.1123.12889.0 → 26.1123.13983.0`, internal `26.1123.92249` / `32874` → `26.1123.101703` / `33106`, `−9,171` B MSIX / `−1,105` B unpacked, `122` changed / `0` added / `0` removed): renderer `webview.asar` (`−1,103` B, `13` renamed chunks + `2` HTML pointers) is sole functional surface (`796764` non-collapsible date-grouped headers, `391101`/`643123` unfilter `automation_id` under `hide_scheduled`, `300246` `isActiveSidebar`, `436206` personal-dot setup hoist, `400187` `48` B `buildCommitSha` rotation, `357055` converges to `d4b69459eb`), main process `.vite/build`, `65` locales & MCP tool surface byte-unchanged (`app.asar` `+1` B), Codex PE engines (`0.173.0-alpha.4.1`) & `17` Chromium PEs (`158.0.8127.89`) pure re-signs (`AppxSignature.p7x` `CA G 026 → G 027`; `ChatGPT.exe` dual `.rsrc` SHA-256 verified), `cua_node` `53` changed from `pnpm` reinstall (`@oai/*` unchanged) |
| [26.1123.12889.0](2026-12-03_26.1123.12889.0.md) | `win` | 2026-12-03 | Static Windows `x64` MSIX diff (`26.1120.6357.0 → 26.1123.12889.0`, internal `26.1120.50957` / `30866` → `26.1123.92249` / `32874`, `−34.2` MB MSIX / `−99.6` MB unpacked): splits `14,534` renderer files into `webview.asar` (`374.8` MB, `14,532/14,534` byte-identical to macOS `92249`; `app.asar` `−93.7%`; dual-entry `ChatGPT.exe` `.rsrc` integrity), upgrades PE engines `0.171.0-alpha.13.2 → 0.173.0-alpha.4.1` (`−39.5` MB across `5` binaries; `starlark-0.14.2` & `regex`/`aho-corasick` pruned from runner/sandbox tools), removes `−57.4` MB duplicate `codex-computer-use-swift.exe` + VC++ runtimes from `cua_node`, merges `50957 → 91003 → 92249` semantics (`dot_cua_confirmation_policy`/`append_dot_policy`, `/dots` `message_id`, `codex_desktop_idle_updates_default_on`, `client-session-*`, `gpt-instant-fallback`, `0` MCP tool changes), adds `windows-account.node` `COMCTL32.dll` `410/412/413` `observeWallpaperChanges`, rebuilds `chrome.dll` with ANGLE patch (`+512` B `.text`; `158.0.8127.89`; `16` other Chromium PEs/`rg.exe`/`node.exe` pure re-signs), MSIX `2,908 → 2,917` (`+72 / −63 / 204` changed) |
| [26.1123.92249](2026-12-02_26.1123.92249.md) | `mac`, `ubuntu` | 2026-12-02 | Static macOS `arm64` `.zip` (Ed25519 verified) & Linux `amd64` `.deb` (`92249` `gpgv`-verified, `91003` pool-backfilled) diff (`26.1123.91003` / `32706` → `26.1123.92249` / `32874`, `5.3` MB macOS delta): main bundle `early-bootstrap-916` (`+254` B, byte-identical across macOS & Linux on both versions) adds Statsig dynamic config `dot_cua_confirmation_policy.text` paired with `cua_node` `append_dot_policy` (`gpt-next` exempt, `aeon` SKU; `@oai/cua` `0.2.8 → 0.2.9`, `@oai/cua-repl` `0.1.6 → 0.1.8`), `early-bootstrap.js` (`+462` B) & `3` workers (`+81` B each) add optional `/dots` `message_id` Zod schema, `browser-service.mjs` drops `codex/desktopIabPreview`, Codex engine (`0.173.0-alpha.4.1`) & Chromium (`158.0.8127.89`) byte-unchanged, renderer & MCP `0` semantic changes, macOS `139` changed / Linux `28` changed (`0` added / `0` removed) |
| [26.1123.91003](2026-12-02_26.1123.91003.md) | `mac` | 2026-12-02 | Static macOS `arm64` `.zip` diff (`26.1120.50957` / `30866` → `26.1123.91003` / `32706`, Ed25519 verified): splits renderer (`14,532` files) into `webview.asar` (`374.5` MB; `app.asar` `−93.7%` to `25.4` MB; dual `ElectronAsarIntegrity`), upgrades Codex engine `0.171.0-alpha.13.2 → 0.173.0-alpha.4.1` (`−8.4` MB, Chromium `158.0.8127.89` unchanged), main bundle `916` `+29.4` KB (`+codex_desktop_idle_updates_default_on` / `−codex-app-server-custom-sections`, `client-session` family, `app-update-observed`), `app-server-host.js` `−219.2` KB, primary renderer chunk `+14.9%`, model slugs `68 → 69` (`+gpt-instant-fallback`), `0` MCP tool changes, bundle `3,228 → 3,240` (`241` changed / `+72` / `−60`) |
| [26.1111.2228.0](2026-11-14_26.1111.2228.0.md) | `win` | 2026-11-14 | Static MSIX diff (`26.1106.6628.0 → 26.1111.2228.0`, internal line `26.1106.51428 → 26.1111.21308`): `AppxManifest` `StartupTask` default `Enabled="true" → "false"`, Codex PE + WSL ELF `0.169.0-alpha.11.1`, Chromium `157.0.8103.78` + `shared-texture.node`, MCP Apps Web Worker/WebSocket preloads, `cua_node` `window3` API, 95 MCP tool names zero additions/removals, and `+6` gates |
| [26.1111.21308](2026-11-13_26.1111.21308.md) | `mac`, `ubuntu` | 2026-11-13 | Codex engine upgraded to `0.169.0-alpha.11.1` (`-26.3` MB, `mcp_lazy_stdio_startup`), Chromium `157.0.8103.78`, MCP Apps Web Worker sandbox & `application-websocket-preload.js`, Claude Code/Cursor skill import, Cloud Previews, expanded Worktrees, and `cua_node` `window3` API |
| [26.1106.51428](2026-11-11_26.1106.51428.md) | `mac`, `ubuntu` | 2026-11-11 | Codex engine upgraded to `0.167.0-alpha.4.1`, multi-account management & seamless switch screen, Cloud SSH Portal state machine, `automation_update` handler, Code Review PR persistence, Pages collaborative documents, and in-image text editing |
| [26.1106.6628.0](2026-11-11_26.1106.6628.0.md) | `win` | 2026-11-11 | `TODO` (`win`) — _detailed diff pending_ |
| [26.1103.7773.0](2026-11-10_26.1103.7773.0.md) | `win` | 2026-11-10 | `TODO` (`win`) — _detailed diff pending_ |
| [26.1103.60933](2026-11-09_26.1103.60933.md) | `mac`, `ubuntu` | 2026-11-09 | Renderer account state generation concurrency guard, network-online IPC, composer enterprise policy disable states, Page/artifact annotation modules, and `delete_thread` approval config |
| [26.1103.41825](2026-11-07_26.1103.41825.md) | `mac` | 2026-11-07 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.1103.4239.0](2026-11-07_26.1103.4239.0.md) | `win` | 2026-11-07 | `TODO` (`win`) — _detailed diff pending_ |
| [26.1103.32239](2026-11-06_26.1103.32239.md) | `mac`, `ubuntu` | 2026-11-06 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.1103.3517.0](2026-11-06_26.1103.3517.0.md) | `win` | 2026-11-06 | `TODO` (`win`) — _detailed diff pending_ |
| [26.1103.31037](2026-11-05_26.1103.31037.md) | `mac`, `ubuntu` | 2026-11-05 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.1029.70936](2026-11-04_26.1029.70936.md) | `mac` | 2026-11-04 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.1029.7803.0](2026-11-04_26.1029.7803.0.md) | `win` | 2026-11-04 | `TODO` (`win`) — _detailed diff pending_ |
| [26.1029.61003](2026-11-03_26.1029.61003.md) | `mac`, `ubuntu` | 2026-11-03 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.1027.6604.0](2026-11-03_26.1027.6604.0.md) | `win` | 2026-11-03 | `TODO` (`win`) — _detailed diff pending_ |
| [26.1027.61615](2026-11-02_26.1027.61615.md) | `mac` | 2026-11-02 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.1027.51404](2026-10-31_26.1027.51404.md) | `mac`, `ubuntu` | 2026-10-31 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.1027.3384.0](2026-10-30_26.1027.3384.0.md) | `win` | 2026-10-30 | `TODO` (`win`) — _detailed diff pending_ |
| [26.1027.30824](2026-10-29_26.1027.30824.md) | `mac`, `ubuntu` | 2026-10-29 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.1023.6621.0](2026-10-29_26.1023.6621.0.md) | `win` | 2026-10-29 | `TODO` (`win`) — _detailed diff pending_ |
| [26.1023.51421](2026-10-28_26.1023.51421.md) | `mac`, `ubuntu` | 2026-10-28 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.1023.50603](2026-10-27_26.1023.50603.md) | `mac`, `ubuntu` | 2026-10-27 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.1023.6123.0](2026-10-27_26.1023.6123.0.md) | `win` | 2026-10-27 | `TODO` (`win`) — _detailed diff pending_ |
| [26.1021.31345](2026-10-24_26.1021.31345.md) | `mac` | 2026-10-24 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.1021.3705.0](2026-10-24_26.1021.3705.0.md) | `win` | 2026-10-24 | `TODO` (`win`) — _detailed diff pending_ |
| [26.1021.2667.0](2026-10-24_26.1021.2667.0.md) | `win` | 2026-10-24 | `TODO` (`win`) — _detailed diff pending_ |
| [26.1016.8622.0](2026-10-24_26.1016.8622.0.md) | `win` | 2026-10-24 | `TODO` (`win`) — _detailed diff pending_ |
| [26.1013.4894.0](2026-10-24_26.1013.4894.0.md) | `win` | 2026-10-24 | `TODO` (`win`) — _detailed diff pending_ |
| [26.1021.22027](2026-10-23_26.1021.22027.md) | `mac`, `ubuntu` | 2026-10-23 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.1016.62342](2026-10-22_26.1016.62342.md) | `mac` | 2026-10-22 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.1016.61520](2026-10-22_26.1016.61520.md) | `mac`, `ubuntu` | 2026-10-22 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.1016.51333](2026-10-21_26.1016.51333.md) | `mac`, `ubuntu` | 2026-10-21 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.1013.40934](2026-10-16_26.1013.40934.md) | `mac`, `ubuntu` | 2026-10-16 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.1013.31256](2026-10-15_26.1013.31256.md) | `mac`, `ubuntu` | 2026-10-15 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.1007.71326](2026-10-14_26.1007.71326.md) | `mac`, `ubuntu` | 2026-10-14 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.1007.41230](2026-10-13_26.1007.41230.md) | `mac` | 2026-10-13 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.1007.30912](2026-10-10_26.1007.30912.md) | `mac` | 2026-10-10 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.1007.21159](2026-10-08_26.1007.21159.md) | `mac` | 2026-10-08 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.1002.52244](2026-10-07_26.1002.52244.md) | `mac`, `ubuntu` | 2026-10-07 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.1002.51308](2026-10-06_26.1002.51308.md) | `mac`, `ubuntu` | 2026-10-06 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.930.61225](2026-10-06_26.930.61225.md) | `mac`, `ubuntu` | 2026-10-06 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.930.51102](2026-10-04_26.930.51102.md) | `mac`, `ubuntu` | 2026-10-04 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.930.41038](2026-10-03_26.930.41038.md) | `mac`, `ubuntu` | 2026-10-03 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.930.31730](2026-10-03_26.930.31730.md) | `mac`, `ubuntu` | 2026-10-03 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.930.31428](2026-10-03_26.930.31428.md) | `mac`, `ubuntu` | 2026-10-03 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.930.21537](2026-10-02_26.930.21537.md) | `mac`, `ubuntu` | 2026-10-02 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.928.40906](2026-10-01_26.928.40906.md) | `mac`, `ubuntu` | 2026-10-01 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.928.31416](2026-09-30_26.928.31416.md) | `mac`, `ubuntu` | 2026-09-30 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.928.21956](2026-09-30_26.928.21956.md) | `mac`, `ubuntu` | 2026-09-30 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.928.20755](2026-09-29_26.928.20755.md) | `mac`, `ubuntu` | 2026-09-29 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.924.51851](2026-09-29_26.924.51851.md) | `mac`, `ubuntu` | 2026-09-29 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.924.22138](2026-09-26_26.924.22138.md) | `mac`, `ubuntu` | 2026-09-26 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.924.20706](2026-09-25_26.924.20706.md) | `mac`, `ubuntu` | 2026-09-25 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.917.71314](2026-09-23_26.917.71314.md) | `mac`, `ubuntu` | 2026-09-23 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.917.62051](2026-09-23_26.917.62051.md) | `mac`, `ubuntu` | 2026-09-23 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.917.61114](2026-09-22_26.917.61114.md) | `mac`, `ubuntu` | 2026-09-22 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.917.51856](2026-09-22_26.917.51856.md) | `mac`, `ubuntu` | 2026-09-22 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.915.31945](2026-09-18_26.915.31945.md) | `mac`, `ubuntu` | 2026-09-18 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.915.31029](2026-09-17_26.915.31029.md) | `mac`, `ubuntu` | 2026-09-17 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.911.61220](2026-09-16_26.911.61220.md) | `mac`, `ubuntu` | 2026-09-16 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.908.70816](2026-09-14_26.908.70816.md) | `mac`, `ubuntu` | 2026-09-14 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.908.61612](2026-09-14_26.908.61612.md) | `mac`, `ubuntu` | 2026-09-14 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.908.40834](2026-09-11_26.908.40834.md) | `mac`, `ubuntu` | 2026-09-11 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.908.40401](2026-09-11_26.908.40401.md) | `mac`, `ubuntu` | 2026-09-11 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.908.31748](2026-09-11_26.908.31748.md) | `mac`, `ubuntu` | 2026-09-11 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.908.31457](2026-09-11_26.908.31457.md) | `mac` | 2026-09-11 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.903.71938](2026-09-10_26.903.71938.md) | `mac`, `ubuntu` | 2026-09-10 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.903.61454](2026-09-09_26.903.61454.md) | `mac`, `ubuntu` | 2026-09-09 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.901.51231](2026-09-05_26.901.51231.md) | `mac`, `ubuntu` | 2026-09-05 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.901.41600](2026-09-05_26.901.41600.md) | `mac`, `ubuntu` | 2026-09-05 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.901.41123](2026-09-04_26.901.41123.md) | `mac`, `ubuntu` | 2026-09-04 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.901.31953](2026-09-04_26.901.31953.md) | `mac`, `ubuntu` | 2026-09-04 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.901.22334](2026-09-03_26.901.22334.md) | `mac` | 2026-09-03 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.901.20858](2026-09-02_26.901.20858.md) | `mac`, `ubuntu` | 2026-09-02 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.831.21537](2026-09-02_26.831.21537.md) | `mac`, `ubuntu` | 2026-09-02 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.831.20005](2026-09-01_26.831.20005.md) | `mac`, `ubuntu` | 2026-09-01 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.831.11858](2026-09-01_26.831.11858.md) | `mac` | 2026-09-01 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.825.51511](2026-08-30_26.825.51511.md) | `mac`, `ubuntu` | 2026-08-30 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.825.41651](2026-08-29_26.825.41651.md) | `mac`, `ubuntu` | 2026-08-29 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.825.32147](2026-08-28_26.825.32147.md) | `mac`, `ubuntu` | 2026-08-28 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.825.31414](2026-08-27_26.825.31414.md) | `mac`, `ubuntu` | 2026-08-27 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.820.80927](2026-08-27_26.820.80927.md) | `mac`, `ubuntu` | 2026-08-27 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.820.71523](2026-08-27_26.820.71523.md) | `mac`, `ubuntu` | 2026-08-27 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.820.60940](2026-08-25_26.820.60940.md) | `mac`, `ubuntu` | 2026-08-25 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.818.61809](2026-08-24_26.818.61809.md) | `mac`, `ubuntu` | 2026-08-24 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.818.41705](2026-08-22_26.818.41705.md) | `mac`, `ubuntu` | 2026-08-22 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.818.41509](2026-08-21_26.818.41509.md) | `mac`, `ubuntu` | 2026-08-21 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.818.32112](2026-08-21_26.818.32112.md) | `mac` | 2026-08-21 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.818.31338](2026-08-20_26.818.31338.md) | `mac`, `ubuntu` | 2026-08-20 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.818.22352](2026-08-20_26.818.22352.md) | `mac`, `ubuntu` | 2026-08-20 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.818.21641](2026-08-20_26.818.21641.md) | `mac`, `ubuntu` | 2026-08-20 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.814.41957](2026-08-18_26.814.41957.md) | `mac`, `ubuntu` | 2026-08-18 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.814.41407](2026-08-18_26.814.41407.md) | `mac`, `ubuntu` | 2026-08-18 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.810.52044](2026-08-15_26.810.52044.md) | `mac`, `ubuntu` | 2026-08-15 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.810.50856](2026-08-14_26.810.50856.md) | `mac`, `ubuntu` | 2026-08-14 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.810.41047](2026-08-13_26.810.41047.md) | `mac`, `ubuntu` | 2026-08-13 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.803.81509](2026-08-11_26.803.81509.md) | `mac`, `ubuntu` | 2026-08-11 | `TODO` (`mac`, `ubuntu`) — _detailed diff pending_ |
| [26.803.61601](2026-08-10_26.803.61601.md) | `mac` | 2026-08-10 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.803.41515](2026-08-07_26.803.41515.md) | `mac` | 2026-08-07 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.730.61639](2026-08-05_26.730.61639.md) | `mac` | 2026-08-05 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.730.61309](2026-08-05_26.730.61309.md) | `mac` | 2026-08-05 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.727.51351](2026-08-01_26.727.51351.md) | `mac` | 2026-08-01 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.727.40816](2026-07-30_26.727.40816.md) | `mac` | 2026-07-30 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.721.81911](2026-07-29_26.721.81911.md) | `mac` | 2026-07-29 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.721.41059](2026-07-24_26.721.41059.md) | `mac` | 2026-07-24 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.721.31836](2026-07-24_26.721.31836.md) | `mac` | 2026-07-24 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.721.30844](2026-07-23_26.721.30844.md) | `mac` | 2026-07-23 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.715.72359](2026-07-22_26.715.72359.md) | `mac` | 2026-07-22 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.715.72028](2026-07-22_26.715.72028.md) | `mac` | 2026-07-22 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.715.71837](2026-07-22_26.715.71837.md) | `mac` | 2026-07-22 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.715.70719](2026-07-21_26.715.70719.md) | `mac` | 2026-07-21 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.715.61943](2026-07-21_26.715.61943.md) | `mac` | 2026-07-21 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.715.52143](2026-07-20_26.715.52143.md) | `mac` | 2026-07-20 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.715.31925](2026-07-18_26.715.31925.md) | `mac` | 2026-07-18 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.715.31251](2026-07-17_26.715.31251.md) | `mac` | 2026-07-17 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.715.21425](2026-07-17_26.715.21425.md) | `mac` | 2026-07-17 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.715.21316](2026-07-17_26.715.21316.md) | `mac` | 2026-07-17 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.707.91948](2026-07-16_26.707.91948.md) | `mac` | 2026-07-16 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.707.72221](2026-07-14_26.707.72221.md) | `mac` | 2026-07-14 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.707.71524](2026-07-14_26.707.71524.md) | `mac` | 2026-07-14 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.707.62119](2026-07-13_26.707.62119.md) | `mac` | 2026-07-13 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.707.61608](2026-07-13_26.707.61608.md) | `mac` | 2026-07-13 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.707.51957](2026-07-12_26.707.51957.md) | `mac` | 2026-07-12 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.623.141536](2026-07-07_26.623.141536.md) | `mac` | 2026-07-07 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.623.101652](2026-07-03_26.623.101652.md) | `mac` | 2026-07-03 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.623.81905](2026-07-01_26.623.81905.md) | `mac` | 2026-07-01 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.623.70822](2026-06-29_26.623.70822.md) | `mac` | 2026-06-29 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.623.61825](2026-06-29_26.623.61825.md) | `mac` | 2026-06-29 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.623.42026](2026-06-27_26.623.42026.md) | `mac` | 2026-06-27 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.623.41415](2026-06-27_26.623.41415.md) | `mac` | 2026-06-27 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.623.31921](2026-06-26_26.623.31921.md) | `mac` | 2026-06-26 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.623.31443](2026-06-26_26.623.31443.md) | `mac` | 2026-06-26 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.623.30605](2026-06-25_26.623.30605.md) | `mac` | 2026-06-25 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.616.81150](2026-06-24_26.616.81150.md) | `mac` | 2026-06-24 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.616.71553](2026-06-23_26.616.71553.md) | `mac` | 2026-06-23 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.616.51431](2026-06-21_26.616.51431.md) | `mac` | 2026-06-21 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.616.41845](2026-06-20_26.616.41845.md) | `mac` | 2026-06-20 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.616.32156](2026-06-19_26.616.32156.md) | `mac` | 2026-06-19 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.616.31447](2026-06-18_26.616.31447.md) | `mac` | 2026-06-18 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.616.30709](2026-06-18_26.616.30709.md) | `mac` | 2026-06-18 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.611.62324](2026-06-17_26.611.62324.md) | `mac` | 2026-06-17 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.611.61753](2026-06-17_26.611.61753.md) | `mac` | 2026-06-17 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.611.61049](2026-06-16_26.611.61049.md) | `mac` | 2026-06-16 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.609.71450](2026-06-16_26.609.71450.md) | `mac` | 2026-06-16 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.609.41114](2026-06-15_26.609.41114.md) | `mac` | 2026-06-15 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.609.30741](2026-06-11_26.609.30741.md) | `mac` | 2026-06-11 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.608.12217](2026-06-09_26.608.12217.md) | `mac` | 2026-06-09 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.602.71036](2026-06-09_26.602.71036.md) | `mac` | 2026-06-09 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.602.40724](2026-06-05_26.602.40724.md) | `mac` | 2026-06-05 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.602.30954](2026-06-04_26.602.30954.md) | `mac` | 2026-06-04 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.601.21317](2026-06-02_26.601.21317.md) | `mac` | 2026-06-02 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.601.20914](2026-06-02_26.601.20914.md) | `mac` | 2026-06-02 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.527.60818](2026-06-01_26.527.60818.md) | `mac` | 2026-06-01 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.527.31326](2026-05-29_26.527.31326.md) | `mac` | 2026-05-29 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.527.30818](2026-05-29_26.527.30818.md) | `mac` | 2026-05-29 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.519.41501](2026-05-23_26.519.41501.md) | `mac` | 2026-05-23 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.519.31651](2026-05-22_26.519.31651.md) | `mac` | 2026-05-22 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.519.22136](2026-05-21_26.519.22136.md) | `mac` | 2026-05-21 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.513.31313](2026-05-16_26.513.31313.md) | `mac` | 2026-05-16 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.513.20950](2026-05-14_26.513.20950.md) | `mac` | 2026-05-14 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.506.31421](2026-05-08_26.506.31421.md) | `mac` | 2026-05-08 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.506.31004](2026-05-08_26.506.31004.md) | `mac` | 2026-05-08 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.506.21252](2026-05-07_26.506.21252.md) | `mac` | 2026-05-07 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.429.61741](2026-05-05_26.429.61741.md) | `mac` | 2026-05-05 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.429.30905](2026-05-01_26.429.30905.md) | `mac` | 2026-05-01 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.429.20946](2026-04-30_26.429.20946.md) | `mac` | 2026-04-30 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.422.71525](2026-04-29_26.422.71525.md) | `mac` | 2026-04-29 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.422.62136](2026-04-28_26.422.62136.md) | `mac` | 2026-04-28 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.422.30944](2026-04-24_26.422.30944.md) | `mac` | 2026-04-24 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.422.21637](2026-04-24_26.422.21637.md) | `mac` | 2026-04-24 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.422.21459](2026-04-23_26.422.21459.md) | `mac` | 2026-04-23 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.422.20832](2026-04-23_26.422.20832.md) | `mac` | 2026-04-23 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.417.41555](2026-04-20_26.417.41555.md) | `mac` | 2026-04-20 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.417.40842](2026-04-20_26.417.40842.md) | `mac` | 2026-04-20 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.415.40636](2026-04-18_26.415.40636.md) | `mac` | 2026-04-18 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.415.32059](2026-04-18_26.415.32059.md) | `mac` | 2026-04-18 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.415.30602](2026-04-17_26.415.30602.md) | `mac` | 2026-04-17 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.415.21839](2026-04-17_26.415.21839.md) | `mac` | 2026-04-17 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.415.20818](2026-04-16_26.415.20818.md) | `mac` | 2026-04-16 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.409.20454](2026-04-11_26.409.20454.md) | `mac` | 2026-04-11 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.406.40811](2026-04-10_26.406.40811.md) | `mac` | 2026-04-10 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.406.31014](2026-04-08_26.406.31014.md) | `mac` | 2026-04-08 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.325.31654](2026-03-28_26.325.31654.md) | `mac` | 2026-03-28 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.325.21211](2026-03-26_26.325.21211.md) | `mac` | 2026-03-26 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.324.21641](2026-03-26_26.324.21641.md) | `mac` | 2026-03-26 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.324.21329](2026-03-25_26.324.21329.md) | `mac` | 2026-03-25 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.323.20928](2026-03-24_26.323.20928.md) | `mac` | 2026-03-24 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.318.11754](2026-03-19_26.318.11754.md) | `mac` | 2026-03-19 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.317.21539](2026-03-19_26.317.21539.md) | `mac` | 2026-03-19 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.313.41514](2026-03-17_26.313.41514.md) | `mac` | 2026-03-17 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.313.41036](2026-03-16_26.313.41036.md) | `mac` | 2026-03-16 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.311.21342](2026-03-12_26.311.21342.md) | `mac` | 2026-03-12 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.309.31024](2026-03-12_26.309.31024.md) | `mac` | 2026-03-12 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.305.950](2026-03-05_26.305.950.md) | `mac` | 2026-03-05 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.303.1606](2026-03-04_26.303.1606.md) | `mac` | 2026-03-04 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.228.1430](2026-02-28_26.228.1430.md) | `mac` | 2026-02-28 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.227.1448](2026-02-28_26.227.1448.md) | `mac` | 2026-02-28 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.226.940](2026-02-26_26.226.940.md) | `mac` | 2026-02-26 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.224.1209](2026-02-24_26.224.1209.md) | `mac` | 2026-02-24 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.217.1959](2026-02-18_26.217.1959.md) | `mac` | 2026-02-18 | `TODO` (`mac`) — _detailed diff pending_ |
| [26.212.1823](2026-02-13_26.212.1823.md) | `mac` | 2026-02-13 | `TODO` (`mac`) — _detailed diff pending_ |
| [260212.1136](2026-02-12_260212.1136.md) | `mac` | 2026-02-12 | `TODO` (`mac`) — _detailed diff pending_ |
| [260210.1703](2026-02-11_260210.1703.md) | `mac` | 2026-02-11 | `TODO` (`mac`) — _detailed diff pending_ |
| [260208.1016](2026-02-08_260208.1016.md) | `mac` | 2026-02-08 | `TODO` (`mac`) — _detailed diff pending_ |
| [260206.1448](2026-02-06_260206.1448.md) | `mac` | 2026-02-06 | `TODO` (`mac`) — _detailed diff pending_ |
| [260206.1259](2026-02-06_260206.1259.md) | `mac` | 2026-02-06 | `TODO` (`mac`) — _detailed diff pending_ |
| [260205.1301](2026-02-05_260205.1301.md) | `mac` | 2026-02-05 | `TODO` (`mac`) — _detailed diff pending_ |
| [260205.0946](2026-02-05_260205.0946.md) | `mac` | 2026-02-05 | `TODO` (`mac`) — _detailed diff pending_ |
| [260204.1342](2026-02-04_260204.1342.md) | `mac` | 2026-02-04 | `TODO` (`mac`) — _detailed diff pending_ |
| [260203.1501](2026-02-03_260203.1501.md) | `mac` | 2026-02-03 | `TODO` (`mac`) — _detailed diff pending_ |
| [260202.0859](2026-02-02_260202.0859.md) | `mac` | 2026-02-02 | `TODO` (`mac`) — _detailed diff pending_ |

## `1.x` Mobile & Legacy macOS Series (`ios` / `android` / `mac`, Newest → Oldest)

| Version | Platforms | Release Date | Key Changes |
|---|---|---|---|
| [android-1.2026.342](2026-12-13_android-1.2026.342.md) | `android` | 2026-12-13 (Play) | Static split-XAPK diff (`1.2026.335` / `2633521` → `1.2026.342` / `2634224`, same `20`-APK split composition, XAPK `+2.71` MB / `+1.8%`, `base` `−746` KB, `arm64_v8a` `+3.05` MB, full `10 → 11` DEX `98,316 → 98,351` classes [`+643 / −608`]): completes ad personalization consent layer (full English preference copy, `+4` `ChatgptAds*` events, Bazaar consent Lottie, `ad_reveal_animation_enabled`/`personalization_enabled`); strips multiplayer / collaborative editor (`98` `collaborativeeditor` + `19` `multiplayer` classes, `2` Valdi modules, native symbols, `101 → 2` strings); slims `codexremote` (`53 → 5` classes, Slingshot `43 → 4` strings, `CodexRemoteWidgetActivity` → `<activity-alias>`, preserving `codex://threads/`, `38 ↔ 38` bridge classes, `codex_app` `15 ↔ 15` & MCP `2026-07-28`); repacks all `119` Valdi modules (`+7 / −2`, minified JS + `.map` + `.valdi-sha256`, ~50% smaller, `0` hits for `codex_feature`), upgrades `libopenai_xplat_export.so` (`+201.9` KB: `quickjs-2026-06-04-valdi-v4`, `Valdi::JavaScriptBytecodeCache`, CSS animation/transition engine, modern JS/selection APIs), and adds `libconscrypt_jni.so` (`2.83` MB, `bundled_conscrypt_enabled`, MTC/ML-DSA/ML-KEM/X-Wing) + `libopenai_system_properties.so` (`arm64` `.so` `11 → 13`, `META-INF` `137 ↔ 137` unchanged); manifest adds `VIBRATE` (`88 → 89`), `DefaultAssistantHintActivity`/`AssistantUpdateReceiver`, `com.transsion.appmarket.data` query, and `/skills` + `/persimmon/reward` deep links (`212 → 214`); wires Passkeys, virtual-card Wallet, Credits checkout, approved purchases, online data removal, Santa voice, Dot-gated screen reading, Workbook (`"Never infer A1"`), Topics, Community pin/try, image Layers, Pages/Spaces Trash, `67` KMP dictation `.cvr` (`42+` languages), and `+40` `protobuf_analytics_events` (`791 → 831`; strict `gpt-*` `9 ↔ 9`, broad `59 → 57` removing `gpt-multiplayer`/`gpt-header`) |
| [android-1.2026.335](2026-12-05_android-1.2026.335.md) | `android` | 2026-12-05 (Play) | Static split-XAPK diff (`1.2026.328` / `2632815` → `1.2026.335` / `2633521`, split count `4 → 20` APKs, full `11 → 10` DEX `99,337 → 98,316` classes): strips entire `kotlin-reflect` (`Lkotlin/reflect/*` `1,379 → 0`, `base` `−35.7 KB`), upgrades Compose `1.12.1 → 1.13.0` / `material3 1.5.0` (`+material3-ripple`) / `emoji2 1.7.0` / `graphics-path 1.1.0` / `savedstate 1.5.0`; lowers `minSdkVersion 32 → 29` (permissions `88 ↔ 88`, components `139 ↔ 139`, `<queries>` `+VIEW chatgpt`, deep link `+codex://threads/`); lands Codex History host bridge (`14` `codex_feature` + `3` `codex.api` classes, `threadAccess`, subagent read-only copy; `0` hits across `114` `.valdimodule`, JS bundle OTA/absent); MCP `2026-07-28` & `codex_app` (`27 ↔ 27`) unchanged; `libopenai_xplat_export.so` `+66.0 KB` (Valdi DIL CSS engine); `valdimodule` `113 → 114` (`+platform_native_ui`, `valdi_ui_theme` `3×`); wires Community posts/profiles, Team chat + SMS approval, screen-access consent, SQLite `outboxRow` + `OutboxDrainWorker`, Fast mode, Dot color/Cloud environments, Usage Insights, and `+3` `protobuf_analytics_events` (`788 → 791`; `gpt-*` `9 ↔ 9`) |
| [android-1.2026.328](2026-11-28_android-1.2026.328.md) | `android` | 2026-11-28 (Play) | Static split-XAPK diff (`1.2026.321` / `2632129` → `1.2026.328` / `2632815`, full `10 → 11` DEX `97,341 → 99,337` classes): removes `codex.exec_server.relay.v1.*` (7 types) / `[mcp_servers.android_native]` / `/system/bin/sh` for `OfflineRelay` + RMCP headers + `android_phone_plugin_ids`, MCP `2026-07-28` parity, RPC `+thread/reverted` (`91 → 92`), Codex Computer Use (`+3` events / `+14` enums, `NOVNC`/`WEBRTC`), `chatgpt_maltese` (`529 B → 60.8 KB` uncompressed, 11 classes), `+1` permission (`CREDENTIAL_MANAGER_QUERY_CANDIDATE_CREDENTIALS`, `87 → 88`), `+1` query (`VOICE_INPUT_SETTINGS`), `/health` deep links, `valdimodule` `111 → 113` (`chatgpt_finance_connections` `+355.3 KB`, `+chatgpt_followups`, `+dil_plot`), `libopenai_xplat_export.so` `+153.9 KB`, `protobuf_analytics_events` `739 → 745`, and `gpt-*` `9 ↔ 9` (`+6 Astra`/`6 Sol` labels) |
| [android-1.2026.314](2026-11-16_android-1.2026.314.md) | `android` | 2026-11-16 (APKPure) | Static split-XAPK diff (`1.2026.307` / `2630718` → `1.2026.314` / `2631431`, static client wiring only): `RmcpHttp2Server` + Netty `4.1.140.Final` & `x-codex-rmcp-grant` strings, MCP `DiscoverRequest*`/`mcp/skill`, RPC `+thread/delete` (`-thread/realtime/listVoices`), mobile `CodexRemote*` Compose UI, `+2` permissions (`CALL_PHONE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`), `DeviceNotificationListener` / `ReadAloudPlaybackService`, `valdimodule` `118 → 121`, `DEX` `91,702 → 94,565`, and reduced sampled 3D Orbit assets (`assets/orbit-bundled/{descriptor,metadata}.json` retained) |
| [1.2026.307](2026-11-09_1.2026.307.md) | `ios`, `android` | 2026-11-09 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.300](2026-11-05_1.2026.300.md) | `ios`, `android` | 2026-11-05 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [android-1.2026.300](2026-10-31_android-1.2026.300.md) | `android` | 2026-10-31 | Embedded `android executor` local MCP server, official MCP Kotlin SDK & Elicitation loop, Noise-encrypted `exec-server` relay, Health Connect, and post-quantum device key onboarding |
| [1.0.0028](2026-10-30_1.0.0028.md) | `android` | 2026-10-30 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2026.286](2026-10-24_1.2026.286.md) | `ios`, `android` | 2026-10-24 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.293](2026-10-23_1.2026.293.md) | `ios`, `android` | 2026-10-23 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.279](2026-10-17_1.2026.279.md) | `ios`, `android` | 2026-10-17 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.272](2026-10-08_1.2026.272.md) | `ios`, `android` | 2026-10-08 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.267](2026-10-03_1.2026.267.md) | `ios` | 2026-10-03 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2026.266](2026-10-01_1.2026.266.md) | `ios` | 2026-10-01 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2026.265](2026-09-30_1.2026.265.md) | `ios`, `android` | 2026-09-30 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2024.094](2026-09-29_1.2024.094.md) | `android` | 2026-09-29 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2026.258](2026-09-24_1.2026.258.md) | `ios`, `android` | 2026-09-24 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.251](2026-09-20_1.2026.251.md) | `ios`, `android` | 2026-09-20 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.244](2026-09-10_1.2026.244.md) | `ios`, `android` | 2026-09-10 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.237](2026-09-03_1.2026.237.md) | `ios`, `android` | 2026-09-03 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.230](2026-08-28_1.2026.230.md) | `ios`, `android` | 2026-08-28 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.216](2026-08-28_1.2026.216.md) | `android` | 2026-08-28 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2026.224](2026-08-23_1.2026.224.md) | `ios` | 2026-08-23 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2026.223](2026-08-20_1.2026.223.md) | `ios`, `android` | 2026-08-20 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.209](2026-08-09_1.2026.209.md) | `ios`, `android` | 2026-08-09 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.174](2026-08-06_1.2026.174.md) | `android` | 2026-08-06 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2026.202](2026-07-28_1.2026.202.md) | `ios`, `android` | 2026-07-28 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.090](2026-07-25_1.2026.090.md) | `android` | 2026-07-25 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2026.195](2026-07-22_1.2026.195.md) | `ios`, `android` | 2026-07-22 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2023.285](2026-07-13_1.2023.285.md) | `android` | 2026-07-13 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2026.188](2026-07-12_1.2026.188.md) | `ios`, `android` | 2026-07-12 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.183](2026-07-09_1.2026.183.md) | `mac`, `ios` | 2026-07-09 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2026.182](2026-07-09_1.2026.182.md) | `ios` | 2026-07-09 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.0.0016](2026-07-09_1.0.0016.md) | `android` | 2026-07-09 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2026.181](2026-07-07_1.2026.181.md) | `ios`, `android` | 2026-07-07 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2024.010](2026-06-30_1.2024.010.md) | `android` | 2026-06-30 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2026.167](2026-06-21_1.2026.167.md) | `ios`, `android` | 2026-06-21 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.160](2026-06-17_1.2026.160.md) | `mac`, `ios`, `android` | 2026-06-17 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2026.153](2026-06-10_1.2026.153.md) | `mac`, `ios`, `android` | 2026-06-10 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2026.146](2026-06-02_1.2026.146.md) | `ios`, `android` | 2026-06-02 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.119](2026-06-01_1.2026.119.md) | `mac` | 2026-06-01 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2026.139](2026-05-29_1.2026.139.md) | `ios`, `android` | 2026-05-29 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.020](2026-05-27_1.2026.020.md) | `android` | 2026-05-27 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2026.132](2026-05-20_1.2026.132.md) | `ios` | 2026-05-20 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2026.125](2026-05-12_1.2026.125.md) | `ios`, `android` | 2026-05-12 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.118](2026-05-06_1.2026.118.md) | `mac`, `ios`, `android` | 2026-05-06 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2026.111](2026-04-27_1.2026.111.md) | `android` | 2026-04-27 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2026.104](2026-04-21_1.2026.104.md) | `mac`, `ios`, `android` | 2026-04-21 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2026.099](2026-04-20_1.2026.099.md) | `mac` | 2026-04-20 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2026.098](2026-04-18_1.2026.098.md) | `mac` | 2026-04-18 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2026.097](2026-04-16_1.2026.097.md) | `mac`, `ios`, `android` | 2026-04-16 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2026.051](2026-04-10_1.2026.051.md) | `mac` | 2026-04-10 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2026.079](2026-04-03_1.2026.079.md) | `ios` | 2026-04-03 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2026.078](2026-04-02_1.2026.078.md) | `ios` | 2026-04-02 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2026.083](2026-03-30_1.2026.083.md) | `android` | 2026-03-30 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2026.077](2026-03-28_1.2026.077.md) | `ios` | 2026-03-28 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2026.049](2026-03-27_1.2026.049.md) | `mac` | 2026-03-27 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2026.076](2026-03-25_1.2026.076.md) | `ios`, `android` | 2026-03-25 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.069](2026-03-18_1.2026.069.md) | `ios`, `android` | 2026-03-18 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.062](2026-03-11_1.2026.062.md) | `ios`, `android` | 2026-03-11 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2026.055](2026-03-04_1.2026.055.md) | `ios`, `android` | 2026-03-04 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2024.131](2026-03-02_1.2024.131.md) | `android` | 2026-03-02 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2025.364](2026-02-28_1.2025.364.md) | `android` | 2026-02-28 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2026.048](2026-02-25_1.2026.048.md) | `mac`, `ios`, `android` | 2026-02-25 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2026.041](2026-02-18_1.2026.041.md) | `mac`, `ios`, `android` | 2026-02-18 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2026.034](2026-02-08_1.2026.034.md) | `ios`, `android` | 2026-02-08 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2023.319](2026-02-08_1.2023.319.md) | `android` | 2026-02-08 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2023.340](2026-02-02_1.2023.340.md) | `android` | 2026-02-02 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2026.027](2026-01-30_1.2026.027.md) | `mac`, `ios`, `android` | 2026-01-30 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2026.014](2026-01-29_1.2026.014.md) | `mac` | 2026-01-29 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2026.013](2026-01-16_1.2026.013.md) | `mac`, `ios`, `android` | 2026-01-16 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2026.006](2026-01-09_1.2026.006.md) | `mac`, `ios`, `android` | 2026-01-09 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.358](2026-01-09_1.2025.358.md) | `ios` | 2026-01-09 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2025.357](2025-12-27_1.2025.357.md) | `ios`, `android` | 2025-12-27 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2025.350](2025-12-23_1.2025.350.md) | `mac`, `ios`, `android` | 2025-12-23 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2023.307](2025-12-19_1.2023.307.md) | `android` | 2025-12-19 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2025.343](2025-12-16_1.2025.343.md) | `mac`, `ios`, `android` | 2025-12-16 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.336](2025-12-13_1.2025.336.md) | `ios`, `android` | 2025-12-13 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2023.352](2025-12-11_1.2023.352.md) | `android` | 2025-12-11 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2025.330](2025-12-06_1.2025.330.md) | `mac`, `ios` | 2025-12-06 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2025.329](2025-12-03_1.2025.329.md) | `mac`, `ios`, `android` | 2025-12-03 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.322](2025-11-25_1.2025.322.md) | `mac`, `ios`, `android` | 2025-11-25 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.315](2025-11-17_1.2025.315.md) | `mac`, `ios`, `android` | 2025-11-17 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.283](2025-11-17_1.2025.283.md) | `android` | 2025-11-17 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2025.308](2025-11-10_1.2025.308.md) | `mac`, `ios`, `android` | 2025-11-10 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.301](2025-11-04_1.2025.301.md) | `mac`, `ios` | 2025-11-04 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2025.302](2025-11-03_1.2025.302.md) | `android` | 2025-11-03 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2025.294](2025-10-27_1.2025.294.md) | `mac`, `ios`, `android` | 2025-10-27 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.287](2025-10-23_1.2025.287.md) | `ios`, `android` | 2025-10-23 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2025.281](2025-10-18_1.2025.281.md) | `ios` | 2025-10-18 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2025.280](2025-10-15_1.2025.280.md) | `mac`, `ios` | 2025-10-15 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2025.274](2025-10-11_1.2025.274.md) | `ios` | 2025-10-11 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2025.273](2025-10-04_1.2025.273.md) | `mac`, `ios`, `android` | 2025-10-04 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.266](2025-10-01_1.2025.266.md) | `ios`, `android` | 2025-10-01 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2025.261](2025-09-26_1.2025.261.md) | `ios` | 2025-09-26 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2025.260](2025-09-23_1.2025.260.md) | `mac`, `ios` | 2025-09-23 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2025.259](2025-09-23_1.2025.259.md) | `ios`, `android` | 2025-09-23 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2023.256](2025-09-23_1.2023.256.md) | `android` | 2025-09-23 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2025.252](2025-09-16_1.2025.252.md) | `mac`, `ios`, `android` | 2025-09-16 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.245](2025-09-09_1.2025.245.md) | `mac`, `ios`, `android` | 2025-09-09 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.238](2025-09-03_1.2025.238.md) | `mac`, `ios` | 2025-09-03 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2025.232](2025-08-29_1.2025.232.md) | `ios` | 2025-08-29 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2025.231](2025-08-26_1.2025.231.md) | `mac`, `ios`, `android` | 2025-08-26 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.0.0031](2025-08-24_1.0.0031.md) | `android` | 2025-08-24 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2025.224](2025-08-19_1.2025.224.md) | `mac`, `ios`, `android` | 2025-08-19 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.218](2025-08-13_1.2025.218.md) | `mac` | 2025-08-13 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2025.217](2025-08-08_1.2025.217.md) | `mac`, `ios`, `android` | 2025-08-08 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.211](2025-08-08_1.2025.211.md) | `ios` | 2025-08-08 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2025.210](2025-08-05_1.2025.210.md) | `mac`, `ios`, `android` | 2025-08-05 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.204](2025-08-01_1.2025.204.md) | `ios` | 2025-08-01 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2025.203](2025-07-29_1.2025.203.md) | `mac`, `ios` | 2025-07-29 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2025.196](2025-07-22_1.2025.196.md) | `mac`, `ios`, `android` | 2025-07-22 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.189](2025-07-13_1.2025.189.md) | `mac`, `ios`, `android` | 2025-07-13 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.182](2025-07-11_1.2025.182.md) | `android` | 2025-07-11 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2025.175](2025-06-29_1.2025.175.md) | `mac`, `ios`, `android` | 2025-06-29 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.168](2025-06-23_1.2025.168.md) | `mac`, `ios`, `android` | 2025-06-23 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2024.080](2025-06-20_1.2024.080.md) | `android` | 2025-06-20 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2025.161](2025-06-17_1.2025.161.md) | `mac`, `ios`, `android` | 2025-06-17 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.155](2025-06-12_1.2025.155.md) | `ios` | 2025-06-12 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2025.154](2025-06-10_1.2025.154.md) | `mac`, `ios`, `android` | 2025-06-10 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2024.212](2025-06-10_1.2024.212.md) | `android` | 2025-06-10 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2024.066](2025-06-10_1.2024.066.md) | `android` | 2025-06-10 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2025.147](2025-06-03_1.2025.147.md) | `mac`, `ios`, `android` | 2025-06-03 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.140](2025-05-23_1.2025.140.md) | `mac`, `ios`, `android` | 2025-05-23 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.133](2025-05-19_1.2025.133.md) | `mac`, `ios`, `android` | 2025-05-19 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.126](2025-05-14_1.2025.126.md) | `mac`, `ios`, `android` | 2025-05-14 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.119](2025-05-06_1.2025.119.md) | `mac`, `ios`, `android` | 2025-05-06 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.112](2025-04-29_1.2025.112.md) | `mac`, `ios`, `android` | 2025-04-29 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.105](2025-04-16_1.2025.105.md) | `mac`, `ios`, `android` | 2025-04-16 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.098](2025-04-13_1.2025.098.md) | `mac`, `ios`, `android` | 2025-04-13 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.091](2025-04-02_1.2025.091.md) | `mac`, `ios`, `android` | 2025-04-02 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.0.0035](2025-03-30_1.0.0035.md) | `android` | 2025-03-30 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2025.084](2025-03-27_1.2025.084.md) | `mac`, `ios`, `android` | 2025-03-27 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.078](2025-03-26_1.2025.078.md) | `mac` | 2025-03-26 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2025.077](2025-03-21_1.2025.077.md) | `mac`, `ios`, `android` | 2025-03-21 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.070](2025-03-18_1.2025.070.md) | `mac`, `ios`, `android` | 2025-03-18 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2024.303](2025-03-17_1.2024.303.md) | `android` | 2025-03-17 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2024.366](2025-03-16_1.2024.366.md) | `android` | 2025-03-16 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2024.352](2025-03-16_1.2024.352.md) | `android` | 2025-03-16 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2025.028](2025-03-15_1.2025.028.md) | `android` | 2025-03-15 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2025.063](2025-03-11_1.2025.063.md) | `mac`, `ios`, `android` | 2025-03-11 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.057](2025-03-05_1.2025.057.md) | `mac`, `ios` | 2025-03-05 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2025.056](2025-03-04_1.2025.056.md) | `ios`, `android` | 2025-03-04 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2025.049](2025-02-21_1.2025.049.md) | `mac`, `ios`, `android` | 2025-02-21 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.043](2025-02-20_1.2025.043.md) | `mac`, `ios` | 2025-02-20 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2025.042](2025-02-20_1.2025.042.md) | `ios`, `android` | 2025-02-20 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2025.036](2025-02-12_1.2025.036.md) | `mac`, `ios` | 2025-02-12 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2025.035](2025-02-12_1.2025.035.md) | `ios`, `android` | 2025-02-12 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2025.032](2025-02-08_1.2025.032.md) | `mac` | 2025-02-08 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2025.031](2025-02-04_1.2025.031.md) | `mac`, `ios` | 2025-02-04 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2025.030](2025-02-04_1.2025.030.md) | `ios` | 2025-02-04 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2025.029](2025-02-03_1.2025.029.md) | `ios` | 2025-02-03 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2025.021](2025-01-28_1.2025.021.md) | `mac`, `ios`, `android` | 2025-01-28 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2025.014](2025-01-22_1.2025.014.md) | `mac`, `ios` | 2025-01-22 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2023.347](2025-01-22_1.2023.347.md) | `android` | 2025-01-22 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2023.279](2025-01-22_1.2023.279.md) | `android` | 2025-01-22 | `TODO` (`android`) — _detailed diff pending_ |
| [1.0.0023](2025-01-22_1.0.0023.md) | `android` | 2025-01-22 | `TODO` (`android`) — _detailed diff pending_ |
| [1.0.0022](2025-01-22_1.0.0022.md) | `android` | 2025-01-22 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2025.009](2025-01-17_1.2025.009.md) | `mac` | 2025-01-17 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2025.007](2025-01-14_1.2025.007.md) | `mac`, `ios`, `android` | 2025-01-14 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2024.348](2025-01-08_1.2024.348.md) | `mac`, `ios` | 2025-01-08 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2024.359](2025-01-06_1.2024.359.md) | `android` | 2025-01-06 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2024.347](2024-12-20_1.2024.347.md) | `ios` | 2024-12-20 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2024.346](2024-12-18_1.2024.346.md) | `mac`, `ios` | 2024-12-18 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2024.345](2024-12-17_1.2024.345.md) | `ios` | 2024-12-17 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.0.0026](2024-12-14_1.0.0026.md) | `android` | 2024-12-14 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2024.339](2024-12-12_1.2024.339.md) | `mac`, `ios` | 2024-12-12 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2024.338](2024-12-11_1.2024.338.md) | `ios` | 2024-12-11 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2024.332](2024-12-06_1.2024.332.md) | `mac`, `ios` | 2024-12-06 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2024.325](2024-11-26_1.2024.325.md) | `mac`, `ios` | 2024-11-26 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2024.324](2024-11-26_1.2024.324.md) | `ios` | 2024-11-26 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2024.318](2024-11-22_1.2024.318.md) | `ios` | 2024-11-22 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2024.317](2024-11-20_1.2024.317.md) | `mac`, `ios`, `android` | 2024-11-20 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2024.310](2024-11-14_1.2024.310.md) | `mac`, `ios`, `android` | 2024-11-14 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2024.304](2024-11-05_1.2024.304.md) | `mac`, `ios` | 2024-11-05 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2024.297](2024-10-31_1.2024.297.md) | `ios` | 2024-10-31 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.2024.296](2024-10-30_1.2024.296.md) | `mac`, `ios` | 2024-10-30 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2024.289](2024-10-22_1.2024.289.md) | `mac`, `ios` | 2024-10-22 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2024.282](2024-10-15_1.2024.282.md) | `mac`, `ios`, `android` | 2024-10-15 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2024.275](2024-10-08_1.2024.275.md) | `mac`, `ios` | 2024-10-08 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2024.268](2024-10-01_1.2024.268.md) | `mac`, `ios` | 2024-10-01 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2024.262](2024-09-26_1.2024.262.md) | `ios`, `android` | 2024-09-26 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.2024.261](2024-09-23_1.2024.261.md) | `mac`, `ios`, `android` | 2024-09-23 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2024.254](2024-09-17_1.2024.254.md) | `mac`, `ios` | 2024-09-17 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2024.247](2024-09-10_1.2024.247.md) | `mac`, `ios`, `android` | 2024-09-10 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2024.240](2024-09-05_1.2024.240.md) | `mac`, `ios`, `android` | 2024-09-05 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [1.2024.233](2024-08-27_1.2024.233.md) | `mac`, `ios` | 2024-08-27 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [1.2024.227](2024-08-21_1.2024.227.md) | `mac` | 2024-08-21 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2024.226](2024-08-20_1.2024.226.md) | `mac`, `android` | 2024-08-20 | `TODO` (`mac`, `android`) — _detailed diff pending_ |
| [1.2024.219](2024-08-13_1.2024.219.md) | `mac`, `android` | 2024-08-13 | `TODO` (`mac`, `android`) — _detailed diff pending_ |
| [1.2024.206](2024-07-31_1.2024.206.md) | `mac` | 2024-07-31 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2024.199](2024-07-23_1.2024.199.md) | `mac` | 2024-07-23 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2024.179](2024-07-08_1.2024.179.md) | `mac` | 2024-07-08 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2024.177](2024-07-05_1.2024.177.md) | `android` | 2024-07-05 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2024.171](2024-07-03_1.2024.171.md) | `mac` | 2024-07-03 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2024.170](2024-06-25_1.2024.170.md) | `mac` | 2024-06-25 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2024.163](2024-06-17_1.2024.163.md) | `mac` | 2024-06-17 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2024.157](2024-06-12_1.2024.157.md) | `mac` | 2024-06-12 | `TODO` (`mac`) — _detailed diff pending_ |
| [2.0](2024-06-10_2.0.md) | `mac` | 2024-06-10 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2024.152](2024-06-05_1.2024.152.md) | `mac` | 2024-06-05 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2024.144](2024-05-30_1.2024.144.md) | `mac` | 2024-05-30 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2024.143](2024-05-28_1.2024.143.md) | `android` | 2024-05-28 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2024.139](2024-05-24_1.2024.139.md) | `android` | 2024-05-24 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2024.138](2024-05-23_1.2024.138.md) | `mac` | 2024-05-23 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2024.137](2024-05-22_1.2024.137.md) | `mac` | 2024-05-22 | `TODO` (`mac`) — _detailed diff pending_ |
| [1.2024.136](2024-05-21_1.2024.136.md) | `mac`, `android` | 2024-05-21 | `TODO` (`mac`, `android`) — _detailed diff pending_ |
| [1.2024.115](2024-04-30_1.2024.115.md) | `android` | 2024-04-30 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2024.003](2024-01-08_1.2024.003.md) | `android` | 2024-01-08 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2023.275](2023-10-03_1.2023.275.md) | `android` | 2023-10-03 | `TODO` (`android`) — _detailed diff pending_ |
| [1.2023.270](2023-09-28_1.2023.270.md) | `android` | 2023-09-28 | `TODO` (`android`) — _detailed diff pending_ |
| [1.0.0030](2023-08-09_1.0.0030.md) | `android` | 2023-08-09 | `TODO` (`android`) — _detailed diff pending_ |
