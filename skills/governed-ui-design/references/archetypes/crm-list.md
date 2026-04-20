# Archetype: CRM List

## Use When

Use for CRM, ERP, admin, and internal data workflows where users scan, segment, compare, and act on many records.

## Default Topology

1. app shell with persistent orientation
2. page header
3. search and common filters
4. saved views or segments when justified
5. primary table or dense list
6. optional inspector

## Mandatory Rules

- Default to compact density unless there is a strong reason not to.
- Prefer a sidebar shell over top navigation when the IA is broad.
- The primary data region must be a table when column comparison matters.
- Bulk actions appear only after selection exists.
- Filters stay close to the data.

## Inspector Policy

The inspector is allowed only as secondary context.

If users need it constantly to understand the page, the layout likely needs a full detail route instead.

## Common Failure Modes

- card soup instead of a table,
- hidden status fields,
- permanent bulk-action bars,
- too many filters in the first row,
- relaxed landing-page spacing in a data tool.
