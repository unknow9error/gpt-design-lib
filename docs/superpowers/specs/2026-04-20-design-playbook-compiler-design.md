---
title: Design Playbook Compiler
date: 2026-04-20
status: approved-by-default
---

# Design Playbook Compiler Design

## Goal

Turn the universal design playbook into an execution system that is easier for Codex/GPT to follow reliably during real UI work.

The problem is not missing theory. The problem is runtime discipline. A large doctrine document can teach principles, but it does not force the model to:

- classify the screen correctly,
- choose the right topology before styling,
- enforce forbidden patterns,
- run a critique gate before finalizing output.

The solution is a small system with explicit layers.

## Scope

This design covers the prompt system and local skill only. It does not cover app code, Figma automation, or a visual component library.

Included:

- a master operating workflow in a local skill,
- compact runtime templates,
- critique checklists,
- archetype-specific reference files.

Excluded:

- Tailwind component implementation,
- code generation for real screens,
- automatic design rendering.

## Core Decision

Create a local skill named `governed-ui-design` under `.agents/skills/` and back it with compact reference files.

This skill will act as a compiler from broad doctrine to screen-specific prompt instructions.

## Why The Previous Prompt Failed

The large playbook correctly defines quality, but it mixes four roles in one document:

1. doctrine,
2. pattern library,
3. prompt syntax,
4. review checklist.

That makes it strong as a charter and weak as an execution protocol. During generation, the model tends to retain the most salient visual and structural ideas, but it may skip a full constraint pass. This leads to "almost right" screens such as:

- a supporting region that becomes a second hero,
- a representative view that behaves like decorative chrome,
- header CTA competition with hero CTA,
- card-based support structures that silently carry primary meaning.

## Proposed System

### 1. Skill workflow

The skill must force this order:

1. classify the screen type,
2. define the primary question,
3. choose density and navigation model,
4. assign region roles,
5. decide whether a side panel is allowed,
6. select the closest archetype,
7. fill a runtime screen spec,
8. build the output prompt,
9. run a critique gate,
10. revise if the gate fails.

### 2. Runtime artifacts

The skill references these documents:

- `references/runtime-screen-template.md`
- `references/critique-checklist.md`
- `references/archetypes/marketing-homepage.md`
- `references/archetypes/crm-list.md`
- `references/archetypes/detail-page.md`
- `references/archetypes/ai-workspace.md`

### 3. Output contract

When the skill is used for prompt generation or design guidance, the model should produce these internal artifacts before the final answer:

- screen classification,
- role map,
- forbidden patterns,
- acceptance checks,
- final runtime prompt or critique.

These can be summarized in the response instead of printed in full, but the workflow must exist.

## Information Architecture

### Skill package

`.agents/skills/governed-ui-design/`

Contains:

- `SKILL.md`
- `agents/openai.yaml`
- `references/runtime-screen-template.md`
- `references/critique-checklist.md`
- `references/archetypes/*.md`

### Responsibilities

- `SKILL.md`: runtime workflow and trigger guidance.
- `runtime-screen-template.md`: compact fill-in form for one screen.
- `critique-checklist.md`: gate used after prompt or layout generation.
- archetype files: rules that differ by screen family.

## Design Principles

The new system should be:

- short enough to load repeatedly,
- strict enough to prevent soft violations,
- modular enough to extend with more archetypes,
- readable enough to edit without refactoring a giant doctrine file.

## Risks

### Risk 1: Skill becomes another giant doctrine

Mitigation:

- keep `SKILL.md` procedural,
- move details into references,
- keep archetypes separate.

### Risk 2: Too much rigidity

Mitigation:

- allow expressive visual direction after topology, roles, and budgets are settled,
- keep critique focused on hierarchy and task-fit, not aesthetics alone.

### Risk 3: Overlap between archetypes

Mitigation:

- tell the skill to choose the nearest fit,
- fall back to the runtime template when a screen is hybrid,
- forbid mixing incompatible topology rules without explicit justification.

## Success Criteria

The system is successful if it reduces these failure modes:

- second-hero layouts,
- decorative right rails with hidden primary meaning,
- vague navigation labels,
- wrong content pattern for the task,
- card soup in data workflows,
- CTA competition above the fold.

It is also successful if a future design request can be handled from the new skill without needing to reread the full universal playbook.

## Output Of This Design Pass

This pass should produce:

1. the spec document,
2. the implementation plan,
3. the `governed-ui-design` local skill package.
