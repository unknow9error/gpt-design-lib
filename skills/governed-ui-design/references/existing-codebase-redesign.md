# Existing Codebase Redesign

Use this file when the task is not abstract design guidance but an actual redesign inside a frontend codebase.

The goal is to keep the agent from jumping from "I found the files" to "I already know the layout solution."

## State Machine

Work in this order:

1. inspect,
2. classify,
3. diagnose,
4. govern,
5. implement,
6. verify,
7. render-review,
8. internet-validate.

Do not skip forward unless the current phase is materially complete.

## Phase Contract

### 1. Inspect

Collect implementation context:

- main entry files,
- screen component files,
- style files,
- metadata files,
- obvious asset or content sources,
- build/test command.

Allowed statements:

- what files are being read,
- what part of the UI appears to render where,
- whether text, styling, or metadata issues also exist.

Forbidden statements:

- naming the final topology,
- describing a preferred layout recipe,
- announcing structural edits before the violations are identified.

### 2. Classify

Determine:

- product type,
- screen type,
- primary user,
- primary question,
- primary action,
- nearest archetype.

Allowed statements:

- what screen family this is,
- what the screen must answer first,
- what archetype and anti-pattern module will guide the redesign.

Forbidden statements:

- locking a side panel, right rail, card grid, split hero, or similar pattern before the topology decision.

### 3. Diagnose

Identify the current violations in the implementation:

- competing focal regions,
- unclear reading path,
- role confusion,
- wrong content pattern,
- support content carrying required meaning,
- density mismatch,
- stale metadata or broken content encoding.

Allowed statements:

- what is structurally wrong right now,
- which regions or files carry the problem,
- which issues are structural versus cleanup.

Forbidden statements:

- mixing diagnosis with a preselected solution,
- describing the future layout as already decided.

### 4. Govern

Fix the decision model before editing:

- choose or reject the current topology,
- decide whether a side panel is allowed,
- decide what must remain above the fold,
- decide what must be weakened, simplified, or moved,
- define the edit order.

Required output of this phase:

- one dominant focal region,
- allowed supporting role,
- forbidden supporting behavior,
- first-screen reading path,
- code edit order.

If these are not clear, do not start structural edits.

### 5. Implement

Edit code according to the governing decisions.

Separate the work into buckets:

- structural redesign,
- content/text cleanup,
- encoding repair,
- metadata cleanup,
- styling/token cleanup.

Do not present these as one decision. They are different work layers.

### 6. Verify

Run the available build or tests.

If verification fails, report whether the failure is:

- caused by the redesign,
- pre-existing,
- environmental.

### 7. Render-Review

When a local preview, screenshot, or rendered output is available, inspect the actual screen before considering the redesign final.

Review:

- whether the background treatment stays quieter than the content,
- whether the primary heading is uniquely dominant without becoming poster-like excess,
- whether secondary section headings stay clearly below the hero in scale and drama,
- whether dominant shells contain too much unused stage relative to their content,
- whether repeated surfaces are restrained enough in radius, shadow, and texture.

If the rendered result still feels over-amplified, revise the emphasis system instead of inventing a new structure.

### 8. Internet-Validate

Use this phase when the user explicitly wants stronger validation, when accepted practice matters, or when the screen is close enough to final that external challenge is useful.

Preconditions:

- no unresolved hard rejection from the critique checklist,
- screen type and topology are fixed,
- the major internal checks are substantially answered,
- render-review is complete when a preview is available.

Validation goals:

- confirm that the solution does not drift away from current accepted guidance,
- test uncertain decisions against up-to-date official documentation and high-trust UX research,
- catch design moves that felt plausible locally but are weak in broader practice.

Source priority:

1. official platform and design-system guidance,
2. accessibility standards when relevant,
3. NN/g and Baymard research,
4. only then supporting secondary material if still needed.

Do not validate against:

- Dribbble,
- Behance,
- random agency blogs,
- gallery sites,
- trend roundups.

If 2 or more high-trust sources materially disagree with the current design, revise and rerun the internal gate.

## Progress Update Contract

Each substantive progress update should be reconstructible from current state, not copied from a canned phrasing.

Prefer this information model:

- evidence gathered,
- decision fixed,
- decision still open,
- next action.

Example shape:

- "I have the current marketing-homepage structure and the main violating regions. I have fixed the screen classification and primary question, but the first-screen topology is still under evaluation. Next I am loading the archetype and hierarchy references before changing code."
- "The structure now holds in code and the build is green. The remaining open check is rendered emphasis: I still need to verify background noise, heading hierarchy, and surface restraint on the actual screen before finalizing."
- "The internal checks are mostly closed and no hard rejections remain. Next I am validating the remaining open decisions against current official guidance and UX research before I call the screen final."

## Forbidden Shortcuts

Do not say things like:

- "I am changing it to hero left and proof right"
- "I am switching to a cleaner split layout"
- "I am moving to a more balanced card structure"

These are recipe statements, not governance statements.

Instead, speak in terms of decisions and constraints:

- reduce competing focal regions,
- validate whether support content is allowed above the fold,
- reassign region roles,
- simplify or relocate support content,
- separate structural edits from cleanup edits.

## Edit Ordering Rule

When both structure and cleanup are needed, prefer this order:

1. structural redesign,
2. content restructuring,
3. styling alignment,
4. metadata cleanup,
5. encoding cleanup,
6. build verification.

If encoding or malformed files block structural editing, fix the blocker first and say so explicitly.
