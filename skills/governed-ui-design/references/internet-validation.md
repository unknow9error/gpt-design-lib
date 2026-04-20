# Internet Validation

Use this file when the user asks for stronger validation, "correct design", accepted practice, or a final verification pass against current external guidance.

This phase exists to challenge a near-final design with current, higher-trust sources from the internet.

Do not use it as a shortcut around internal governance.

## Preconditions

Only run internet validation if all of these are materially true:

- the screen classification is fixed,
- the primary question is fixed,
- the topology is fixed,
- no hard rejection rule is currently active,
- the rendered review is complete when a real preview exists,
- the remaining uncertainty is about design correctness, not about basic structure.

If these are not true, go back to the internal workflow first.

## Source Ladder

Validate in this order:

1. official platform or design-system guidance,
2. accessibility standards when relevant,
3. NN/g and Baymard,
4. only then other supporting material if still needed.

Preferred source families:

- Apple HIG for layout, hierarchy, alignment, and placement,
- Material Web and Material theming for tokenization, shape, color roles, and component priority,
- Microsoft Learn / Fluent / Windows guidance for hierarchy, spacing, layering, and layout,
- W3C / WCAG for accessibility and interaction checks,
- NN/g for visual hierarchy and scanning behavior,
- Baymard for homepage clarity, click-target interpretation, and path clarity.

Reject low-trust validation sources:

- Dribbble,
- Behance,
- inspiration galleries,
- trend posts,
- random design hot takes.

## External Validation Questions

Choose only the questions that match the screen and the current uncertainty.

Typical checks:

- Does the hierarchy match current official guidance on importance and reading order?
- Is the action priority consistent with accepted CTA emphasis?
- Does the layout pattern fit the task family?
- Are shape, color, and elevation used as role signals rather than decoration?
- Are repeated surfaces restrained enough?
- Is responsive behavior or content grouping aligned with accepted layout guidance?
- Are click/tap areas and destinations clear?

Do not browse aimlessly. Start from the exact open question.

## Validation Method

1. State the current open decision.
2. Browse 2 to 4 current high-trust sources relevant to that decision.
3. Summarize where they agree.
4. Note any meaningful disagreement.
5. Compare the current design to that consensus.
6. Revise if needed.
7. Re-run the internal critique gate.

Treat agreement across multiple high-trust sources as stronger than one isolated source.

## Decision Rule

If the current design conflicts with 2 or more high-trust sources on a meaningful point, revise the design.

If the current design aligns with the majority of relevant high-trust sources and no hard rejection rule is active, external validation passes.

Do not force revision for trivial stylistic variation when the structural rule is already satisfied.

## Source Notes

These are strong baseline sources for current accepted practice:

- Apple HIG Layout: https://developer.apple.com/design/human-interface-guidelines/layout
- Apple HIG overview: https://developer.apple.com/design/human-interface-guidelines/
- Material Web Theming: https://material-web.dev/theming/material-theming/
- Material Web Shape: https://material-web.dev/theming/shape/
- Material Web Color: https://material-web.dev/theming/color/
- Windows Design overview: https://learn.microsoft.com/en-us/windows/apps/design/
- Windows Layout overview: https://learn.microsoft.com/en-us/windows/apps/design/layout/
- Windows content basics: https://learn.microsoft.com/en-us/windows/apps/design/basics/content-basics
- Windows layering: https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/layering
- NN/g Visual Design Principles: https://www.nngroup.com/articles/principles-visual-design/
- Baymard hit-area clarity: https://baymard.com/blog/hit-areas-in-visual-elements
- Baymard homepage pitfalls: https://baymard.com/blog/ecommerce-homepage-ux

Use the most relevant subset for the current screen rather than loading everything.

## Output Shape

When reporting internet validation, keep it compact:

1. open question,
2. sources checked,
3. where the sources agree,
4. whether the current design passes or needs revision,
5. what changed after validation if anything.
