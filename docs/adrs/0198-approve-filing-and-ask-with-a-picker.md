---
type: adr
id: adr-0198
status: accepted
created: 2026-12-22
---

# ADR-0198 - Approve filing and ask with a picker

## Context

`corpus-spec` filed the spec in the project's tracker without asking, which publishes it.
The authors also asked the human questions without a common form.

## Decision

The human approves filing a spec, or has already asked for it to be filed. This updates
[ADR-0190](./0190-tracker-first-and-shorter-authors.md). The filed issue is still the spec.

An author checks the evidence before asking. It asks through a native picker where there is
one, with up to five real options, or as many as the picker allows, a recommendation and a
rationale for each.

## Consequences

Filing takes one more step when the human did not ask for it up front.
