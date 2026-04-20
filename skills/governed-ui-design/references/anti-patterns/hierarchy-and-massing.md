# Anti-Patterns: Hierarchy And Massing

## Common Failures

- many equal-weight regions above the fold
- second hero
- decorative contrast replacing real hierarchy
- support panel visually outweighing the main screen purpose

## Hard Rules

- one dominant focal region per viewport
- secondary regions must stay weaker by area, contrast, and structural complexity
- if a secondary region wins 2 of 3 massing checks, reject the layout

## Massing Check

Measure:

- largest region by area
- loudest region by contrast and visual signal
- region with the most subcontainers

Reject if a secondary region wins 2 or more.

## Why

NN/g visual-design guidance emphasizes scale, hierarchy, contrast, and balance as core ranking mechanisms. Apple layout guidance reinforces top and leading importance plus scan-friendly alignment.

## Sources

- https://www.nngroup.com/articles/principles-visual-design/
- https://developer.apple.com/design/human-interface-guidelines/layout
