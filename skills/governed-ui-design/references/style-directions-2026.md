# Style Directions 2026

This file captures the useful design-style directions worth allowing, plus the failure modes that appear when style outruns structure.

Use it after topology and role mapping are fixed.

## Core Position

The current useful direction is:

- more expressive than generic SaaS minimalism,
- more material and dimensional than flat utility UI,
- more content-led than decorative,
- more distinctive than AI-template sameness.

That does **not** justify style-first design.

## Direction 1: Expressive But Familiar

### Good use

- strong but readable type hierarchy,
- a visible distinction between controls and content,
- controlled depth, materiality, or translucency,
- motion and highlights that improve orientation.

### Bad use

- glass, blur, and glow that reduce readability,
- decorative materials sitting louder than the content,
- translucent shells that make hierarchy ambiguous.

Apple's 2025 design messaging is useful here: more expressive, but still familiar and more focused on content.

## Direction 2: Editorial Strength

### Good use

- large headline moments with disciplined supporting copy,
- intentional rhythm,
- asymmetric composition with one dominant anchor,
- stronger typography than default UI kits.

### Bad use

- typographic wall with no clear proof or next step,
- giant display type used to hide weak product explanation,
- dramatic asymmetry that creates two equal focal points.

## Direction 3: Operational Clarity

### Good use

- quieter shells,
- dense but scan-friendly layouts,
- inline status, search, filters, and direct actions,
- restrained surfaces and compact spacing where speed matters.

### Bad use

- forcing marketing softness into a CRM or admin flow,
- wrapping dense workflows in oversized cards,
- replacing comparison with vibe.

## Direction 4: Handmade Character

### Good use

- custom composition,
- a clear visual thesis,
- distinct tone without sacrificing clarity,
- evidence that the layout was designed for this product, not copied from a kit.

### Bad use

- novelty for its own sake,
- breaking familiar interaction models,
- arbitrary styling that fights information scent.

## Style Rejection Rules

Reject a proposed style direction if:

- the visual treatment is stronger than the information architecture,
- the style adds noise to focus, target size, or readability,
- the page can be described only by mood words rather than task and role words,
- the same layout would fit any startup with only a palette swap,
- the support region becomes attractive enough to compete with the hero simply because it looks richer.

## Prompt Add-On

When writing a design prompt, add a short style block only after the structural block is complete.

Good style block:

- visual tone:
- material strategy:
- typography strategy:
- depth strategy:
- motion strategy:
- what must stay quieter than the content:

Never start with:

- "make it modern"
- "make it premium"
- "clean SaaS"
- "dark futuristic look"

Those phrases are too weak to govern output.

## Sources

- Apple Newsroom, 2025 design update: https://www.apple.com/newsroom/2025/06/apple-introduces-a-delightful-and-elegant-new-software-design/
- Apple HIG layout: https://developer.apple.com/design/human-interface-guidelines/layout
- NN/g visual design principles: https://www.nngroup.com/articles/principles-visual-design/
- NN/g accessible web design guidelines: https://media.nngroup.com/media/reports/free/Usability_Guidelines_for_Accessible_Web_Design.pdf
