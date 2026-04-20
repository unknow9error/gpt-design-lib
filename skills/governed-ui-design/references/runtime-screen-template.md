# Runtime Screen Template

Use this template internally before answering. Fill every field with concrete values.

## Screen Classification

- Product type:
- Screen type:
- Primary user:
- User mode:
- Primary question this screen must answer:
- Primary action:
- Secondary actions:

## Structural Choices

- Content type:
- Density level: `relaxed | standard | compact`
- Navigation model: `top | side | mixed`
- First-screen topology:
- First-screen reading path:
- Implementation mode: `agnostic | tailwindcss | custom-css`
- Is a side panel allowed:
- Why:
- Chosen archetype:

## Region Role Map

Map each visible region to exactly one role.

- Identity:
- Global navigation:
- Local navigation:
- Utility:
- Command:
- Page header:
- Primary content:
- Supporting content:
- Feedback:
- Secondary tools:

## Representative Content

- Required:
- What exact thing must be shown:
- Why it is the correct proof:

## Forbidden Patterns

List the likely failure modes for this screen.

- Forbidden 1:
- Forbidden 2:
- Forbidden 3:
- Forbidden 4:
- Forbidden 5:

## Current Implementation Violations

Use this section when redesigning an existing codebase.

- Violation 1:
- Violation 2:
- Violation 3:
- Structural issues vs cleanup issues:

## Acceptance Checks

- What should be visually first:
- What should be visually second:
- What must remain secondary:
- What secondary information is intentionally deferred to later or elsewhere:
- What the screen should still communicate if supporting content disappears:
- Which pattern must be used:
- Which pattern must not be used:
- What would make this screen feel generic or wrong:
- Which radius scale best matches the screen tone:
- Which shadow/elevation scale best matches the screen tone:
- How quiet the background treatment must remain:
- How secondary section headings stay below the primary hero:
- How repeated surfaces stay visually restrained:
- How dominant containers stay proportional to their content:

## Massing Check

- Largest region by area:
- Loudest region by contrast and visual signal:
- Region with the most subcontainers:
- If a secondary region wins 2 of 3 checks, must redesign: `yes | no`

## Hard Rejection

- Would this create a second hero:
- Does the support region carry required meaning:
- Does the CTA system have more than one equally loud next step:
- Is proof being confused with conversion:
- Does focus order disagree with visual hierarchy:
- Is depth, shadow, glow, or contrast being used to simulate importance instead of reflecting it:
- If any answer is yes, redesign required: `yes | no`

## Redesign Execution

Use this section when the task involves code edits.

- Governing decision now fixed:
- Governing decision still open:
- Code edit order:
- Verification command:

## Rendered Review

Use this section when a preview or screenshot is available.

- Background noise verdict:
- Heading hierarchy verdict:
- Surface restraint verdict:
- Container fit verdict:
- If rendered output still feels over-amplified, what gets reduced first:

## Internet Validation

Use this section when stronger external validation is required.

- Preconditions met for internet validation: `yes | no`
- Which decisions still need outside confirmation:
- Official sources to check:
- Research sources to check:
- External validation verdict:
- What changed after external validation:

## Prompt Compiler Output

Convert the filled template into a short runtime instruction block that includes:

- screen purpose,
- topology,
- reading path,
- role separation,
- representative content requirement,
- forbidden patterns,
- critique conditions,
- implementation mapping when relevant.
