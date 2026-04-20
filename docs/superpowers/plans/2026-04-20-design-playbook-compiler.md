# Design Playbook Compiler Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a local skill that turns the long design playbook into a practical runtime workflow with screen specs, archetypes, and critique gates.

**Architecture:** Create one compact skill package under `.agents/skills/governed-ui-design/`. Keep workflow instructions in `SKILL.md` and move screen-family rules into focused reference files. Also write design-process artifacts into `docs/superpowers/specs/` and `docs/superpowers/plans/`.

**Tech Stack:** Markdown skill files, local Codex skill packaging, repository-local references.

---

### Task 1: Create the design-process artifacts

**Files:**
- Create: `docs/superpowers/specs/2026-04-20-design-playbook-compiler-design.md`
- Create: `docs/superpowers/plans/2026-04-20-design-playbook-compiler.md`

- [ ] **Step 1: Create the spec document**

Write a focused spec that explains why the long doctrine is insufficient as a runtime prompt and defines the new layered system:

- doctrine,
- runtime screen template,
- critique checklist,
- archetype references,
- local skill workflow.

- [ ] **Step 2: Review the spec for ambiguity**

Check that the spec explicitly answers:

- what problem is being solved,
- what files will exist,
- why the old prompt style failed,
- how the new skill enforces sequencing.

- [ ] **Step 3: Create the implementation plan**

Write this plan file with a concrete file map and tasks for the skill package.

### Task 2: Build the local skill shell

**Files:**
- Create: `.agents/skills/governed-ui-design/SKILL.md`
- Create: `.agents/skills/governed-ui-design/agents/openai.yaml`

- [ ] **Step 1: Write the skill frontmatter and trigger description**

The skill must trigger for requests about:

- improving a design prompt,
- following a UI playbook,
- creating a governed interface prompt,
- critiquing a layout against screen-governance rules,
- converting design doctrine into an executable process.

- [ ] **Step 2: Define the runtime workflow**

Document the required sequence:

1. classify screen,
2. define primary question,
3. assign region roles,
4. choose density and navigation,
5. choose or reject side panel,
6. load nearest archetype,
7. fill runtime template,
8. run critique,
9. revise if failed.

- [ ] **Step 3: Add skill metadata**

Create `agents/openai.yaml` with:

- display name,
- short description,
- default prompt.

### Task 3: Add runtime references

**Files:**
- Create: `.agents/skills/governed-ui-design/references/runtime-screen-template.md`
- Create: `.agents/skills/governed-ui-design/references/critique-checklist.md`

- [ ] **Step 1: Write the runtime screen template**

The template must force the model to declare:

- product type,
- screen type,
- primary user,
- primary question,
- primary action,
- secondary actions,
- content type,
- density,
- navigation model,
- region role map,
- representative content requirement,
- forbidden patterns,
- acceptance checks.

- [ ] **Step 2: Write the critique checklist**

Include universal checks for:

- dominant focal region,
- role separation,
- supporting-region dependency,
- CTA competition,
- right-rail misuse,
- representative content quality,
- pattern fit,
- density fit.

### Task 4: Add archetype references

**Files:**
- Create: `.agents/skills/governed-ui-design/references/archetypes/marketing-homepage.md`
- Create: `.agents/skills/governed-ui-design/references/archetypes/crm-list.md`
- Create: `.agents/skills/governed-ui-design/references/archetypes/detail-page.md`
- Create: `.agents/skills/governed-ui-design/references/archetypes/ai-workspace.md`

- [ ] **Step 1: Write the marketing homepage archetype**

Define:

- first-screen contract,
- hero responsibilities,
- CTA hierarchy,
- representative content rules,
- right-rail gating.

- [ ] **Step 2: Write the CRM list archetype**

Define:

- compact density default,
- sidebar shell preference,
- search/filter/view structure,
- table-first policy,
- bulk-action visibility.

- [ ] **Step 3: Write the detail page archetype**

Define:

- title/status/action cluster,
- overview summary,
- tabs vs sections,
- activity as secondary content.

- [ ] **Step 4: Write the AI workspace archetype**

Define:

- output dominance,
- visible system status,
- inspectable references,
- secondary settings and context panels.

### Task 5: Validate the package structure

**Files:**
- Verify: `.agents/skills/governed-ui-design/`

- [ ] **Step 1: Check that all required files exist**

Verify the package contains:

- `SKILL.md`
- `agents/openai.yaml`
- `references/runtime-screen-template.md`
- `references/critique-checklist.md`
- all four archetype files

- [ ] **Step 2: Review for duplication and bloat**

Confirm:

- `SKILL.md` stays procedural,
- details live in references,
- no giant copy-paste of the original playbook exists.

- [ ] **Step 3: Summarize usage**

Prepare a short explanation for the user describing:

- what was created,
- where it lives,
- how it improves prompt quality.
