---
type: adr
id: adr-0195
status: accepted
created: 2026-12-15
---

# ADR-0195 - Native invocation controls

## Context

The owner wants explicit invocation and concise skill text. By the time a client
reads a skill body, it has already selected the skill.

## Decision

Keep the [native controls](../../skills/sources.md#invocation-control) for Claude
Code and Codex. Keep explicit invocation and the guidance on when an artifact
helps in the [method](../method.md#invocation). Describe the task briefly in
frontmatter and begin the body with the work.

This updates decisions 2 and 5 of [ADR-0192](./0192-manual-only-invocation.md).
The skill gate checks both controls and rejects redundant invocation instructions.

## Consequences

Clients that ignore both controls may suggest or load skills automatically.
Verify each client's behavior before relying on manual invocation.
