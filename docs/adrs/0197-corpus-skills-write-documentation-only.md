---
type: adr
id: adr-0197
status: accepted
created: 2026-12-21
---

# ADR-0197 - Corpus skills write documentation only

## Context

`corpus-epic` also told agents how to dispatch, review and merge the work an epic
describes. Skills that coordinate agents already cover that, and the two sets of
rules could disagree. The method also told reviewers to publish stance findings on
the pull request, which conflicts with the review cycle in Revolver. The author
packages carried no license file.

## Decision

Corpus skills write documentation only. `corpus-epic` describes the objective, the
completion contract, who holds each authority, dependencies and stops. It no longer
carries an operating loop, dispatch rules or merge rules. This updates the epic
structure kept by [ADR-0196](./0196-epic-artifacts.md) and
[ADR-0189](./0189-four-artifact-authors.md).

Stance findings return to the implementation owner. The project's own review stays
separate. An orchestrator writes no code.

Each package ships a byte-identical copy of the root license. The skill gate checks it.

## Consequences

Existing epics and campaigns keep their `## Operating loop` section and stay valid.
Running an epic is the project's concern, with whatever coordination it uses.
