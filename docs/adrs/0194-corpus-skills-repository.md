---
type: adr
id: adr-0194
status: accepted
created: 2026-12-14
---

# ADR-0194 - Distribute Corpus through corpus-skills

## Context

The conversational and workflow catalogs now ship separately. The owner chose a
consistent repository name for the catalog of artifact authors.

## Decision

Keep Corpus as the method name and distribute it from `jcosta33/corpus-skills`.
This updates the repository and installation decisions in [ADR-0188](0188-corpus-name.md).
Universal workflows ship from `jcosta33/workflow-skills` and conversational operations
from `jcosta33/atomic-skills`.

## Consequences

Use the new source for installs and updates. Existing skill IDs, artifact formats,
placement rules and historical decisions remain intact.
