# FAQ

粵語摘要：以下解答安裝、簽署警告、離線遊戲、存檔同項目進度嘅常見問題。

<details>
<summary><strong>Windows says the installer is from an "unknown publisher" — is that safe?</strong></summary>

This is expected and documented. **Code signing is permanently prohibited for this project** by
standing project policy — see [Build and Release → Unsigned installer policy](Build-and-Release#unsigned-installer-policy).
Every release, including the verified
[`v0.2.55`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/releases/tag/v0.2.55)
baseline, ships an unsigned Squirrel.Windows `Setup.exe`. Windows SmartScreen and the
unknown-publisher prompt are the normal, expected result of that — the project states this plainly
rather than trying to work around it.
</details>

<details>
<summary><strong>Do I need an internet connection to play?</strong></summary>

No. The core game loop — clicking, generators, upgrades, offline progress calculation, achievements,
prestige — works entirely with the network unplugged. See [`docs/data/offline-and-no-network.md`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/data/offline-and-no-network.md).
Some of the newer Application Tools (the local Ollama model manager, external schedule readers)
explicitly require network or a local service and are documented as such in [Tools](Tools).
</details>

<details>
<summary><strong>Does the automatic updater require an account or a network connection?</strong></summary>

It checks an HTTPS feed on startup and on a bounded background schedule, and downloads without
blocking gameplay. It shows a non-blocking, persistent notice with the new version, release notes,
an explicit unsigned-artifact warning, and `Restart`/`Later` actions — nothing installs without you
choosing `Restart`. See [Build and Release → Automatic updates](Build-and-Release#automatic-updates).
</details>

<details>
<summary><strong>Is this game "finished"? What does the completeness inventory mean?</strong></summary>

The project maintains a hand-written
[per-surface completeness inventory](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/completeness.md)
that records, for every user-facing surface, whether it is **Verified** (implemented, exercised in
the built app, with a current screenshot), **Implemented; evidence pending**, **Partial**, **Logic
only** (code exists with no UI wired to it), or **Not implemented**. As of the `v0.2.55` baseline
only six surfaces carry the full **Verified** state; most of the rest are implemented but still
missing installed-interaction proof or a current capture, and a meaningful number of universal
application-feature contracts (the unlock ladder, per-element toy locks, external-editor handoff,
browser-extension download dialogs, and most of the documentation site's universal-feature coverage)
are explicitly **Not implemented**. See [Testing and Evidence](Testing-and-Evidence) for the full
tally and [Tools](Tools) for the per-tool breakdown.
</details>

<details>
<summary><strong>Is the "Office Building" generator new? How does it unlock?</strong></summary>

Yes — it is the ninth of 21 generator tiers, positioned between Wizard Tower and Shipment, and it
is permanently revealed once your **all-time lifetime baked-cookie counter** reaches exactly
500,000,000. Because the check uses lifetime production rather than current balance, spending
cookies cannot re-hide it and a prestige reset cannot remove it from your save. See
[Gameplay → The 21-tier generator ladder](Gameplay#the-21-tier-generator-ladder).
</details>

<details>
<summary><strong>Can I hit a "final" ending, or does progression cap out?</strong></summary>

No — the game is intentionally endless. Generator ownership (including Office Building) is
uncapped, prestige can be repeated indefinitely, and the Home continues past its six authored rooms
through repeatable, persisted Endless Extension floors with no final level. See
[Gameplay → Endless progression](Gameplay#endless-progression).
</details>

<details>
<summary><strong>Where does my save data live, and is it private?</strong></summary>

Save data persists locally through `src/shared/game/save-codec.ts` and `src/main/game-save-service.ts`;
application settings persist separately from the game save so a save reset doesn't clear your
language/appearance preferences. See [`docs/data/`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/tree/main/docs/data)
for the exports, local-history, and privacy contracts, and [Data Persistence notes in
Architecture](Architecture) for where the code lives.
</details>

<details>
<summary><strong>Why does GitHub Actions CI not run any tests?</strong></summary>

By explicit, standing project policy, this project's CI workflows run **no tests and no lint** —
they only build, package, and publish. All test and type-check verification happens locally before
a push, and the results are recorded honestly in `ROADMAP.md` and `docs/completeness.md` rather than
implied by a green CI badge. See [Testing and Evidence](Testing-and-Evidence).
</details>

<details>
<summary><strong>What is the "tools tech tree"?</strong></summary>

Twelve real application features (command palette, file converter, authenticator, and so on) are
also presented in-game as discoverable "tools" that grant a small gameplay bonus once unlocked.
Discovering the in-game tool is never required to use the underlying application feature — every
one of the twelve is reachable from Settings and the command palette regardless of in-game
progress. See [Tools](Tools).
</details>

## Suggested articles

- [Testing and Evidence](Testing-and-Evidence)
- [Build and Release](Build-and-Release)
- [Tools](Tools)
