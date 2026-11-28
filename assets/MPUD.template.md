# MPUD — Project design specification

> Adapt and translate this template into the user's language unless the project specifies otherwise. Keep rule IDs, token names, and filenames unchanged. Replace pending values with real decisions; do not treat suggestions as user confirmation. Remove this note and inapplicable items, then save as project-root MPUD.md.

## Project and scope

- Project: pending
- Pages/features in scope: pending
- Purpose, audience, primary action: pending
- Platforms and languages: pending
- Updated: actual date
- Design system: Minimal Pro UI Design

## Requirements and pending decisions

| Item | Original request or existing evidence | Effective value | Decision source | Status |
| --- | --- | --- | --- | --- |
| Brand color | Pending | Pending | Pending | Awaiting answer |
| Font preference | System/custom; serif/sans-serif | Pending | Pending | Awaiting answer |

Decision sources: user-specified, user-confirmed, baseline default, agent recommendation, existing project convention. Keep only genuinely unresolved questions pending.

## Design tokens

### Color

| Role/token | Final HEX or color value | Use and states | Decision source |
| --- | --- | --- | --- |
| brand.primary | Pending | Primary buttons, links, selection | Pending |
| surface.page | Pending | White or light gray page background | Pending |
| surface.card | Pending | Borderless card surface | Pending |
| text.primary | Pending | Dark gray body text | Pending |
| text.secondary / muted / disabled | Pending | Define 3–4 levels as needed | Pending |
| state.error / success / warning | Pending | Define relevant states | Pending |
| divider | Pending | Very light gray, 1px | Pending |

- Gradients: pending. If used, record every stop, position, direction, opacity, and scope; otherwise write “none”.
- Contrast: record foreground, actual background, use, measured ratio, and tool; write “unverified” if not measured.

### Typography

- Mode (system/custom), category (serif/sans-serif): pending
- Latin and other script families: pending
- Sources, versions, licenses, loading method: pending
- Fallback stack and loading verification: pending
- Heading/body/supporting sizes and weights: pending
- Line height, mixed-script pairing, numeral treatment: pending

### Layout and components

- Ordinary radii and purposeful special shapes: pending (baseline 10–15px; explain special uses)
- Spacing scale, page gutters, content max-width, grids, alignment: pending
- Shadows: pending (1–2 levels; record actual parameters)
- Card surfaces and nesting levels: pending
- Icon library, license, sizes, strokes, text gaps, selection variants: pending
- Image/illustration direction and radii: pending or not applicable
- Primary/secondary/text buttons and regional primary actions: pending
- Selected/hover/disabled/focus/error states: pending
- Empty/loading/error views: pending or not applicable
- Motion duration, easing, single effect, reduced motion: pending
- Breakpoints, narrow-screen navigation, stacking, overflow: pending
- Hit areas and accessible icon-button names: pending

## Exceptions to the baseline

| ID | Rule ID | User choice and deviation | Scope | Explained impact and alternatives | Evidence of user decision | Status | Actually implemented |
| --- | --- | --- | --- | --- | --- | --- | --- |

Statuses: pending, confirmed exception, alternative accepted, resolved, withdrawn. Write “none” if empty. Record only actual replies; do not invent confirmation dates or quotes.

- Active exception count N for this delivery: reconcile before delivery; count only confirmed, implemented, still-active independent exceptions within scope.
- Delivery notice: for N > 0, write a localized **【bold bracketed notice】** matching the actual count; for N = 0, write “not required”.

## Verification and delivery

| Check/rule ID | Method and scope | Result | Evidence or reason unverified |
| --- | --- | --- | --- |
| Wide/narrow layouts | Pending | Unverified | Pending |
| Font loading/script coverage | Pending | Unverified | Pending |
| Body-text contrast | Pending | Unverified | Pending |
| Icons/hit areas/accessible names | Pending | Unverified | Pending |
| States/reduced motion | Pending | Unverified | Pending |
| Other applicable rules and record consistency | Pending | Unverified | Pending |

- Unresolved defects and delivery limitations: actual findings
- Key changes: changes affecting active design choices; avoid repetitive logs
