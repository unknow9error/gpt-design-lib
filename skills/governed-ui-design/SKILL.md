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

## Workflow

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

If the user wants critique:

- evaluate the screen against the filled template and the critique checklist,
- prioritize violations of hierarchy, role separation, topology, and pattern fit over aesthetic taste.

### 5. Run the critique gate

Load `references/critique-checklist.md` and check the output before finalizing.

If any of these fail, revise:

- more than one dominant focal region,
- supporting region carries required meaning,
- header CTA competes with hero CTA,
- representative content is too abstract,
- wrong content pattern for the task,
- utility, nav, and page actions are visually blended.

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
