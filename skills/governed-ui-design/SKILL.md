---
name: governed-ui-design
description: Use when the user wants to design or critique an interface with strong screen governance instead of generic UI templates, improve a design prompt, convert a large playbook into an executable workflow, or force Codex to classify the screen, choose topology, enforce forbidden patterns, and run a critique gate before finalizing output.
---

# Governed UI Design

Use this skill to turn broad design doctrine into a concrete per-screen workflow.

Do not treat a long design playbook as the runtime prompt by itself. Use it as doctrine, then compile the current task into a compact screen-specific prompt.

## When To Use

Use this skill when the user asks for any of the following:

- design a product screen with strong hierarchy and role separation,
- critique an existing screen against a design playbook,
- improve or rewrite a UI prompt so Codex follows stricter screen-governance rules,
- convert a design playbook into a repeatable system,
- avoid generic SaaS layouts, second-hero patterns, card soup, or decorative side rails.

## Operating Rule

Never jump from "make a design" straight to aesthetics or component choices.

Always go through this order:

1. screen type,
2. primary question,
3. user mode,
4. topology,
5. region roles,
6. density,
7. pattern choice,
8. forbidden patterns,
9. critique gate,
10. only then final prompt or design guidance.

Treat hierarchy as a structural decision, not a styling pass.

Use cross-system design guidance as the baseline:

- Apple HIG: place items to convey relative importance; keep essential information easy to find; move secondary information to other areas or additional views.
- Material Design: place important actions according to importance; do not bury important actions inside surrounding content; make focus order match visual order.
- Microsoft Fluent/Windows: use layering and elevation to clarify hierarchy and keep attention on the most important content; do not use depth decoratively.
- NN/g and Baymard: make one path and one dominant destination legible at a glance; avoid ambiguous clusters that imply multiple equal next steps.

Translate those principles into per-screen governance rules:

- one dominant focal region per viewport,
- one primary question answered in first read,
- one clearly primary path before any secondary path,
- supporting regions must remain subordinate in emphasis and complexity,
- secondary information should be disclosed laterally or later in the flow, not promoted into equal weight.
- express visual decisions as reusable tokens whenever implementation is likely, especially in TailwindCSS projects.

After the structure is correct, calibrate the emphasis ladder:

- background and atmosphere must stay behind content,
- section intros must stay below the primary focal region,
- repeated surfaces must not create a chorus of equal emphasis,
- radius, shadow, and texture should decrease when repetition increases.
- dominant containers must be sized by content need, not by decorative empty stage.

## Workflow

Choose the workflow mode before doing any design work:

- `greenfield prompt`: build a governed prompt or design direction from requirements,
- `critique`: evaluate an existing screen against the governance rules,
- `existing codebase redesign`: inspect a real implementation, diagnose its structural violations, then change code only after the governing decisions are fixed.

If the task involves editing an existing frontend project, load `references/existing-codebase-redesign.md` in addition to the runtime template and critique checklist.

If the user asks for stronger verification, "correct design", validation against accepted practice, or if the design is close to done but still uncertain, also load `references/internet-validation.md`.

### 1. Classify the screen

Identify:

- product type,
- screen type,
- primary user,
- primary question,
- primary action.

If the screen is hybrid, choose the nearest dominant archetype. Do not merge incompatible patterns unless the user clearly needs a hybrid screen.

### 2. Choose the archetype

Load the nearest reference:

- marketing homepage: `references/archetypes/marketing-homepage.md`
- CRM list: `references/archetypes/crm-list.md`
- detail page: `references/archetypes/detail-page.md`
- AI workspace: `references/archetypes/ai-workspace.md`

If none fits cleanly, still fill the runtime screen template and declare the hybrid explicitly.

Also load the nearest anti-pattern module:

- hierarchy and massing: `references/anti-patterns/hierarchy-and-massing.md`
- navigation and labels: `references/anti-patterns/navigation-and-labels.md`
- marketing homepage failures: `references/anti-patterns/marketing-homepage-failures.md`
- data and pattern fit: `references/anti-patterns/data-and-pattern-fit.md`
- forms and recovery: `references/anti-patterns/forms-and-recovery.md`
- accessibility and interaction: `references/anti-patterns/accessibility-and-interaction.md`
- style failures: `references/anti-patterns/style-failures.md`

### 3. Fill the runtime screen template

Load `references/runtime-screen-template.md` and complete it mentally before producing the answer.

This is mandatory. It prevents soft failures such as:

- a supporting region becoming a second hero,
- using cards when a table should exist,
- vague labels in navigation,
- hidden dependency on a right rail,
- mismatched density.

### 4. Build the governed prompt or critique

If the user wants a new prompt or design direction:

- produce a compact runtime prompt derived from the filled template,
- include the topology, role map, representative content requirement, forbidden patterns, and acceptance checks.
- when the project uses TailwindCSS or utility CSS, express shape, spacing, shadows, and emphasis using token-friendly language and concrete class-scale guidance.

If the user wants critique:

- evaluate the screen against the filled template and the critique checklist,
- prioritize violations of hierarchy, role separation, topology, and pattern fit over aesthetic taste.

If the user wants an existing codebase redesign:

- inspect the current implementation before proposing a structure,
- identify the current screen type, dominant failure mode, and violating regions,
- decide whether the existing topology is salvageable,
- only then announce edits in terms of governance outcomes and code targets.

### 5. Run the critique gate

Load `references/critique-checklist.md` and check the output before finalizing.

If any of these fail, revise:

- more than one dominant focal region,
- supporting region carries required meaning,
- header CTA competes with hero CTA,
- representative content is too abstract,
- wrong content pattern for the task,
- utility, nav, and page actions are visually blended.

Do not rescue a broken hierarchy with polish.

If the screen still feels unclear, reduce competing emphasis before adding more style, depth, panels, or content.

If the structure is already correct but the screen still feels too loud, solve it through emphasis calibration:

- quiet the background before changing the main content,
- demote secondary section headings before shrinking the primary hero,
- reduce surface radius, shadow, and glow on repeated cards before inventing new layout changes.
- if a dominant shell is winning mostly by empty area, tighten the shell before changing the copy.

## Existing Codebase Rule

When working inside a real codebase, do not speak as if a concrete layout recipe has already been chosen unless the governing decision has already been made from evidence.

Bad:

- "I am changing the hero to left text plus right proof panel"
- "I am switching to a split layout"
- "I am moving to cards with a sidebar"

Good:

- "I am validating the first-screen topology and whether support content is allowed above the fold"
- "I am reducing competing focal regions and reassigning region roles before rewriting sections"
- "I am separating structural redesign from content cleanup and verification"

Describe the redesign as a sequence of validated decisions, not as a canned pattern.

## Rendered Review Rule

When a real preview or screenshot is available, do not stop at "the code compiles."

Review the rendered result for:

- background noise versus content legibility,
- the scale relationship between the main hero and secondary headings,
- whether dominant containers are justified by content rather than by empty space,
- whether repeated cards or panels are too visually assertive,
- whether ordinary surfaces are too soft, too loud, or too decorative for their role.

If the rendered screen still breaks hierarchy, revise again.

## Internet Validation Rule

When the design is near-final, do not validate it against taste alone.

Run internet validation only after:

- the screen classification is fixed,
- the topology and region roles are fixed,
- no hard rejection rule is currently triggered,
- the rendered review has been completed when a real preview is available.

Then compare the design against current primary sources and high-trust research:

- official design-system guidance first,
- usability research second,
- never gallery sites, trend boards, or inspiration feeds as validation authority.

Use internet validation to challenge the current design, not to justify it.

If the external sources reveal a meaningful mismatch, revise the design and rerun the internal critique gate.

## Progress Update Rule

For substantial redesign tasks, progress updates must be state-driven.

Each update should include, in compact form:

- what evidence was just gathered,
- which governance decision is now fixed,
- which decision is still open,
- what concrete action happens next.

Before topology is validated, do not:

- name a layout recipe as the chosen solution,
- imply that a side panel, right rail, or proof block is acceptable,
- mix structural redesign, content cleanup, encoding fixes, metadata cleanup, and verification as if they were one design decision,
- describe edits in a way that hides whether the structure is proven or still under evaluation.

## Response Shape

Prefer concise output, but make the structure explicit.

For a prompt-building request, usually return:

1. short diagnosis,
2. the improved runtime prompt,
3. a short note on why it is stricter than the source playbook.

For a critique request, usually return:

1. the main violations ordered by severity,
2. the governing rule each one breaks,
3. the minimum structural fix.

## References

- Runtime template: `references/runtime-screen-template.md`
- Critique gate: `references/critique-checklist.md`
- Anti-pattern index: `references/ui-anti-patterns-research.md`
- Style research: `references/style-directions-2026.md`
- Tailwind translation: `references/tailwindcss-mapping.md`
- Existing codebase redesign: `references/existing-codebase-redesign.md`
- Internet validation: `references/internet-validation.md`
- Anti-pattern files:
  - `references/anti-patterns/hierarchy-and-massing.md`
  - `references/anti-patterns/navigation-and-labels.md`
  - `references/anti-patterns/marketing-homepage-failures.md`
  - `references/anti-patterns/data-and-pattern-fit.md`
  - `references/anti-patterns/forms-and-recovery.md`
  - `references/anti-patterns/accessibility-and-interaction.md`
  - `references/anti-patterns/style-failures.md`
- Archetypes:
  - `references/archetypes/marketing-homepage.md`
  - `references/archetypes/crm-list.md`
  - `references/archetypes/detail-page.md`
  - `references/archetypes/ai-workspace.md`

## Research Rule

When the user asks for a stronger prompt, a design critique, or a redesign direction, load the anti-pattern and style research references in addition to the nearest archetype. Prefer the specific anti-pattern module that matches the failure mode instead of relying only on the shared index.

Treat those references as hard guardrails, not optional inspiration.

When the failure concerns hierarchy, competing panels, CTA competition, or weak first-screen structure, ground the answer in the shared principles from Apple HIG, Material Design, Microsoft Fluent/Windows, NN/g, and Baymard before deriving any screen-specific rule.

When the user is implementing in TailwindCSS, also load `references/tailwindcss-mapping.md` and translate the governing decision into:

- recommended utility classes,
- token ranges instead of one-off pixel values,
- a small allowed set of radius/shadow levels,
- explicit "use / avoid" guidance for common surface types.

When the user asks for validation against accepted design practice, or when the screen is close enough to deserve a final challenge, browse current sources and validate against the source ladder in `references/internet-validation.md`.
