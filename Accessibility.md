# Accessibility

Source: [`docs/accessibility/`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/tree/main/docs/accessibility).

粵語摘要：鍵盤操作、螢幕閱讀器同對比度係「發佈要求」而唔係後加嘅裝飾,不過目前仲未有齊一份逐個介面嘅完整驗證清單。

## Why this is a release property, not polish

The project's own accessibility documentation states its philosophy directly: **an inaccessible
destructive or credential control is unsafe even when its pointer path works.** Accessibility is
treated as something every visible surface owes, not an optional finishing pass — focus, correct
names/roles/states, contrast, adequate touch targets, no clipping, and sane behavior at narrow
widths and high display scales.

## Keyboard and screen-reader operation

Every action should be keyboard-reachable with visible focus, and expose correct accessible names,
roles, values, states, shortcuts, result counts, and live announcements. Focus returns to the
opening control after a dialog or overlay closes. Vertical tab strips use up/down arrow keys for
navigation; horizontal strips use left/right — the axis follows the strip's orientation rather than
being fixed.

**Current known gap, stated in the article itself:** existing screens use native controls and
labels, but there is **no current complete per-surface keyboard/screen-reader matrix**, and
several language-mode accessible names remain a known gap — some controls' accessible names bypass
the currently active language mode rather than following it (see [Localization](Localization)).

## Contrast and reduced motion

Text and control contrast must remain readable in every theme and application state. Reduced
motion removes or settles non-essential animation while preserving exact progress and state
information through text — no status relies on color or motion alone, which matters most for
errors, downloads, and destructive actions. The application follows the operating system's
reduced-motion preference; theme derives from the purchased look tier (see
[Gameplay → Graphics purchase progression](Gameplay#graphics-purchase-progression)) plus
application state.

Per `ROADMAP.md`, **78/78 light/dark contrast pairs** currently pass in the local candidate check.
Historical captures previously identified unreadable hover states and a crowded HUD; the article
notes that existing contrast scripts and captures do **not** prove every new surface or
pseudo-state added since.

## Failure and security boundary

Assistive labels must never reveal secrets, hidden data, or private paths — an accessible name is
still user-facing text and follows the same secret-handling rules as anything rendered on screen.

## Verification

Current evidence is feature-specific and incomplete, exactly as the [per-surface completeness
inventory](https://github.com/Ding-Ding-Projects/material-cookie-clicker/blob/main/docs/completeness.md)
records per row — this page does not claim a blanket accessibility pass across the whole
application.

## Suggested articles

- [Interface](Interface) — tabbed navigation and the destructive-action confirmation gate this
  page's rules apply to
- [Localization](Localization) — the language-mode accessible-name gap referenced above
- [Testing and Evidence](Testing-and-Evidence) — how the 78/78 contrast pair figure is produced and
  guarded
