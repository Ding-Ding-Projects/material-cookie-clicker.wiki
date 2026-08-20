# Interface

Source: [`docs/interface/`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/tree/main/docs/interface).

粵語摘要：介面用 Material Design 3 嘅視覺語言,有分頁導覽、設定搜尋同「兩把鎖匙」確認機制,但完整程度未係一致。

## Current integration candidate

Candidate `43d2174bc2172d31e572d9668282764438e4d904` mounts four "Application tools" destinations
in source, but it has not itself been published or installed for verification. The latest
published, verified release remains
[`v0.2.55`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/releases/tag/v0.2.55).

| Surface group | Current source state | Remaining boundary |
| --- | --- | --- |
| Identity, logo, and appearance | Presets/custom-logo processing, identity storage, colors, and per-element appearance controls are mounted. | Localization is incomplete; installed interaction, converted-logo proof, and current captures are pending. |
| Converter and PDF tools | Categorized adapters, file grants, queue persistence, and dedicated PDF operations are mounted through the privileged bridge. | Installed offline interaction, output validation evidence, and captures are pending. |
| Local model manager | Privileged loopback recovery reports missing, stopped, or healthy runtime state. | The packaged exhaustive catalog, pull queue, streaming chat, and allowlisted harness adapters are explicitly unavailable. |
| Authenticator and state tools | Vault-backed registration, append/browse history, schedules, filtered export, support recovery, changelog, and offline-doc viewers are mounted. | Persisted code-view hydration, authenticated history restore, external schedule readers, durable tickets, complete export/editor handoff, and populated changelog/docs data remain partial. |
| Foundations | Tabs, command palette, notifications, School mode, vocabulary upload, narrator controls, and local status are mounted. | Installed interaction/capture evidence is pending; some localization and universal per-control coverage remain partial. Authenticated external Status Hub reporting is unavailable. |
| Canonical gaps | The per-surface inventory records logic-only or absent capabilities explicitly. | Per-element toy locks, the unlock ladder, external-editor integration, and browser-extension download surfaces are not complete. |

The candidate's `npm run check` passed both TypeScript checks and **1,124/1,124 tests**: 998
application tests in 59 files, 37 local-model package tests, and 89 surface-kernel tests. This is
source/package proof, not installed interaction or capture evidence.

## Material Design and product appearance

Product chrome follows Material Design 3 tokens, component anatomy, typography, shape, elevation,
motion, focus, and responsive layout. Gameplay illustrations and data encodings keep their
functional bakery-arcade art rather than being forced into product chrome. Sixteen checked-in HTML
references are rendered by a dedicated reference app (`design/reference-app/server.mjs`); the built
product exposes a deterministic matching route through `src/renderer/DesignParityRoute.tsx` for
every reference row, with the exact reference set and tuples tracked in
`design/parity/inventory.json`. See [Design Parity](Design-Parity) for the current comparison
results — the release verdict there is currently **red**.

## Settings surface

Settings are reached from the console and include local search, language mode selection, the two
independent funny-level sliders, and other preferences as implemented, plus a free catalogue
listing control prices. Application settings persist under a stable local storage key separate
from the game save, so a save reset does not clear reading preferences. Implemented in
`src/renderer/screens/SettingsScreen.tsx` and `src/renderer/game/app-settings.ts`, tested by
`tests/game/settings.test.ts`, captured in `captures/app/dialog-settings.png` and
`settings-yue.png` (marked **Verified**).

By its own article's stated boundary, the current screen is **not** a complete universal settings
implementation: full tab behavior, provenance/explanation text, voice pickers, scheduling,
vocabulary upload, logo controls, per-element locks, and other canonical settings rows required by
project policy remain missing.

## Tabbed navigation

The full contract calls for browser-style tabs dockable to any edge, overflow handling, reorder,
pinning, groups, four discovery searches, bulk close, per-tab appearance editing, and persisted
structure, with left-docking as the default. Implemented in
`src/renderer/components/CanonicalTabs.tsx`, tested by `tests/canonical-foundations.test.ts` and
`tests/integration-canonical-tools.test.ts`. Per its own article, **the desktop app currently uses
modal destination navigation and only ships the reusable tab logic**; the documentation site has a
partial tab implementation without complete group/search/appearance evidence. No current built
capture proves the complete contract on either surface — this is recorded as *implemented;
localization and current evidence pending* in the completeness inventory.

## Destructive-action confirmation

A two-key, full-range slider gate: it names the exact action and affected data, requires two
independently operated keys before the slider is enabled, and provides an Emergency
exit/Escape cancel path that returns focus to the origin control. Motion respects reduced-motion
preferences and the safety facts stay exact across every language and funny level.

Implemented as `src/renderer/components/DestructiveGate.tsx`, integrated today by
`src/renderer/screens/PrestigeScreen.tsx` for the prestige/ascension action (see
[Gameplay → Prestige](Gameplay#prestige)). `captures/app/prestige-gate.png` proves the visible
prestige state, but the baseline does **not** yet inventory every destructive action across the
app and the site — this is recorded as *Partial* in the completeness inventory.

## Dialog emoji setting

A persisted toggle controlling whether non-blocking dialogs and message boxes show decorative
emoji, implemented in `src/renderer/screens/SettingsScreen.tsx` and
`src/renderer/components/CanonicalCommandPalette.tsx`, covered by `tests/canonical-foundations.test.ts`.
Recorded as *implemented; evidence pending* — no installed interaction or current capture exists
yet.

## House ads

Non-blocking, dismissible cards that promote the project's **own real shipped features** — the
diesel factory, the tools tech tree, the changelog viewer, and so on — never a third party, a
tracking pixel, or a paid placement. Each card links to a real in-app destination or feature
article; a dismissed card stays dismissed across reloads until reset in the Control Center. Cards
rotate from a fixed, bundled list, and the surface obeys the project's language modes and
funny-level styling, keeping the promoted feature and destination factual at every level.

Implemented in `site/assets/site-ads.js`, `site/assets/site-ads.css`, `site/assets/site-shell.js`,
and `site/control-center.html`, tested by `tests/site-house-ads.test.ts`. Per the completeness
inventory: *implemented in source and focused tests; built-site interaction and capture remain
open* — there is no built-site browser proof committed yet.

## Suggested articles

- [Design Parity](Design-Parity) — the reference-vs-product comparison system this page's Material
  Design contract depends on
- [Tools](Tools) — the command palette, notification centre, and appearance editor covered as
  dual-purpose tools
- [Accessibility](Accessibility) — the keyboard, screen-reader, and contrast rules every interface
  surface above must also satisfy
