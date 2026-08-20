# Design Parity

Source: [`DESIGN-PARITY.md`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/DESIGN-PARITY.md),
[`design/parity/`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/tree/main/design/parity),
[`design/parity/DRIFT-ANALYSIS.md`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/design/parity/DRIFT-ANALYSIS.md).

粵語摘要：項目有一個獨立嘅「設計參照」比對系統,將 16 幅設計稿同真正建構出嚟嘅畫面逐格對比 — 目前呢個比對結果係「紅色」,即係未通過。

## What this system is

Material Cookie Clicker keeps 16 checked-in HTML design references
(`design/reference-app/`) and renders them through a dedicated, committed reference app
(`design/reference-app/server.mjs`) — never a copy pasted into the product, and never a second
mock. The built product exposes a matching deterministic route for every reference row through
`src/renderer/DesignParityRoute.tsx`. Each row in `design/parity/inventory.json` fixes the exact
screen, state, theme, a 1280×800 viewport, display scale, locale, deterministic fixture, a Material
Design 3 primitive audit, raw captures of both sides, a labelled side-by-side comparison, and a
machine-readable pixel diff.

This exists to catch the specific failure mode this project's own documentation calls out
elsewhere: a change that looks correct in the diff, builds green, and simply does not render the
way the design intended — invisible to a source review, visible only by actually comparing pixels.

## Current state (per `docs/completeness.md`)

| Metric | Result |
| --- | --- |
| Reference rows covered | 16/16 |
| Deliberate negative-regression cases | 19/19 turn red on break, restore to green |
| Evidence slots (raw captures, comparisons, diffs) | 64/64 verify structurally |
| Material Design 3 primitive audits | 5 conform |
| **Release verdict** | **Red — `DIFF_REVIEW_DEFECT`, beginning with `achievement-badge--gallery`** |

All 16 visual-diff reviews currently remain classified as `defect`: the structural machinery — every
reference exists, every route resolves, every evidence file is present and matches its expected
shape — is sound, but the actual pixel comparisons have not been reviewed and approved yet, so the
release gate itself reports red rather than passing on structure alone. `desktop-design-reference-
parity` in the completeness inventory is recorded as **Partial**, not Verified, for exactly this
reason.

## Drift analysis: what the differences actually are

[`design/parity/DRIFT-ANALYSIS.md`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/design/parity/DRIFT-ANALYSIS.md)
is a read-only, evidence-first investigation into the five worst-drifting rows by measured
pixel-diff percentage:

| Row | Drift |
| --- | --- |
| `tokens-type--scale` | 57.0% |
| `cookie-surface--gallery` | 43.3% |
| `building-row--gallery` | 41.8% |
| `settings-funny-sliders--default` | 38.8% |
| `upgrade-card--gallery` | 36.7% |

The method used per row: pixel-by-pixel diffing (threshold on per-channel absolute difference), an
8×5 coarse grid to locate where the difference concentrates, then visual inspection of cropped
regions from both images side by side. For `tokens-type--scale` specifically, cross-correlation at
vertical offsets of −6 to +6 px ruled out a simple scroll/shift explanation, and a 4×-amplified
difference overlay showed every glyph on the page slightly "ghosted" — consistent with a small
sub-pixel anti-aliasing/registration difference and a themed scrollbar in the product build versus
a native OS scrollbar in the reference app, rather than a missing feature or wrong layout. The
analysis is explicitly scoped: no product CSS was changed, and no file other than the analysis
itself was created or edited during that investigation.

The analysis also flagged a separate bookkeeping gap it did not fix (out of its read-only scope):
`inventory.json`'s own `evidence.*.status` fields all read `"pending"` even though the PNG pairs
and per-row `diff.json`/`receipt.json` files on disk describe a completed capture at a specific
commit — the inventory's bookkeeping and the evidence actually on disk had drifted apart.

## Why "visual files exist" is not "approved"

The project's own documentation is explicit that **the 32 current promotion records are being
invalidated**: they omit 13 generic-contract fields, keep their capture/build/interaction/privacy
records inside the repository rather than in one dedicated task-run root, provide no staged
transaction or backups, and were generated with hard-coded source/process/window identifiers. A
fresh, clean-source, task-rooted promotion run is required once the visual defects above are
repaired. Until then, the presence of reference/product PNG pairs in this repository does **not**
mean the current interface is design-parity approved, promotion-compliant, or release-ready — it
means the structural comparison machinery works and the actual visual review is still open.

## Suggested articles

- [Interface → Material Design and product appearance](Interface#material-design-and-product-appearance) —
  the contract this system verifies
- [Testing and Evidence](Testing-and-Evidence) — how negative-regression proofs like the 19/19 cases
  above are constructed and why they matter
- [Architecture](Architecture) — where `design/reference-app` and `design/parity/inventory.json`
  sit relative to the rest of the source tree
