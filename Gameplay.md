# Gameplay

The core incremental loop: click a cookie, buy generators that bake cookies automatically, catch
golden-cookie and random events for temporary bonuses, unlock achievements, and ascend through
prestige to trade progress for a permanent multiplier. Source: [`docs/gameplay/`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/tree/main/docs/gameplay).

粵語摘要：撳曲奇儲產量,買廠房、買升級,儲夠成就,再用「轉世」（prestige）換永久加成 — 呢個先係遊戲嘅核心循環。

> [!NOTE]
> The evidence baseline for this page is release
> [`v0.2.55`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/releases/tag/v0.2.55)
> (commit `a98e38c07423a7cfb4cb3190412884a404a7245e`). The repository's `main` branch has moved
> further since then; where this page notes a later candidate commit, that source has passed local
> checks but has not itself been published as a release.

## Cookie clicking and CPS

The primary click target and the cookies-per-second (CPS) accumulation loop, including offline
progress calculated on return. Implemented in `src/renderer/screens/CookieHero.tsx`,
`src/shared/game/cps.ts`, and `src/shared/game/reducer.ts`, covered by
`tests/game/reducer.test.ts`, `tests/game/effective-cps.test.ts`, and
`tests/game/offline-progress.test.ts`. Per the [completeness inventory](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/completeness.md),
this surface is implemented with current interaction and capture evidence still pending — the
committed screenshots predate purchased graphics progression.

## Graphics purchase progression

A fresh save starts **cookie-only**: no bakery art renders until the player explicitly buys it.
Seven ordered visual "rungs" are purchasable upgrades — production alone never grants one, and
buying a rung twice deducts nothing extra. Defined in `src/shared/game/look-tiers.ts` and
`src/shared/game/control-unlocks.ts`, rendered by `src/renderer/screens/CookieHero.tsx`, tested by
`tests/game/look-tiers.test.ts`. Purchased rungs persist through `src/shared/game/save-codec.ts`
with grandfathering logic in `src/shared/game/migrations.ts` so older saves are not retroactively
downgraded.

Design-parity evidence (`design/parity/evidence/graphics-progression/{before,affordable,after}.png`)
exists at source-fresh fidelity but is not yet bound to a specific built-artifact hash.

## The 21-tier generator ladder

Twenty-one generator tiers run from Cursor through **Office Building · 寫字樓** (tier nine) up to
the Wok of the Gods, each with a buy-quantity stepper. Office Building sits between Wizard Tower
and Shipment and is **permanently revealed** once the all-time lifetime baked-cookie counter
reaches exactly 500,000,000 — the reveal is keyed to lifetime production, not current balance, so
spending cookies cannot re-hide it and prestige cannot remove it from the save. Office Building is
explicitly marked uncapped, like every generator: ownership has no ceiling and prestige runs can
repeat indefinitely (see [Endless progression](#endless-progression) below).

Implemented in `src/renderer/screens/ShopRail.tsx` and `src/shared/game/generators.ts`, tested by
`tests/game/generators.test.ts` and `tests/game/endless-progression.test.ts`. The committed
`captures/app/ladder-deep.png` capture predates the Office Building tier and is recorded as
historical rather than current evidence.

## Endless progression

The cookie economy has no terminal state:

- Generator ownership is uncapped, including Office Building.
- Prestige can repeat indefinitely — there is no final ascension.
- Home construction continues past its six authored rooms through repeatable **Endless
  Extensions**: each new floor reuses the one-site, one-crew construction clock, costs double the
  previous floor, persists across saves and prestige, and adds permanent coziness plus a modest
  production bonus. There is no final floor.

Implemented in `src/shared/game/generators.ts`, `src/shared/game/prestige.ts`, and
`src/shared/game/home-construction.ts`, tested by `tests/game/endless-progression.test.ts`,
`tests/game/home-construction.test.ts`, and `tests/game/prestige.test.ts`. No current-release
committed capture of an endless floor exists yet.

## Golden-cookie and random events

Golden cookies, the Oven Dial, stacked random events, and Mouse Raids. Implemented in
`src/renderer/screens/GoldenCookieStage.tsx`, `src/renderer/screens/RandomEventStage.tsx`,
`src/shared/game/golden-cookie.ts`, and `src/shared/game/random-events.ts`; tested by
`tests/game/golden-cookie.test.ts`, `tests/game/random-events.test.ts`,
`tests/game/stacked-events.test.ts`, and `tests/game/raid-consumables.test.ts`. This is one of the
few surfaces marked **Verified** in the completeness inventory, with current captures
(`captures/app/golden-spawn.png`, `golden-dial.png`, `event-sugar-rush.png`, `raid.png`).

## Minigame events and Lucky Chance

At exactly **100,000** lifetime baked cookies, five seeded side-panel minigames unlock
permanently: Klondike draw-3 Solitaire, Memory Match, Cookie 2048, Minesweeper, and Breakout — the
check uses the all-time baked counter, not current balance, so prestige never takes the unlock
away. Mouse Raids unlock permanently at **1,000,000** lifetime baked cookies. The existing prestige
tab and action remain at the 1,000,000,000 / 1,000,000,000,000 thresholds, unchanged.

A persisted seeded schedule offers the next minigame **6–12 minutes** after the previous
opportunity. The notice stays hidden until the final 30 seconds, never overlaps an active minigame,
random event, or waiting golden cookie, and opening the side panel does not pause clicking,
production, or the rest of the loop. The save records the seed, occurrence, scheduled timestamps,
delay, active mode, lifecycle status, and the mode-specific board data, so the exact board (stock,
waste, tableau, revealed tiles, mine layout, ball vector, etc.) survives a reload. Active events
can be minimized, resumed, restarted from fresh seeded data, or abandoned.

Implemented across `src/renderer/App.tsx`, `src/renderer/screens/MinigamesScreen.tsx`,
`src/shared/game/disclosure.ts`, and `src/shared/game/minigames.ts`. Per the completeness
inventory, **no dedicated scheduling, lifecycle, Golden Token, or Lucky Chance test exists yet**,
and there is no current committed capture of the dashboard or the Lucky Chance drawer — this is
recorded as *implemented; focused tests and current evidence pending*, not verified.

## Home construction

Six authored rooms with furnishing and a construction clock, then Endless Extensions (above).
Implemented in `src/renderer/screens/HomeScreen.tsx` and `src/shared/game/home-construction.ts`,
tested by `tests/game/home-construction.test.ts` and `tests/game/narration-home.test.ts`. Marked
**Verified** with current captures `captures/app/home-building.png`, `home-furnished.png`, and
`home-coziness.png`.

## Diesel factory and depot

A factory/depot/exchange loop with a collapsible Diesel Depot card in the shop rail: the heading
stays visible with the current tank amount, the toggle exposes `aria-expanded`, and the collapsed
state persists locally. Implemented in `src/renderer/screens/FactoryScreen.tsx`,
`src/renderer/screens/DieselDepot.tsx`, `src/shared/game/diesel-factory.ts`, and
`src/main/diesel-ledger-service.ts`, tested by `tests/game/diesel-factory.test.ts` and
`tests/game/diesel-exchange.test.ts`. Captures `captures/app/factory-floor.png` and
`diesel-depot.png` exist; the collapsed-state interaction is not yet committed as a capture.

## Achievements

201 achievements with locked/unlocked badge states, derived and persisted through
`src/shared/game/save-codec.ts`. Implemented in `src/renderer/screens/AchievementsScreen.tsx` and
`src/shared/game/achievements.ts`, tested by `tests/game/achievements.test.ts`. Marked
**Verified** with capture `captures/app/dialog-achievements.png`.

## Prestige

A repeatable ascension that trades progress for a permanent multiplier, gated behind the app's
two-key destructive-action super-confirmation slider (see [Interface](Interface#destructive-action-confirmation)).
Implemented in `src/renderer/screens/PrestigeScreen.tsx`, `src/renderer/components/DestructiveGate.tsx`,
and `src/shared/game/prestige.ts`, tested by `tests/game/prestige.test.ts` and
`tests/game/endless-progression.test.ts`. Marked **Verified** with captures
`captures/app/prestige-gate.png` and `dialog-prestige.png`.

## Current candidate test evidence

As of integration candidate `43d2174bc2172d31e572d9668282764438e4d904` (61 commits ahead of the
published `v0.2.55` baseline, itself unpublished), `npm run check` reported both TypeScript checks
passing and **1,124/1,124 tests**: 998 application tests across 59 files, 37 local-model package
tests, and 89 surface-kernel tests. That is source/package evidence only — it is not installed
interaction or capture proof, which the completeness inventory tracks separately per surface.

## Suggested articles

- [Interface](Interface) — the destructive-confirmation gate, tabbed navigation, and Material
  appearance surrounding gameplay
- [Tools](Tools) — the tech tree that turns application tools into in-game unlocks
- [Testing and Evidence](Testing-and-Evidence) — how these test counts and capture claims are
  verified and guarded against silent drift
