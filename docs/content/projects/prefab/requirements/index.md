---
title: Requirements
sidebar_label: Requirements
---

# Requirements for Prefab

This section collects requirement-level BRD pages for the Prefab project.
Each requirement should live in its own file under this folder and follow the
template below.

As you define requirements, create new files under this folder with names like:

- `cart-checkout.md`
- `catalog-management.md`
- `payments-integration.md`

and update this page with links to them.

---

## Requirement template (example)

```markdown
---
title: REQ-PREFAB-<ID> - <Short requirement title>

req_id: REQ-PREFAB-<ID>
project: prefab
area: <area>            # e.g. catalog, checkout, payments
type: functional        # or non-functional

lifecycle: draft        # draft | accepted | retired
tt_task_id: ""          # TrackingTime task id when created
---

## Description

Short narrative of the requirement in business terms.
Who benefits, and what problem this solves.

## Features / Components

- Bullet list of key behaviours or sub-parts.
- Reference UI screens, APIs, background jobs, etc.

## Dependencies

- Other requirements or systems this depends on.
- Links to related BRDs, issues, or external docs.

## Acceptance criteria

- [ ] Clear, testable condition #1
- [ ] Clear, testable condition #2

## Test considerations

- Important edge cases and risk areas.
- Notes for regression testing.

## Notes and references

- Links to designs, diagrams, or external docs.
```
