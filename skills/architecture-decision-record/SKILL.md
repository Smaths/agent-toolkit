---
name: architecture-decision-record
description: Create, update, or supersede an architecture decision record (ADR) when asked to document a technical choice and why the project made or proposed it.
---

# Architecture decision record

Read the project's contribution guidance, decision log or ADR index, and nearby records. Follow its location, template, status vocabulary, numbering, and index conventions. Check for an existing record on the same choice before allocating an ID. Without a convention, append to `docs/decisions.md`, starting at ADR-001 or taking one above the highest existing number. Keep existing IDs and gaps.

Use the request and cited project evidence to distinguish what was decided from what was proposed. Record acceptance, decision dates, and reasons only when supported. An implementation alone does not establish approval or rationale. Mark missing facts as unknown and leave unresolved questions open. If the discussion contains only a question, keep it as a question; create a proposal when an option has actually been proposed.

Update a draft in place as details emerge. When a later decision replaces an accepted one, create a new record referencing the earlier ID. Preserve the earlier decision and reasoning, adding a supersession link or status according to project practice.

## Default entry

Copy the Markdown below for each distinct choice. Replace the prompts with supported details. If an alternative was considered but its reason is missing, say so. If no alternatives are documented, say that instead of supplying hypothetical rejections.

```markdown
## ADR-NNN: Title

**Status:** <supported status, or Unknown>
**Date:** <decision date in YYYY-MM-DD, or Unknown>

### Context

<What problem or constraint called for a choice?>

### Decision

<What was chosen or proposed? What remains open?>

### Alternatives considered

- <Option considered> — <reason it was set aside or remains open>.

### Consequences and trade-offs

<What improves, what costs or risks follow, and which outcomes are still uncertain?>
```
