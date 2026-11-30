# Design review checklist

Numbers are starting points that work for most interfaces. A deliberate brand decision can override them, as long as the accessibility criteria are met.

## 1. Hierarchy and layout

- One clear primary action per view. Secondary actions look secondary (outline or text button), not like a second primary.
- The most important element is the most prominent: size, weight, color and position agree with each other.
- Related things are close together, unrelated things further apart (proximity). Spacing between groups at least 2× the spacing inside a group.
- Content aligns to a grid. Count the distinct left edges: fewer is calmer.
- Line length for running text: 45 to 75 characters.
- Nothing competes for attention without a reason: at most one strong accent per area.

## 2. Typography

- At most two typefaces, usually one. Hierarchy comes from size and weight, not from many fonts.
- A type scale with a consistent ratio (for example 1.2 or 1.25). Avoid sizes that are only 1 to 2 px apart.
- Body text at least 16 px on the web, 17 pt on iOS (Dynamic Type "Body"), 16 sp on Android.
- Line height: about 1.4 to 1.6 for body text, 1.1 to 1.25 for large headings.
- Headings slightly tighter letter spacing; all caps and small labels slightly wider (about +0.05 em to +0.1 em).
- No justified text on screens. Left-aligned for running text; centered only for short blocks.
- Enough weight contrast between levels (for example 400 body, 600 to 700 headings).
- Numbers in tables and prices use tabular figures if the font has them.

## 3. Spacing and alignment

- One spacing scale, for example 4 or 8 px steps (4, 8, 12, 16, 24, 32, 48, 64). Values outside the scale are findings.
- Padding inside buttons and inputs consistent across the product.
- Icons optically centered with their labels; icon and text share a baseline or a center line.
- Cards and sections use the same corner radius family (for example 8 / 12 / 16 px), not random values.

## 4. Color and contrast (WCAG 2.2)

- **1.4.3 Contrast (Minimum):** text at least 4.5:1 against its background; large text (24 px regular or 18.66 px bold and up) at least 3:1.
- **1.4.11 Non-text Contrast:** borders of inputs, focus indicators, icons that carry meaning and chart elements at least 3:1 against adjacent colors.
- **1.4.1 Use of Color:** color is never the only way to show information (errors, required fields, links in text, chart series). Add text, an icon or a pattern.
- One accent color for actions; status colors (success, warning, error) used only for status.
- Placeholder text is not a label and usually fails contrast.
- Dark mode: avoid pure black backgrounds with pure white text for long reading; use near-black and off-white. Re-check contrast for every token in both themes.
- Disabled elements are exempt from contrast, but must still be recognizable as disabled.

## 5. States and interaction

- Every interactive element has visible hover (pointer devices), focus, active, and disabled states.
- **2.4.7 Focus Visible:** keyboard focus is always visible. **2.4.11 Focus Not Obscured (Minimum):** sticky headers, banners or chat widgets do not hide the focused element.
- **2.5.8 Target Size (Minimum):** targets at least 24 × 24 CSS px (or enough spacing). Aim for 44 × 44 pt on iOS and 48 × 48 dp on Android.
- **2.5.7 Dragging Movements:** anything done by dragging also works with a single pointer without dragging.
- Loading, empty, error and success states exist and are designed, not left blank.
- Feedback within about 100 ms for direct actions; show progress for anything that takes longer than about 1 second.
- Destructive actions ask for confirmation or offer undo.
- **4.1.3 Status Messages:** messages that appear without a focus change (saved, error, results updated) are announced to screen readers through a live region.
- **2.4.3 Focus Order:** when the focused element is removed or hidden (a dialog closes, an "Approve" button disappears after the click), focus moves to a sensible place instead of falling back to the page.
- New controls that appear in a scrolling area (a chat log, a list) are scrolled into view.
- User input is never lost: if an action is refused (busy, offline, validation), the typed text stays and the reason is shown.
- State is announced once: a toggle uses `aria-pressed` or `aria-checked` with a stable label, and does not also change its label to the state ("Mute" / "Unmute" plus `aria-pressed` says it twice).

## 6. Forms

- **3.3.2 Labels or Instructions:** every field has a visible label. Placeholders only show examples.
- **3.3.1 Error Identification** and **3.3.3 Error Suggestion:** errors are described in text next to the field, with how to fix them, not only a red border.
- Required fields are marked, and the marking is explained once.
- **1.3.5 Identify Input Purpose:** personal data fields use the right `autocomplete` values; right input types (email, tel, number) for the right keyboard.
- **3.3.7 Redundant Entry:** don't ask for the same information twice in one process.
- **3.3.8 Accessible Authentication (Minimum):** no cognitive test to log in; allow paste and password managers.
- Labels above fields scan faster than labels beside them on narrow screens.

## 7. Motion

- Motion has a purpose: show where something came from, what changed, or what is loading.
- UI transitions about 150 to 300 ms; larger movements up to about 500 ms. Ease-out for entering, ease-in for leaving.
- `prefers-reduced-motion` is respected: replace movement with a fade or no animation (WCAG 2.3.3 Animation from Interactions, AAA, is a good target).
- **2.3.1 Three Flashes or Below Threshold:** nothing flashes more than three times per second.
- **2.2.2 Pause, Stop, Hide:** anything that moves, blinks or scrolls automatically for more than 5 seconds can be paused.

## 8. Content and microcopy

- Buttons say what happens: "Save changes", "Send invoice", not "OK" or "Submit".
- One term per concept across the product.
- Error messages say what went wrong and what to do next, without blame.
- Headings describe the content below them (**2.4.6 Headings and Labels**).
- Links make sense out of context; avoid "click here".
- **2.5.3 Label in Name:** the accessible name of a control starts with its visible text. A button that shows "Play" must not be named only "Start audio preview", because voice control users say what they see.

## 9. Consistency

- Colors, radii, shadows, spacing and type come from tokens or a shared scale.
- One icon style (outline or filled, one stroke width, one corner style).
- The same component looks and behaves the same everywhere.
- Platform conventions are followed where users expect them (navigation, back behavior, system controls).
- Watch for CSS side effects: a global rule (for example `:focus-visible { border-radius: 6px }`) can override a component's own shape or color in one state only. Compare computed styles across states.

## 10. Responsiveness and zoom

- **1.4.10 Reflow:** content works at 320 CSS px width without horizontal scrolling (except data tables, maps and similar).
- **1.4.4 Resize Text:** text can be zoomed to 200 % without loss of content or function.
- **1.4.12 Text Spacing:** layouts survive increased line height, paragraph, letter and word spacing.
- Touch layouts: primary actions within thumb reach on phones; no hover-only information.

## 11. Sound (only if the interface uses sound)

- Sound is off by default or easy to turn off, and the choice is remembered.
- Sound is never the only signal: every sound has a visible state and, for status changes, a live region message (4.1.3).
- **1.4.2 Audio Control:** audio that plays automatically for more than 3 seconds can be paused or stopped; better, loops stop by themselves within 3 seconds.
- Sounds come from one family (shared key, timbre and room), so they feel like one product.
- Loudness follows importance: frequent sounds are quiet and short; rare, important ones are clearer.
- Repeated triggers are rate-limited, so fast events don't turn into noise.
- `prefers-reduced-motion` is a reasonable signal to make sound quieter or turn it off.
