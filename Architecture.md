# Architecture

Source: [`docs/README.md`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/README.md)
"Source layout" section, and the repository tree itself.

粵語摘要：項目係 Electron 應用,分咗 main / renderer / preload 三層,再有一個共用嘅 `surface-kernel` package 俾網站同桌面版一齊用邏輯（但唔共用打包）。

## High level

Material Cookie Clicker is an Electron desktop application for Windows. Electron applications split
into a privileged **main** process, a sandboxed **renderer** process (the UI), and a **preload**
bridge between them — this project follows that split, keeping vault access, filesystem writes, and
other privileged operations in `src/main/`, and UI/game rendering in `src/renderer/`.

## Source layout

| Path | What lives there |
| --- | --- |
| `src/renderer/screens/` | Top-level game screens — `CookieHero.tsx`, `ShopRail.tsx`, `HomeScreen.tsx`, `AchievementsScreen.tsx`, `PrestigeScreen.tsx`, `SettingsScreen.tsx`, `FactoryScreen.tsx`, `DieselDepot.tsx`, `MinigamesScreen.tsx`, `GoldenCookieStage.tsx`, `RandomEventStage.tsx`, `ApplicationToolsScreen.tsx`, and more |
| `src/renderer/components/` | Reusable UI: `DestructiveGate.tsx`, `CanonicalTabs.tsx`, `CanonicalCommandPalette.tsx`, `CanonicalNotifications.tsx`, `CanonicalNarrator.tsx`, `CanonicalVocabulary.tsx`, `BulkToolbar.tsx`, `SearchWithRegexBuilder.tsx` |
| `src/renderer/tools/` | The Application Tools destinations — `identity/` (appearance/logo), `converter/` (file converter), `ollama/` (local model manager), `security/` (authenticator, history, exports, scheduling, support tickets, status hub, changelog, offline docs) |
| `src/renderer/game/` | Renderer-side game glue: `copy.ts` (bilingual text), `app-settings.ts` (settings persistence), `AppSettingsContext.tsx`, `console-panels.ts`, `local-regex-search.ts` |
| `src/shared/game/` | Framework-neutral game domain logic shared by renderer and tests: `reducer.ts`, `cps.ts`, `generators.ts`, `save-codec.ts`, `migrations.ts`, `achievements.ts`, `prestige.ts`, `golden-cookie.ts`, `random-events.ts`, `minigames.ts`, `disclosure.ts`, `home-construction.ts`, `diesel-factory.ts`, `look-tiers.ts`, `control-unlocks.ts`, `tools.ts`, `security-scheduling.ts` |
| `src/main/` | Electron main-process services: `main.ts`, `game-save-service.ts`, `update-service.ts`, `diesel-ledger-service.ts`, `security-vault-service.ts`, `security-local-history.ts`, `converter-file-service.ts`, `converter-pdf-service.ts`, `converter-queue-store.ts` |
| `packages/surface-kernel/` | Framework-neutral TypeScript logic shared in spirit by the desktop app and the documentation site: search, tabs, notifications, history, exports, appearance overrides, colour, scheduling, narration, the authenticator, and locks (`src/locks.ts`) |
| `packages/local-ollama/` | The local Ollama model-manager logic package |
| `design/` | The Material Design 3 spec files the documentation and site draw tokens from, plus `design/reference-app/` (the design-parity reference renderer) and `design/parity/` (comparison inventory and evidence — see [Design Parity](Design-Parity)) |
| `docs/`, `site/` | The categorized in-repository documentation and the static documentation site |
| `tests/` | Vitest test suites — `tests/game/*.test.ts` (domain logic), `tests/completeness-inventory.test.ts` (guards `docs/completeness.md` itself), `tests/design-parity.test.ts`, and more |
| `captures/` | Committed screenshot evidence from the built application, catalogued in `captures/README.md` |

## The static site cannot literally import the shared packages

`site/` is a plain static site with no bundler in scope. Where it implements the same contract as
`packages/surface-kernel` — the regex builder and the colour translator, most visibly — it is a
**hand-written JavaScript port** that matches the kernel's documented semantics and constants, so a
pattern typed into the site behaves the same as one typed into the desktop app. Each such article
says plainly that it is a port, not a shared import, so nobody mistakes site behavior for proof that
the desktop kernel code actually ran.

## Tests as architecture documents

Because this project keeps a hand-written completeness inventory rather than a source-derived one
(see [Testing and Evidence](Testing-and-Evidence)), the test suite doubles as a map of what actually
exists: `tests/game/*.test.ts` names correspond directly to the domain modules under
`src/shared/game/`, and `tests/canonical-foundations.test.ts` / `tests/integration-canonical-tools.test.ts`
exercise the shared "canonical" foundation components (tabs, command palette, notifications, School
mode) that most `src/renderer/tools/` screens are built on top of.

## Suggested articles

- [Testing and Evidence](Testing-and-Evidence) — how this source layout is verified
- [Tools](Tools) — the `src/renderer/tools/` destinations, one per row
- [Design Parity](Design-Parity) — `design/reference-app/` and `design/parity/` in detail
