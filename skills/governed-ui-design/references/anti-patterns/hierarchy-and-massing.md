# Anti-Patterns: Hierarchy And Massing

## Common Failures

- many equal-weight regions above the fold
- second hero
- decorative contrast replacing real hierarchy
- support panel visually outweighing the main screen purpose
- secondary CTA cluster interrupting the primary path
- depth, shadow, glow, or motion used as decoration instead of as hierarchy
- first-screen scan path fighting the intended task order
- background texture or atmosphere layer competing with the content
- secondary section intros accumulating hero-level drama
- repeated surface treatments turning ordinary cards into a visual chorus
- oversized hero or feature shells creating empty stage instead of meaningful mass

## Hard Rules

- one dominant focal region per viewport
- one primary question answered before secondary questions
- one clearly primary path in first read
- secondary regions must stay weaker by area, contrast, and structural complexity
- visual emphasis must reflect true product importance, not compensate for weak structure
- if a secondary region wins 2 of 3 massing checks, reject the layout

## Shared Principles

These rules are not specific to one case or one product style. They generalize across major design systems and UX research:

- place important information and actions where people naturally start scanning,
- keep essential information easy to find and move secondary information elsewhere when needed,
- make focus order follow visual order,
- use layering, elevation, contrast, and spacing to clarify hierarchy,
- avoid ambiguous clusters that look like multiple equal destinations.

## Massing Check

Measure:

- largest region by area
- loudest region by contrast and visual signal
- region with the most subcontainers

Reject if a secondary region wins 2 or more.

## Reading Path Check

Check the first-screen sequence:

1. what users notice first,
2. what they read second,
3. what action or understanding follows,
4. what remains available but secondary.

Reject if the scan path reaches a secondary panel, CTA cluster, or proof block before the main question is answered.

## Emphasis Check

Verify that emphasis is earned by role, not decoration.

- Primary regions may use the strongest contrast, scale, and depth.
- Secondary regions may support, validate, or orient, but should not introduce equal visual urgency.
- If removing shadows, glow, or gradients breaks the hierarchy, the hierarchy was never structurally sound.

## Amplitude Ladder

Calibrate visual energy in descending order:

1. primary focal region,
2. key secondary support,
3. section intros,
4. ordinary surfaces,
5. background and atmosphere.

Reject the design if section intros or background treatments approach the amplitude of the primary focal region, or if repeated ordinary surfaces become louder through radius, shadow, or texture repetition.

Also reject if a dominant shell owes too much of its massing advantage to empty space rather than to the content that users actually need to read.

## Why

Apple emphasizes placing items to convey relative importance and moving secondary information to other parts of the window or additional views. Material says important actions should be placed according to importance and not embedded ambiguously within other content, while focus order should follow visual order. Microsoft Fluent/Windows uses layering and elevation to keep attention on the most important content. NN/g emphasizes scale, hierarchy, contrast, and balance as core ranking mechanisms. Baymard repeatedly shows that ambiguous visual clusters create uncertainty and detours.

## Sources

- https://www.nngroup.com/articles/principles-visual-design/
- https://developer.apple.com/design/human-interface-guidelines/layout
- https://m1.material.io/usability/accessibility.html
- https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/layering
- https://baymard.com/blog/hit-areas-in-visual-elements
