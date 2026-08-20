# Localization

Source: [`docs/localization/`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/tree/main/docs/localization).

粵語摘要：英文、廣東話同雙語三種模式,再加兩條獨立嘅「搞笑程度」滑桿（1 至 5），不過部分無障礙標籤仲未跟隨語言模式。

## Language modes

Three selectable modes: **English**, playful **Hong Kong Cantonese**, and **bilingual**. Bilingual
mode keeps a clear primary/secondary visual hierarchy rather than blindly duplicating every label
in both languages at equal weight. The selected mode persists outside the game save (in
`src/renderer/game/app-settings.ts`), so a save reset does not reset the reading preference.
English is always available, and the game additionally sells Cantonese/bilingual as themed,
purchasable in-game controls without gating the underlying language feature itself behind
progress.

**Known gap, stated directly in the source article:** several accessible names and headings still
construct both languages directly rather than obeying the active mode selection, and site coverage
of the language-mode system is incomplete. The completeness inventory records the desktop language
surface as *Partial — several accessible names still bypass active mode*.

Implemented in `src/renderer/game/copy.ts`, `src/renderer/game/AppSettingsContext.tsx`, and
`src/renderer/screens/SettingsScreen.tsx`; tested by `tests/game/settings.test.ts` and
`packages/surface-kernel/test/language-facts-invariant.test.ts`. Captures:
`captures/app/settings-yue.png`, `captures/app/mode-yue.png`.

Localization never rewrites commands, paths, identifiers, secrets, or provider-authored facts —
only voice changes, never the underlying data.

## Funny-level sliders

Two **independent** persisted sliders, one for English and one for Cantonese, each ranging from
**1 (fully serious) to 5 (maximum playfulness)**. The tone of a message may change with the slider;
the underlying action, data, warning, security, or error fact it describes may never change. Both
values live together in the application settings record and are adjustable completely
independently of one another — turning up Cantonese playfulness does not touch the English slider.

**Known gap, stated directly in the source article:** the desktop sliders persist correctly and
render, but current copy has **no five-level variants written yet** — the slider changes a stored
number without yet changing what is displayed at each level. Site coverage is similarly incomplete.
The completeness inventory records this as *Partial — values persist but copy variants do not
exist*.

Implemented in `src/renderer/screens/SettingsScreen.tsx` and `src/renderer/game/app-settings.ts`,
tested by `tests/game/settings.test.ts`, captured at `captures/app/settings-sliders.png`.

Humour is never allowed to soften facts about data loss, money, disability, security, or the
recovery actions available to the user — this rule holds at every slider level from 1 through 5.

## Suggested articles

- [Accessibility](Accessibility) — the accessible-name gap that intersects with language-mode
  coverage
- [Interface → Settings surface](Interface#settings-surface) — where both controls live
- [Tools](Tools) — the narrator, which reads the active language mode aloud
