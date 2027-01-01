[中文](README.md) | [English](README.en.md)

# Sheep Loader

**Mod Loader and Toolchain for *Age of History 3***

Mod loading, runtime API, installation diagnostics, and release tools for PC (Windows and Linux via Wine) and Android. The current mainline version is **1.0.0**; the `loaderApi` compatibility contract is frozen, and both the PC loader and Android mainlines are now open source with public repositories at **1.0.0**.

> This organization only provides the loader, API, tools, examples, and documentation. It does not include any game files, APKs, game classes, or game assets. Please provide your own legal copy of the game before use.

> **Response to plagiarism claims:** The rainfall team should first learn how to copy sheep-loader properly before discussing whether I plagiarized them. Related articles: [`like_rf`](https://github.com/sheep-loader/like_rf).

## Repositories

| Repository | Contents | License |
|---|---|---|
| [`sheep-loader`](https://github.com/sheep-loader/sheep-loader) | **Public repository** (currently **1.0.0**): PC-side loader, `sheep-api`, `sheep-installer`, and documentation/examples. Supports Mixin/ASM (22 target classes / 67 hooks), data and language overrides, JSON patches, declarative rules, a JavaScript script sandbox, code mods, Scene2D custom UI, Mod Manager, diagnostics/rollback/safe mode, signatures, and update checks. | GPL-3.0-or-later or the Sheep Authorized Closed-Source License under written authorization |
| [`sheep-loader-android`](https://github.com/sheep-loader/sheep-loader-android) | **Public repository** (currently **1.0.0**): Sheep Mobile, Android APK local repackaging/resigning tools, mobile runtime DEX, and a shared PC baseline; supports data/rule/language overrides and DEX code mods. | Same as above (dual-licensed) |
| [`sheep-android-mixin`](https://github.com/sheep-loader/sheep-android-mixin) | Android Mixin translation MVP: translates JVM Mixin mods into a fixed Hook event backend on Android (`HEAD` / `RETURN` / `TAIL` for `@Inject`; currently 13 target methods). | Same as above (dual-licensed) |
| [`sheep-adwaita`](https://github.com/sheep-loader/sheep-adwaita) | Sheep Adwaita Theme: a GTK4 / libadwaita-inspired shared Scene2D UI theme and reusable component library for PC + Android; includes procedural light/dark tokens, buttons/inputs/lists/cards/dialogs/Toast and other widgets, plus a bilingual theme demo / settings page. | Same as above (dual-licensed) |
| [`sheep-mods`](https://github.com/sheep-loader/sheep-mods) | Standalone example and utility mods: the `sheep-fontfix` Chinese font fix (independent implementation, unrelated to 团协会; source in `font_chinese_fix/`), the Xuanxing Chinese localization v2.34 conversion package, the 8218 easter egg mod, and build tools. | Component-specific and third-party licenses apply separately (including OFL 1.1, CC BY-NC-SA 4.0, etc.) |
| `sheep-crypto` | **Private closed-source component**: the `sheep-crypt-v1` encrypted mod runtime, packaging tools, and reference key server. Not open source within this organization. | Proprietary; compiled artifacts may be redistributed free of charge, provided `Based on sheep-loader` and `Copyright (C) 2026 sheep_mc` are retained. |

## Core Capabilities

- **PC runtime**: Sponge Mixin / ASM bytecode transformation, data/asset/language overrides, JSON patches, rules, scripts, code mods, Scene2D UI, event and action APIs, plus installation, upgrades, rollback, diagnostics, safe mode, and startup recovery.
- **Android**: APK repackaging and resigning tools, mobile runtime DEX, fixed hook wrapper points, data/rule overrides, and DEX code mod loading; Mixin is converted into Android hooks by a PC-side translator.
- **API compatibility**: `loaderApi` uses SemVer range validation; since 0.9.3, API freezing and compatibility rules have been codified (0.9.0+ / 1.0). See `docs/API_STABILITY.en.md` in each repository for details.
- **Release and engineering**: GitHub Actions testing/releases, reproducible builds, `.sha256` verification, signatures, and update checks; release assets are distributed uniformly through each repository's **GitHub Releases**. The `release/` and `dist/` directories are not committed.

## Documentation and Community

- Usage, architecture, mod format, API, and build documentation are located in each repository's `README.md` and `docs/`.
- Before contributing, please read the repository's `CONTRIBUTING.md`, `CLA.md` (if applicable), and `CODE_OF_CONDUCT.md`; discuss core/roadmap changes with the maintainers first.
- Report security issues privately according to each repository's `SECURITY.md`; do not submit public issues.
- For support channels, see each repository's `SUPPORT.md` or contact the maintainer [`@sheep-mc`](https://github.com/sheep-mc) (QQ: `2138896671`).

## Licenses and Boundaries

- `sheep-loader`, `sheep-loader-android`, `sheep-android-mixin`, and `sheep-adwaita`: dual-licensed under **GPL-3.0-or-later** or the **Sheep Authorized Closed-Source License**; the closed-source option requires prior written authorization from the copyright holder `sheep_mc`, and the `Based on sheep-loader` notice and copyright notice must be retained.
- `sheep-crypto`: private closed-source software, not covered by GPL or any other open-source license; use is governed solely by `LICENSE` and separate written authorization. Compiled binaries may be redistributed free of charge, but `Based on sheep-loader` and `Copyright (C) 2026 sheep_mc` must be retained.
- Third-party fonts, localization text, and assets in `sheep-mods` are governed by their respective licenses and notices; see `THIRD-PARTY-NOTICES.md` and `.meta/NOTICE.md` in the corresponding directories for details.
- This organization does not include Age of History 3 game files, game classes, APKs, or copyrighted assets. Do not use this project to bypass game licenses, third-party DRM, or infringe the copyrights of others.
