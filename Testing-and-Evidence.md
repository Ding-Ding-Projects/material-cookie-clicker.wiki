# Testing and Evidence

Source: [`docs/completeness.md`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/completeness.md),
[`ROADMAP.md`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/ROADMAP.md),
[`HANDOFF.md`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/HANDOFF.md).

粵語摘要：呢個項目用一份「人手寫」嘅完整度清單去記錄邊啲功能真係做咗、邊啲淨係得代碼、邊啲仲未有 — 因為自動生成嘅清單見唔到已經消失咗嘅功能。

## The completeness inventory is hand-written on purpose

`docs/completeness.md` is deliberately **hand-written rather than discovered from source**. A
source-derived list cannot detect a feature that disappeared completely — a guard that only
validates features it can already find passes cleanly on a project that is missing all of them.
Every row in the inventory names its implementation files, article, localization approach,
persistence mechanism, focused tests, bundled-packaging proof, built-artifact interaction evidence,
capture evidence, and a truthful state, independently, for each user-facing surface.

### The five states

| State | Meaning |
| --- | --- |
| **Verified** | Implemented, exercised from a built artifact, has a current capture where visible |
| **Implemented; evidence pending** | User-facing and implemented, but required interaction or capture evidence is incomplete |
| **Partial** | Only the named part exists |
| **Logic only** | Reusable code exists with no usable surface wired to it |
| **Not implemented** | No implementation exists |

### Current tallies (evidence baseline: `v0.2.55`)

Across the desktop application and documentation-site tables in `docs/completeness.md`:

| State | Rows |
| --- | --- |
| Verified | 6 |
| Implemented; evidence pending | 13 |
| Partial | 18 |
| Not implemented | 29 |
| Logic only | 2 |

Only six rows across the entire inventory — golden-cookie/random events, Home construction,
achievements, prestige, and the settings surface, on the desktop side — currently carry the
**Verified** state with a current committed capture. Most desktop rows are *Implemented; evidence
pending* or *Partial*; the documentation site table is dominated by **Not implemented**, because
most universal-feature contracts (language modes, funny levels, the appearance editor, tabs,
locks, the unlock ladder, and more) have not yet been built into `site/` at all — the site is
explicitly scoped as a landing/documentation/status surface, not the playable runtime.

## Executable negative-regression proof

`tests/completeness-inventory.test.ts` owns the exact hand-written capability IDs, page IDs, table
headers, and feature-article list, and validates the document rather than re-deriving it from
source. Its deliberate break fixtures remove a required row, blank an evidence field, or point to a
missing article — each must turn the test red — then restore, and the test must turn green again.
This is the same discipline the project applies to its design-parity negative-regression suite (19
deliberate breaks, all confirmed red-then-green — see [Design Parity](Design-Parity)): **a guard
nobody has watched fail proves nothing.**

## Current candidate test counts

As of integration candidate `43d2174bc2172d31e572d9668282764438e4d904` (61 commits ahead of the
published `v0.2.55` release, itself not yet published):

- `npm run check` passes both renderer and main TypeScript checks.
- **1,124/1,124 tests** pass: 998 application tests across 59 files, 37 local-model package tests,
  and 89 surface-kernel tests.
- The eight focused completeness tests pass.
- 78/78 light/dark contrast pairs pass.
- Design-parity structure covers 16/16 references and all 19 deliberate negative cases turn red and
  restore green, but the **release verdict remains red** (see [Design Parity](Design-Parity)).

At the earlier published `v0.2.55` baseline itself, local checks completed **903/903 tests** plus
renderer/main TypeScript checks. These are two different, honestly-labelled evidence points — one
for the currently-shipped release, one for unreleased candidate source — and the project's own
documentation is careful never to let the newer, larger number stand in as proof about the older,
published one.

## Why CI proves publication, not correctness

By standing project policy, GitHub Actions workflows run **no tests and no lint**. They build,
package, and publish — nothing more. Verification therefore happens locally, before a push, and the
completeness inventory and `ROADMAP.md` are where that local verification is recorded honestly. See
[Build and Release → CI, Pages, and release workflow](Build-and-Release#ci-pages-and-release-workflow).

## Capture evidence conventions

Screenshots live in `captures/`, catalogued by `captures/README.md`, and design-parity evidence
lives in `design/parity/evidence/`. The project is explicit that:

- An **older capture remains historical evidence, never a current-candidate capture** — for
  example, `captures/app/ladder-deep.png` proves the generator ladder existed before the Office
  Building tier was added, and is recorded as such rather than silently reused as current proof.
- A **commit-bound receipt can prove one later interaction, but does not upgrade the release
  baseline** or turn an open cross-check into a passing completion verdict.
- A **capability card that "looks like it works" is not evidence** unless it is exercised from a
  real built artifact and photographed, per the project's own decorative-UI rule.

## Suggested articles

- [Design Parity](Design-Parity) — the parallel visual-evidence system and its own negative-proof
  discipline
- [Tools](Tools) — the per-tool completeness states summarized in one table
- [Gameplay](Gameplay) — the current 1,124-test candidate figure applied per gameplay surface
