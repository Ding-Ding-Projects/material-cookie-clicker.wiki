# Contributing

Source: [`README.md`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/README.md),
[`docs/README.md`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/README.md),
and the repository's own documentation conventions.

粵語摘要：改代碼前請先睇 `docs/completeness.md`,唔好將未做嘅嘢寫成「已完成」,同埋每個功能都要有文章、有測試、有真實截圖先算數。

## Before you start

1. **Read [`docs/completeness.md`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/completeness.md)
   first.** It is the authoritative record of what is verified, evidence-pending, partial,
   logic-only, or not implemented, for every surface in both the desktop app and the documentation
   site. Do not assume a feature is finished because its article reads confidently — cross-check
   the inventory row.
2. **Get the app building.** From a bare checkout, run `build.bat` (see
   [Build and Release](Build-and-Release)) — it bootstraps every missing dependency itself and does
   not require you to install a toolchain by hand first.
3. **Run the tests that touch what you're changing**, not the whole suite blindly. `npm run check`
   runs TypeScript checks; individual `tests/*.test.ts` files map closely to the
   `src/shared/game/*` module they exercise (see [Architecture](Architecture)).

## Documentation conventions this project follows

- **One feature, one article.** Every user-facing capability gets its own Markdown file under the
  relevant `docs/` category, describing Behavior, Configuration, Failure modes, Security and
  privacy, and Verification.
- **Never describe something as shipped that isn't.** Every article and every summary in this wiki
  distinguishes *implemented and verified with a current capture* from *implemented, evidence
  pending* from *partial* from *logic only* from *not implemented* — the same five states
  `docs/completeness.md` uses. If you add a feature, add or update its inventory row honestly rather
  than marking it Verified because the code compiles.
- **A capture is real evidence or it doesn't count.** Screenshots must come from the actual built
  application (or the actual deployed site), not a mockup or a hand-edited image, and an older
  capture that predates a change is explicitly marked historical rather than silently reused as
  current proof.
- **A test suite is not proof of a wired feature.** Domain-logic tests under `src/shared/game/`
  prove the game rules are correct; they say nothing about whether a screen actually renders and
  responds to a click in the built app. Both kinds of evidence are tracked separately in the
  inventory (see [Testing and Evidence](Testing-and-Evidence)).
- **Bilingual by default.** User-facing copy in this project supports English, Cantonese, and
  bilingual modes with two independent funny-level sliders (see [Localization](Localization)).
  Contributions that add user-facing text should route it through the existing bilingual copy
  mechanism (`src/renderer/game/copy.ts` and sibling files) rather than hard-coding English.

## Reporting issues

Use the repository's [issue tracker](https://github.com/Ding-Ding-Projects/material-cookie-clicker/issues).
A useful bug report references the exact `docs/completeness.md` inventory ID for the affected
surface where one exists, and states which build or release it was observed in (the released
`v0.2.55` build, or a specific unreleased commit).

## Suggested articles

- [Testing and Evidence](Testing-and-Evidence) — the completeness-inventory contract in full
- [Architecture](Architecture) — where to find the code for a given feature
- [Build and Release](Build-and-Release) — building the app and the installer locally
