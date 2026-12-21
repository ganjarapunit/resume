# Theme and accessibility

The portfolio and the WCAG report page both open in the dark, high-contrast
theme by default. A visitor can toggle to light with the theme button, and
their choice is saved in `localStorage` and honoured on the next visit.

## Restoring the theme

Commit `45e18bf` (July 2026) replaced the original "WCAG High-Contrast Tokens"
with a lighter palette and forced the default to light. The new light accent
(`#f59e0b` on white) reached only 2.15:1, below WCAG AA. The original WCAG
tokens were restored on 17 December 2026 in `index.html` and
`wcag-report/index.html`:

- WCAG token values for both light and dark are back.
- Dark-theme overrides that still apply to the current page structure are
  back (`.btn-primary`, `.nav-links a.active`, `.hero-label`,
  `.hero-title em`, `.filter-tab.active`).
- The theme default is `dark` on both pages; a saved choice still wins.

## Verified contrast ratios

Measured with the WCAG 2.1 relative-luminance formula. Normal text needs
4.5:1; large text and UI components need 3:1.

| Pair | Light | Dark |
|------|-------|------|
| Body text on background | 18.58:1 | 15.70:1 |
| Muted text on background | 8.45:1 | 6.73:1 |
| Accent on background | 6.25:1 | 8.70:1 |
| Primary on background | 11.50:1 | 3.89:1 (large text / UI only) |
| White text on primary | 11.50:1 | 4.77:1 |

All text pairs meet AA. Primary in dark mode is used for buttons and UI
accents, not body copy, so its 3.89:1 meets the 3:1 UI requirement.

## Checking the theme

Open the page in a fresh browser profile (no saved `theme` in localStorage)
and confirm the rendered background is `rgb(13, 19, 33)` and text is
`rgb(236, 236, 236)`. Toggle twice and reload with a saved light choice to
confirm both paths still work.
