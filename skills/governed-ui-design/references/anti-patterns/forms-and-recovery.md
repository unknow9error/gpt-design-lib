# Anti-Patterns: Forms And Recovery

## Common Failures

- no next step in empty or error states
- brittle validation for harmless formatting
- errors shown only inline or only in a top summary
- disabled submit with no clear explanation

## Hard Rules

- empty and error states must explain cause and next step
- prefer tolerant parsing for harmless punctuation and spacing
- use inline errors and summary-level recovery where needed
- do not rely on silence or disabled affordances to teach the user

## Why

GOV.UK emphasizes concise error summaries, recoverability, and forgiving handling of accidental formatting.

## Sources

- https://design-system.service.gov.uk/components/error-summary/
- https://design-system.service.gov.uk/patterns/validation/
