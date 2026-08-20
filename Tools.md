# Tools

Source: [`docs/tools/`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/tree/main/docs/tools).

粵語摘要：遊戲入面嘅工具（authenticator、file converter、指令面板等）同真正嘅應用程式功能係同一樣嘢 — 解鎖只係俾遊戲加成,唔會鎖住個功能本身。

## The defining mechanic: the tech tree is the feature inventory

Material Cookie Clicker's own application features — command palette, regex builder,
authenticator, file converter, local model manager, appearance editor, notification centre, local
history, scheduled settings, narrator, exports, and bulk actions — also appear **inside the game**
as **tools** the player discovers and unlocks, each granting a gameplay bonus.

**An unlock gates the gameplay bonus and the in-game surfacing only. It never gates the feature
itself.** Every one of those twelve features is reachable from Settings and from the command
palette at all times, whether or not its matching in-game tool has been discovered. Unlock
thresholds and bonuses are defined in `src/shared/game/tools.ts` and persisted in the game save;
Settings and the command palette must never consult that unlock state before opening a tool. A
discovered tool must never disappear after spending cookies or a prestige reset. Tested by
`tests/game/tools.test.ts` and `tests/game/disclosure.test.ts`.

## The tools

| Tool | Article | Completeness state (per `docs/completeness.md`) |
| --- | --- | --- |
| Command palette (`Ctrl+Shift+F`) | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/command-palette.md) | Implemented; installed teleport interaction and current capture pending |
| Regex builder | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/regex-builder.md) | Partial — not every dropdown/context menu carries a builder yet |
| Authenticator (TOTP/QR) | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/authenticator.md) | Partial — vault-backed registration is wired; persisted code-view hydration pending |
| Per-element toy locks | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/authenticator.md) | **Logic only** — `packages/surface-kernel/src/locks.ts` exists with no wired app surface |
| Unlock ladder | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/unlock-ladder.md) | **Not implemented** |
| File converter (incl. PDF tools) | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/file-converter.md) | Implemented; localization and installed evidence pending |
| Local Ollama model manager | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/local-model-manager.md) | Partial — privileged loopback recovery works; catalog, queue, chat, and harness adapters explicitly unavailable |
| Appearance editor | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/appearance-editor.md) | Implemented; localization and current evidence pending |
| App-logo customization | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/app-logo-customization.md) | Implemented; localization and current evidence pending |
| Notification centre | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/notification-centre.md) | Implemented; evidence pending — an older update-notice capture only |
| Local history (Git-backed) | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/local-history.md) | Partial — append/browse wired; authenticated restore explicitly unavailable |
| Scheduled settings | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/scheduled-settings.md) | Partial — local schedule persistence wired; external readers unavailable |
| Narrator | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/narrator.md) | Implemented; evidence pending |
| Exports | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/data/exports-and-privacy.md) | Partial — filtered Markdown export wired; complete formats and editor launch pending |
| Bulk actions | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/bulk-actions.md) | Partial — no full per-list inventory test yet |
| School mode | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/school-mode.md) | Implemented; evidence pending |
| Personal vocabulary upload | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/personal-vocabulary.md) | Implemented; evidence pending |
| Support Tickets (fictional recovery desk) | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/support-tickets.md) | Partial — recovery folder action is privileged; tickets are not yet durable |
| External editor handoff | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/external-editor.md) | **Not implemented** |
| Status Hub | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/status-hub.md) | Partial — local status surface wired; authenticated external reporting unavailable |
| Browser-extension download dialogs | [source](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/download-dialogs.md) | **Not implemented** — no extension is packaged |

## Support Tickets, in brief

Support Tickets is a deliberately fictional in-app "support desk" reached from the unlock/recovery
flow. It plays the part of a ticket system — a category, a description, a ticket number, a status —
and then resolves by opening the app's real local application-data folder in the platform's file
manager so a locked-out user can delete it themselves; it never deletes anything on the user's
behalf and never contacts a real support system. A plain, unstyled disclosure line states this
explicitly. See [`docs/tools/support-tickets.md`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/tools/support-tickets.md).

## Failure and security boundary

An article is a behavior contract, not proof that the feature ships. Missing UI, persistence,
packaged proof, built interaction, or capture evidence remains explicit in the
[per-surface inventory](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/completeness.md)
rather than being papered over. Secrets stay out of source, logs, captures, exports, and public
records — the authenticator's vault-backed registration in particular keeps secret ciphertext
inside an operating-system credential vault adapter, with only redacted metadata crossing the
Electron preload boundary.

## Verification

`npm run test -- tests/completeness-inventory.test.ts` validates that every article destination and
hand-written evidence field named above still exists and points where it claims to.

## Suggested articles

- [Gameplay](Gameplay) — the thresholds (100,000 / 1,000,000 / 500,000,000 lifetime cookies) that
  gate several of these tools' in-game discovery
- [Interface](Interface) — the command palette, settings surface, and destructive-confirmation gate
  these tools live inside
- [Testing and Evidence](Testing-and-Evidence) — how the completeness table above is itself guarded
  against silent drift
