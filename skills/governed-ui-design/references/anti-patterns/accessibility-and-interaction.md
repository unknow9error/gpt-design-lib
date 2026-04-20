# Anti-Patterns: Accessibility And Interaction

## Common Failures

- weak focus indication
- sticky UI that obscures focused controls
- tiny icon-only targets with no safe hit area
- hover-only explanatory content

## Hard Rules

- use a strong visible focus indicator
- ensure overlays, banners, and sticky bars do not hide focus
- targets must meet size or spacing expectations
- information shown on hover must not be hover-only

## Why

WCAG 2.2 guidance on focus appearance, focus not obscured, and target size makes these failures especially costly and recurrent.

## Sources

- https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance.html
- https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum
- https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum
