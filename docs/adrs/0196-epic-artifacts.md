---
type: adr
id: adr-0196
status: accepted
created: 2026-12-15
---

# ADR-0196 - Epic artifacts

## Context

The owner chose “epic” for an outcome that spans multiple pull requests.
Existing documents already have stable paths, ledger references and sidecars.

## Decision

Use `corpus-epic` for this work. New documents have type `epic` and IDs beginning
with `EPIC-`. This updates the writer name, type and prefix in
[ADR-0189](./0189-four-artifact-authors.md). The document structure stays the same.

## Consequences

Use the new writer to resume existing campaign documents in place. Preserve
their original type, ID, path and links. Check for an existing document for
the same goal before creating a new one. See [formats](../formats.md#epic).
