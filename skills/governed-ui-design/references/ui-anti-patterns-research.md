# UI Anti-Patterns Research

This file is the index for the anti-pattern set.

Load the specific file that matches the current failure mode instead of relying only on one long note.

## Cross-System Baseline

Use these principles before applying any screen-specific anti-pattern file:

- Hierarchy is about ranking importance, not adding decoration.
- One screen should expose one primary question and one clearly primary next step in first read.
- Supporting content may validate, orient, or assist, but should not become an equal destination.
- Secondary information should be deferred through placement, layering, or progressive disclosure.
- Focus order, reading order, and visual order should agree.
- Elevation, shadows, glow, color contrast, and motion should clarify hierarchy, not fabricate it.

These principles generalize across Apple HIG, Material Design, Microsoft Fluent/Windows, NN/g visual design guidance, and Baymard usability research.

## Shape And Radius Baseline

Current design systems generally treat border radius as a tokenized shape scale, not as an arbitrary per-card flourish.

- Tailwind exposes a practical default scale from `rounded-sm` through `rounded-4xl`.
- Material Web exposes shape tokens and defaults common system corners to small values like `4px`, `6px`, and `8px`.
- Public-sector and enterprise systems often keep standard cards, inputs, and buttons around `4px` or `8px`.

Implication for governed UI work:

- prefer moderate radii for ordinary surfaces,
- use larger radii only when the component is physically larger or the intended tone is intentionally soft,
- judge radius as part of hierarchy and product tone, not as a cosmetic detail.

## Anti-Pattern Modules

- Hierarchy and massing: `anti-patterns/hierarchy-and-massing.md`
- Navigation and labels: `anti-patterns/navigation-and-labels.md`
- Marketing homepage failures: `anti-patterns/marketing-homepage-failures.md`
- Data and pattern fit: `anti-patterns/data-and-pattern-fit.md`
- Forms and recovery: `anti-patterns/forms-and-recovery.md`
- Accessibility and interaction: `anti-patterns/accessibility-and-interaction.md`
- Style failures: `anti-patterns/style-failures.md`

## Selection Rule

- If the failure is about multiple focal regions, load hierarchy and massing.
- If the failure is about header, menus, labels, or utility confusion, load navigation and labels.
- If the failure is about a landing page first screen, load marketing homepage failures.
- If the failure is about cards versus tables/lists/details, load data and pattern fit.
- If the failure is about validation, empty states, or error recovery, load forms and recovery.
- If the failure is about focus, targets, overlays, or hover-only behavior, load accessibility and interaction.
- If the failure is about premium visuals hiding weak structure, load style failures.

## Sources

- Baymard, Homepage & Navigation UX Best Practices 2025: https://baymard.com/blog/ecommerce-navigation-best-practice
- Baymard, hit areas in visual elements: https://baymard.com/blog/hit-areas-in-visual-elements
- Baymard, unclear filters: https://baymard.com/blog/explain-industry-specific-filters
- Baymard, filters for displayed list info: https://baymard.com/blog/have-filters-for-list-item-info
- GOV.UK, error summary: https://design-system.service.gov.uk/components/error-summary/
- GOV.UK, recover from validation errors: https://design-system.service.gov.uk/patterns/validation/
- W3C, Focus Appearance: https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance.html
- W3C, Focus Not Obscured (Minimum): https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum
- W3C, Target Size (Minimum): https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum
- Apple HIG, layout: https://developer.apple.com/design/human-interface-guidelines/layout
- Material Design, accessibility and hierarchy: https://m1.material.io/usability/accessibility.html
- Material Web, shape tokens: https://material-web.dev/theming/shape/
- Microsoft Learn, layering and elevation in Windows: https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/layering
- NN/g, visual design principles: https://www.nngroup.com/articles/principles-visual-design/
- Tailwind CSS, border-radius utilities: https://tailwindcss.com/docs/border-radius
- Tailwind CSS, theme variables: https://tailwindcss.com/docs/customizing-spacing/
