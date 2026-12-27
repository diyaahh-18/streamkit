# Empty states and feedback

A common pattern for dashboard lists, such as the Tool Library, session history and filtered results. The design uses the current StreamKit dashboard colors, spacing and rounded corners. The [static preview](empty-states-preview.html) demonstrates the proposed states; it does not implement real dashboard behavior.

## Anatomy

Use a bordered panel on the existing `--surface`, with centered content in this order: decorative illustration, short heading, one or two explanatory sentences, then actions. Keep the heading at the same hierarchy as the surrounding list. Use a 160 × 120 px illustration (4:3 viewBox), shrink it proportionally on narrow containers, and allow the text and actions to wrap. Use `--space-3` between elements and `--space-5` around the panel. Preserve the surrounding page heading, filters and navigation so the user does not lose context. On a narrow screen, stack actions instead of forcing them onto one row. Do not impose a fixed content height.

## State rules

| State | Use when | Heading / body example | Primary action | Secondary action | Illustration |
| --- | --- | --- | --- | --- | --- |
| First-use empty | The list is genuinely empty before a user adds anything. | **No saved tools yet** / Save a tool to find it here again. | Browse tools | Optional link to relevant help, only if available. | [First use](../../assets/empty-states/first-use.svg) |
| No search/filter results | A search or filter returned no matching records, not an empty account. Keep filters visible. | **No matching tools** / Try a different search or clear your filters. | Clear filters | Optional edit-search action if focus cannot reach the existing search easily. | [No results](../../assets/empty-states/no-results.svg) |
| Loading | A request is in progress. Do not report an empty list before it finishes. | **Loading tools** / Getting your saved tools ready. | None | None; allow cancellation only if the real operation supports it. | [Loading](../../assets/empty-states/loading.svg) |
| Recoverable error or offline | Data cannot be loaded and retry may help. Preserve existing data and filters when possible. | **Couldn't load tools** / Check your connection and try again. | Try again | Optional offline help or cached view if the feature supports it. | [Recoverable error](../../assets/empty-states/recoverable-error.svg) |

All four share the same 160 × 120 illustration size, broadcast-window motif and 2.5 px rounded strokes. The distinct marks supplement text; they never carry essential status alone. The SVGs are self-contained, with no scripts, external images or fonts.

## Copy and actions

Name the specific missing item or failed operation. Use short, sentence-case headings and direct, calm language. Say what users can do next without blame or vague errors. Never suggest actions unavailable in the current UI. A loading state has no retry or empty-result message until the operation ends. If offline is known, use an explicit heading such as “You're offline” instead of a generic failure. Don't claim a cause if the app cannot determine it.

Use one meaningful primary action; show a secondary action only when it serves a different useful path. Use native buttons for actions and links for navigation in the real dashboard. Ensure targets are at least 44 px high where possible and preserve a visible focus indicator. The static preview deliberately shows example action labels rather than nonfunctional buttons.

## Color and accessibility

- Dark: reuse existing tokens in `streamkit/web/styles.css`: body `#e8eef5`, muted `#91a0b3`, surface `#121720`, accent `#5b9dff`. The accent is suitable on that surface but not as text on white.
- Light (proposed preview, not a new dashboard theme): surface `#ffffff`, text `#18202b`, muted `#45566d`, primary `#245bb0` with white text. Use darker illustration strokes and keep the same hierarchy. The SVGs respond to `prefers-color-scheme`; the preview sets the corresponding color scheme on each example.
- High contrast: use solid surfaces, visible outlines and plain text labels. In forced-colors mode use system colors (`Canvas`, `CanvasText`, `ButtonFace`, `ButtonText`, `Highlight`); don't disable forced recoloring. The preview's high contrast section is a visual example, not a substitute for testing actual forced colors. Every message remains understandable if decorative images are hidden.
- Keep normal text at least 4.5:1 against its background. Test text and action contrast in the actual implementation, including hover and focus.
- Use `alt=""` on the four decorative SVGs when nearby heading and copy already identify the state. If reused independently, supply an appropriate accessible name or equivalent visible text.
- For dynamic implementation, announce loading and result changes politely using an existing live region or `role="status"`, and set `aria-busy` while the list is updating. Announce actionable errors promptly, without moving focus unexpectedly; don't repeat unchanged announcements. Keep buttons keyboard-accessible. The static reference uses ordinary headings and does not create live regions.
- Use the static loading illustration by default; any future animation should honor reduced-motion preferences. Do not depend on animation, hover, color or sound to convey state.

## Preview checks

Open the [preview](empty-states-preview.html) in a browser. At desktop and 390 px width, confirm four cards per theme, no horizontal scrolling, readable text, no clipped illustrations or action labels. Check at 200% zoom and with forced colors enabled. Confirm that the text communicates each state without images. The preview has no external requests, scripts or live-action controls. For a future dashboard implementation, additionally test keyboard operation, screen-reader announcements and actual actions as described in [ACCESSIBILITY.md](../../ACCESSIBILITY.md).
