# Material Cookie Clicker

A bakery-arcade cookie clicker for Windows, built with Electron. Click a cookie, buy generators
that bake cookies for you, spend upgrades to multiply the rate, unlock achievements, and ascend
through prestige to trade progress for a permanent multiplier.

粵語摘要：呢個係一隻 Windows 桌面版嘅曲奇餅點擊遊戲，用 Electron 起,支援英文、廣東話同雙語模式。

> [!NOTE]
> The verified published baseline is
> [`v0.2.55`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/releases/tag/v0.2.55)
> at commit `a98e38c07423a7cfb4cb3190412884a404a7245e`, published 2026-08-19. It ships an unsigned
> Squirrel.Windows setup executable, `RELEASES`, a full `.nupkg`, and a reconciled changelog
> manifest. The repository's
> [per-surface completeness inventory](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/completeness.md)
> is the authoritative record of what is verified, implemented-with-evidence-pending, partial,
> logic-only, or not implemented — this wiki summarizes it but never overrides it.

This wiki is a public reference. It describes only what the repository's own source and inventory
show as implemented; it does not describe planned or aspirational behavior as shipped. Where a
surface is source-complete but still missing built-artifact interaction or capture evidence, that
distinction is kept rather than smoothed over, because that is exactly what the project's own
completeness inventory records.

## What it is

An incremental (idle/clicker) game distributed as a full Windows desktop application rather than a
browser page. It ships in English, Hong Kong Cantonese, and a bilingual mode, plus two
independently persisted 1-to-5 "funny level" humour sliders (one per language). The core game loop
works entirely offline — no network connection is required to play.

The project's defining structural idea is that its own application tooling — command palette,
regex builder, authenticator, file converter, local Ollama model manager, appearance editor,
notification centre, local Git-backed history, scheduled settings, narrator, exports, and bulk
actions — doubles as **in-game unlockable tools** the player discovers as they progress, each
granting a small gameplay bonus. See [Tools](Tools) for how that "tech tree" works and how it is
verified not to gate the underlying application feature.

## Install

Download the Windows installer from the
[`v0.2.55` release page](https://github.com/Ding-Ding-Projects/material-cookie-clicker/releases/tag/v0.2.55).
It is an **unsigned** Squirrel.Windows `Setup.exe` — Windows will show an unknown-publisher/
SmartScreen warning, because code signing is permanently out of scope for this project (see
[Build and Release](Build-and-Release)). The installer ships `RELEASES` and a full `.nupkg` beside
the setup executable and supports the app's own in-place automatic-update mechanism afterward.

## Build it yourself

The repository root carries one-click build scripts:

- `build.bat` — installs every missing dependency and gets you a runnable build from a bare
  checkout, with a silent `/s` mode for unattended use.
- `build-installer.bat` — builds the same unsigned Squirrel.Windows installer CI publishes, and
  verifies the artifact's existence, size, and SHA-256 before reporting success.

See [Build and Release](Build-and-Release) for the full contract, including the dependency
bootstrap script and the CI/release workflow (which by standing project policy runs no tests or
lint — verification runs locally before a push).

## Table of contents

| Page | Covers |
| --- | --- |
| [Gameplay](Gameplay) | The click/CPS loop, the 21-tier generator ladder, graphics progression, golden-cookie events, minigames, Home construction, achievements, prestige |
| [Interface](Interface) | Tabbed navigation, Material Design 3 appearance, the settings surface, destructive-action confirmation, house ads |
| [Tools](Tools) | The twelve dual-purpose application/in-game tools and the tech tree that unlocks their bonus |
| [Build and Release](Build-and-Release) | The unsigned-installer policy, build scripts, dependency bootstrap, CI/release workflow, automatic updates |
| [Accessibility](Accessibility) | Keyboard and screen-reader operation, contrast, reduced motion |
| [Localization](Localization) | The three language modes and the two independent funny-level sliders |
| [Design Parity](Design-Parity) | The checked-in reference-app comparison system and its current red release verdict |
| [Architecture](Architecture) | Source layout, the shared `packages/surface-kernel`, main/renderer/preload split |
| [Testing and Evidence](Testing-and-Evidence) | The completeness-inventory contract, current test counts, capture evidence conventions |
| [Contributing](Contributing) | How to work in this repository, its documentation and commit conventions |
| [FAQ](FAQ) | Common questions about install, signing, save data, and project status |

## Links

- [Repository](https://github.com/Ding-Ding-Projects/material-cookie-clicker)
- [Documentation site](https://ding-ding-projects.github.io/material-cookie-clicker/)
- [Latest verified release (`v0.2.55`)](https://github.com/Ding-Ding-Projects/material-cookie-clicker/releases/tag/v0.2.55)
- [`docs/` in-repository documentation](https://github.com/Ding-Ding-Projects/material-cookie-clicker/tree/main/docs)
- [Per-surface completeness inventory](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/completeness.md)
- [Roadmap](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/ROADMAP.md)
