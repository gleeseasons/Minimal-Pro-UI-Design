# Clarification and conflict handling

Use the user's language for questions and delivery notices. The English examples below illustrate behavior, not mandatory wording.

## Ask only what is needed

Extract decisions from the initial request, subsequent replies, existing MPUD.md, and clear project conventions. Ask only for missing information that affects the task. Prefer a compact batch of 2–4 easy questions over a questionnaire about every design parameter.

Example; omit any question already answered:

> Before I start, two visual preferences would help:
> 1. What brand color would you like? HEX is ideal (e.g. #0284C7), but a description such as “sky blue” also works. If you have no preference, I can recommend one for the product.
> 2. Would you prefer system or custom fonts? For custom fonts, do you want modern sans-serif or a more editorial serif? Let me know any specific family; otherwise I use Plus Jakarta Sans with Source Han Sans for Chinese, or open-source Source Han Serif for a serif direction.

Ask about purpose, primary actions, or essential content only when still unclear and relevant. Do not reopen site-wide font or color decisions for a local button adjustment that can use existing conventions.

Translate descriptive colors into explicit HEX and explain the selected value in MPUD.md. If the color materially affects delivery and the user has not delegated selection, propose a value and wait for confirmation, ideally alongside other necessary questions. “Choose for me” authorizes selection without another confirmation.

Apply font answers directly:

- System fonts: use an appropriate platform stack; do not force remote fonts.
- Custom sans-serif, no family specified: Plus Jakarta Sans, with an open-source Chinese sans-serif if needed.
- Custom serif, no family specified / Song-style Chinese: Source Han Serif SC or Noto Serif SC.
- You decide: choose for the product and record the reasoning. Defaults apply only where the user has not specified a family.

Keep unanswered decisions pending. Continue independent work without assuming elapsed time means agreement. Explicit delegation of defaults permits proceeding.

## Conflict workflow

1. **Detect:** Compare the choice with a specific rule ID and check its scope. A secondary-button border does not violate the card-border rule; a selected filled icon paired with an outline is allowed.
2. **Explain:** State “This conflicts with the baseline's … requirement and may …”. Do not say simply “ugly” or flatter the choice before objecting.
3. **Offer alternatives:** Give one or two actionable compliant options. Label illustrative HEX values as candidates and check gradient lightness as well as hue. If the user has explicitly declined alternative suggestions, explain the conflict and impact without continuing to recommend alternatives.
4. **Wait for a decision:** Defer affected implementation while continuing unrelated work. Distinguish pending, alternative accepted, original choice insisted upon, and new option proposed.
5. **Implement:** Adopt an accepted alternative. Reassess a new option. Record and implement an explicit informed insistence as a confirmed exception. Multiple choices confirmed together do not need individual confirmation loops.
6. **Reconcile:** Count only active exceptions at delivery. If the user returns to a compliant choice, mark the exception resolved and exclude it. Explain consequences without blaming the user.

### Example: a cross-hue gradient

User: “I want a green-to-blue gradient.”

> Green to blue conflicts with this baseline's gradient rule. The large hue change may make the page feel less cohesive. I suggest a restrained light-to-medium green or medium-to-dark green gradient. Which would you prefer? If you still want green to blue, let me know and I will implement it as a recorded exception.

- “Light to medium green”: implement that alternative, check actual stops, and count no exception.
- “What about black to white?”: reassess the excessive lightness span; offer nearby grays or a solid color. Neutral colors do not automatically make the gradient compliant.
- “Understood; keep green to blue”: implement and record one C03 exception without another confirmation for the same scope.
- No reply: keep the choice pending; do not silently implement either option.

A conflicting choice in the initial prompt, even with “no alternatives,” is not yet informed insistence. Explain its rule conflict and impact once, respect the request not to pitch alternatives, then await an explicit informed decision. If the user has already received that explanation for the same choice and scope, do not repeat the process.

### Example: a dark theme

> A dark page background conflicts with this baseline's white-or-light-gray background requirement. I suggest a light gray canvas, white cards, and dark gray text. If you still prefer a dark theme, I will implement it and record the exception.

Do not claim dark themes are universally poor design. Explain the conflict with this system. If the user insists, still check contrast correctly for the dark design; one exception does not waive other rules.

## Counting boundaries

- One cross-hue gradient reused on eight pages: one C03 exception, with all eight pages listed in scope.
- Two independently selected gradient designs: separate exceptions.
- A colored page background and emoji functional icons: separate choices and rules, recorded separately.
- A confirmed gradient exception later replaced with a solid color: retain history as resolved; active count is zero.
- Secondary-button borders and purposeful pill buttons allowed by the rules: not user exceptions.
- An agent forgetting the mobile layout: a defect to fix, not a confirmed exception.

## Delivery notice

For N > 0, append a localized notice after the normal delivery summary, for example:

**【This design retains 1 confirmed exception to the design baseline, which may affect visual consistency. If you would like to revisit it, tell me and I can suggest compliant refinements.】**

The full sentence must be bold and enclosed in 【】, even when its language is not Chinese. Match the actual count in MPUD.md and the implementation. Do not inject the notice into the product UI or emit a zero-exception notice.
