# Design rules

These rules define the MPUD baseline. Follow explicit prohibitions, limits, and minimums; adapt examples and recommendations to the project. Explain deviations and record informed user confirmation through SKILL.md's conflict workflow.

## 1. Color

| ID | Rule |
| --- | --- |
| C01 | Use 1–2 brand colors, preferably neighboring hues or shades of one hue. Consistent semantic status colors do not count as additional brand colors. |
| C02 | Page backgrounds must be white or light gray. Reserve brand color for emphasis such as buttons, links, and selection; do not flood body copy or page backgrounds with it. A dark theme requires the exception workflow. |
| C03 | Do not depend on gradients by default. When needed, use restrained neighboring hues, shades of one hue, or opacity changes within one hue. Differences should be perceptible but subtle. Avoid major hue shifts such as blue–purple and green–blue, and extreme lightness spans such as black–white. A shared hue alone does not guarantee a restrained gradient. |
| C04 | Avoid pure black #000000 for body text; prefer dark gray such as #1F2329 or #333333. Ordinary body text must have at least 4.5:1 contrast against its actual background. Account for compositing when opacity is involved. Avoid pale gray text on light gray backgrounds. A pale brand color may remain decorative while darker text or button colors ensure legibility; explain changes to its use. |
| C05 | Keep ordinary text colors to 3–4 semantic levels per page: primary, secondary, supporting, disabled. Avoid many nearly identical grays. Define necessary error and link colors separately without proliferating gray levels. |

Judge gradient spans visually; do not invent a numeric color-distance threshold. Light green to medium green or medium green to dark green are candidate directions, not automatic passes. Check actual stops. A solid color is also a valid alternative.

## 2. Icons

| ID | Rule |
| --- | --- |
| I01 | Do not use emoji as functional UI icons. |
| I02 | Use one open-source icon library for the main interface, such as Remix Icon. Do not casually add libraries. A special campaign page may justify a scoped exception. Brand logos are brand assets, not additional functional icon libraries. |
| I03 | Do not mix filled and outline icons arbitrarily. Prefer outline icons; use a corresponding filled variant for selection, paired with the unselected outline variant. |
| I04 | Keep size and stroke weight consistent within each hierarchy. Navigation at 20px, inline icons at 16px, and icon-to-text gaps of 4–8px are recommendations. |
| I05 | In sidebars and selection lists, use icon plus text without decorative backgrounds behind individual icons. Align by visual weight, not only geometric bounds. |

## 3. Typography

| ID | Rule |
| --- | --- |
| T01 | Establish the user's system/custom-font preference before making unexplained font choices. Prefer suitable open-source custom fonts. Sans-serif often suits modern products; serif often suits literary work. These are suggestions, not substitutes for user preference. |
| T02 | Define and reuse a site-wide type scale. Example: headings 20/18px, body 14px, supporting text 12px. These examples are not fixed sizes for every product. Use regular body weight and a modest increase for headings; avoid pervasive bold text. |
| T03 | Recommended line height is 1.5–1.7. Check mixed-script pairings and consider tabular numerals where useful. Do not assume a Latin family covers Chinese or other scripts. |

See [Font guidance](fonts.md) for defaults and sourcing. System fonts are a supported user choice. Apply SKILL.md's open-source defaults only when custom fonts are selected without a specified family.

## 4. Layout

| ID | Rule |
| --- | --- |
| L01 | Keep ordinary component radii within 10–15px. Avoid indiscriminate fully rounded shapes. Purposeful pill buttons and similarly justified special shapes are allowed; do not extend this allowance to every card. |
| L02 | Cards must not use strokes, borders, or border-simulating rings. Establish them with light gray page backgrounds, surface contrast, and subtle visible shadows, not heavy glows. Input borders, secondary-button borders, and necessary dividers remain allowed. |
| L03 | An outer card may contain at most two further nested card levels. Beyond that, restructure and use a button to open a dedicated page rather than adding another card layer. |
| L04 | Use a shared spacing scale, such as 4/8/12/16/24/32px, instead of arbitrary 7px or 13px layout gaps. This scale governs spacing, not separate categories such as 1px dividers or 10–15px radii. |
| L05 | Establish decreasing whitespace rhythm across sections, cards, elements, and text. Keep text line height readable rather than mechanically comparing every numeric value. Provide page gutters and preferably a content max-width. |
| L06 | Use consistent grids and alignment, usually left-aligned. Avoid unexplained switching between centered and left-aligned content. Align labels, inputs, and buttons. Button groups may use equal or content-based widths, with consistent gaps. |
| L07 | Limit screen density. Group with space and subtle dividers rather than repeated bordered wrappers. Emphasize one primary action per screen and subordinate other actions. |

## 5. Interaction and states

| ID | Rule |
| --- | --- |
| S01 | Distinguish primary, secondary, and text buttons. At most one primary button per region: solid brand fill for primary, border or pale fill for secondary, no background for text buttons. |
| S02 | Keep selection, hover, and disabled states consistent and restrained. Options include brand-colored text, a subtle shadow, or reduced disabled opacity. Design relevant empty, loading, and error states, not only populated screens. |
| S03 | Use a brand-colored input border or subtle halo for focus. Use consistent red plus explanatory text for errors. Place required markers and helper text consistently. Do not remove visible keyboard focus in pursuit of restraint. |

## 6. Motion

| ID | Rule |
| --- | --- |
| M01 | Keep motion simple. Avoid exaggerated lifting, large color changes, or suddenly appearing borders to indicate selection. A subtle shadow change or gray-to-dark-gray text transition is enough; darker text does not require pure black body copy. |
| M02 | Use 150–300ms transitions with ease/ease-out. Avoid bouncing. Choose one principal effect per interaction rather than stacking translation, scale, and color changes. |
| M03 | Respect the system's reduced-motion preference; handle prefers-reduced-motion on the Web. Animation must be optional and unnecessary for core functionality. |

## 7. Consistency, responsiveness, and accessibility

| ID | Rule |
| --- | --- |
| A01 | Define 1–2 shared shadow levels, such as card and overlay. Use very light gray 1px dividers with weaker visual presence than card layering; avoid thick or dark lines. |
| A02 | Use a consistent illustration/image direction, such as flat, linear, or realistic, and match image radii to cards. Keep custom scrollbars unobtrusive. |
| A03 | At minimum, support narrow-screen card stacking and collapsed navigation. Check overflow; desktop alone is insufficient. Choose and record content-driven breakpoints. |
| A04 | Clickable hit areas must be at least 40×40px; their visible icons may be smaller. Give icon buttons accessible names, preferably visible text or aria-label on the Web, not only a hover tooltip. |

## Delivery check

Check applicable pages and states against these IDs. Distinguish passed, confirmed exception, needs fixing, not applicable, and unverified. Record reproducible evidence in MPUD.md, such as code locations, tool results, or inspected viewport sizes. Do not turn “no issue observed” into a claim that every check passed.
