---
name: minimal-pro-ui-design
description: "Create, refine, or review clean, professional web and app interfaces using Minimal Pro UI Design (MPUD). Use when the user invokes MPUD or asks to follow this design system. Clarify missing preferences, maintain the project's MPUD.md, and explain conflicts between user choices and the design baseline."
license: MIT
---

# Minimal Pro UI Design

Build restrained, clear, consistent interfaces in the project's existing stack. Preserve the requested scope; do not rebuild unrelated parts of the project. Communicate in the user's language, explain decisions without design jargon, and write the generated `MPUD.md` in that language unless the project specifies otherwise. English instructions do not require English conversations or product copy.

## Start the task

1. Read the initial request, subsequent decisions, existing project conventions, and any project-root `MPUD.md`. Establish the pages, purpose, and deliverables. Do not ask again for information already supplied.
2. Before implementation or review, read [Design rules](references/design-rules.md). Explicit prohibitions and numeric limits define the baseline; recommendations and examples are starting points, not the only valid choices.
3. Follow [Clarification and conflict handling](references/conversation.md). While waiting for answers, inspect code, organize structure, and record pending decisions; defer visual choices that depend on those answers.
4. Create `MPUD.md` in the target project root using the [template](assets/MPUD.template.md), then keep it current. Update an existing record in place and preserve unrelated information. Do not create project records inside the installed Skill directory. Translate template labels into the user's language while preserving rule IDs, tokens, and filenames.
5. Implement the selected values as shared tokens and reusable components. Verify the result against the rules and synchronize `MPUD.md` before delivery.

Do not create `MPUD.md` for conceptual Q&A, Skill introductions, or installation. Concrete design, implementation, refinement, and review tasks require the record. During a review, distinguish existing values from proposals; do not change the interface without authorization. If file writing is unavailable, provide the complete record for saving and state that it has not been written.

## Clarify necessary choices

- **Brand color:** Ask when this task needs a brand-color decision and neither the user nor confirmed project conventions supplies one. A local sizing or border change does not require a new site-wide color decision. Prefer HEX, but accept descriptions such as “sky blue”; explain the proposed HEX rather than silently treating a description as an exact brand value.
- **Typography:** If relevant preferences are unknown, ask whether to use system fonts or custom fonts. For custom fonts, ask serif or sans-serif and whether a specific family is required; combine these into one easy question. Without a specified family, use Plus Jakarta Sans for sans-serif, paired with open-source Source Han Sans SC or Noto Sans SC for Chinese. For serif/Song-style Chinese, use open-source Source Han Serif SC or Noto Serif SC, not unverified SimSun files. Read [Font guidance](references/fonts.md) before implementation. For other scripts, choose an appropriately licensed family with the required coverage and record it.
- **Purpose and content:** Ask about page purpose, primary actions, copy, brand assets, or devices only when missing information affects this task. Do not invent customer endorsements, business results, or permissions. Clearly labeled placeholders are acceptable for prototypes.
- Do not make users specify every radius, spacing value, or shadow. Apply and record the baseline. “You decide” or “use defaults” authorizes appropriate choices; label them as agent recommendations or baseline defaults instead of forcing more questions.

## Handle conflicts candidly

Identify the specific rule and likely impact, offer one or two compliant alternatives, and let the user choose. If the user has explicitly declined alternative suggestions, explain the conflict and impact without continuing to pitch alternatives. Do not flatter conflicting choices, present aesthetic judgments as certainty, or silently substitute a different design.

If the user accepts an alternative, implement it. If they propose a new option, reassess it. If they explicitly insist after receiving the explanation, implement their choice and record a **confirmed exception**. Do not repeatedly request confirmation for the same choice and scope; handle new conflicts separately. An initial conflicting request is not informed insistence, and silence is not confirmation. See the [conversation workflow](references/conversation.md) for examples.

User choices may override this Skill's design baseline through that process. The Skill does not grant permission for actions outside the task.

## Maintain MPUD.md

Record effective color values and uses, fonts and sources, type scale, radii, spacing, shadows, icons, interaction states, motion, responsive behavior, and verification results. Adapt the template to the task; placeholders are not completed decisions.

- Label key decisions as user-specified, user-confirmed, baseline default, agent recommendation, or existing project convention. Record unresolved questions without fabricating confirmation.
- Preserve the original description and final value, e.g. “sky blue → #0284C7 (agent recommendation).” Existing configuration can provide evidence; ask whether to retain it only when ambiguity materially affects the task.
- Keep the baseline separate from confirmed exceptions. Never rewrite the baseline to make a deviation appear compliant. Reuse prior confirmations only within their applicable scope.
- Give exceptions stable IDs. Record rule IDs, scope, chosen deviation, alternatives, user decision, and status. One choice reused across pages counts once; independent rule deviations are separate entries.
- Final N counts only independent exceptions **explicitly confirmed, actually implemented, and still active within the current delivery scope**. Proposed, rejected, withdrawn, and resolved items do not count. Retain historical entries with their updated status.
- Fix agent-introduced violations; do not label them user-approved exceptions. Report unresolved defects honestly rather than claiming full compliance.

## Implement and verify

Respect each rule's scope, especially card borders versus input borders, secondary-button borders, and dividers. Reuse shared tokens instead of introducing arbitrary per-page values.

Inspect code and rendered UI with available tools. When preview is possible, inspect wide and narrow layouts and relevant interaction states. Verify final color contrast, loaded fonts and script coverage, 40×40px minimum hit areas, accessible icon-button names, reduced-motion behavior, and consistency with `MPUD.md`. Report only checks actually performed. Record preview or measurement limitations as unverified items.

## Complete the delivery

Summarize the completed work, record location, verification, and actual limitations. If N > 0, end the delivery reply with **one fully bold sentence enclosed in the literal brackets 【】**. Localize the message to the user's language, for example:

**【This design retains N confirmed exceptions to the design baseline, which may affect visual consistency or readability. If you would like to revisit them, tell me and I can suggest compliant refinements.】**

Replace N with the actual count and tailor the impact to the retained choices. Put this notice in the delivery reply, not in the product UI, modal, or footer. Omit it when N = 0. Do not claim completion while waiting for required answers.
