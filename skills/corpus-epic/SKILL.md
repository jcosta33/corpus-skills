---
name: corpus-epic
description: Bundle related specs into an epic.
disable-model-invocation: true
---

# Corpus Epic

An epic is a bundle of related specs. Link the specs in `sources` using relative
paths or tracker URLs. Explain what they achieve together and how to verify it.
Keep each spec’s requirements in that spec.

## Method

Write the document only. Assigning, running, reviewing and merging the work belongs to the project.

1. Read project governance, the related specs, their dependencies, and the live tracker. Lock one
   objective. Leave out unrelated backlog.
2. Write the completion contract as one end state, verified by named evidence, while preserving named
   constraints. A reader must be able to demonstrate it. Keep it under 4,000 characters, so it fits a
   native goal condition. Belief that the work is probably done never meets it.
3. Name one project-native issue, epic, or equivalent ledger. It owns work items, dependencies,
   assignments, pull requests, and status. The document points to it and never copies its mutable
   state.
4. Describe how the specs depend on each other: shared contracts, required order, and overlaps.
5. Record who holds each decision or approval the epic needs, with the project rule that says so.
   Describe existing authority. Never create or grant it.
6. Keep the epic `draft` until every blocking choice is resolved. Humans own intent, material
   decisions, waivers, and acceptance.

## Shape

For a new epic, use the template below. When resuming or revising an existing
document whose `type` is `campaign`, treat it as an epic. Keep its original type,
`CAMPAIGN-` ID, path, ledger, links and sidecars. Continue in place without
creating a duplicate. Keep existing sources even when they predate spec links.
Check both ID prefixes before starting a new document for the same goal.

```yaml
---
type: epic
id: EPIC-{{slug}}
status: draft
ledger: {{project-native-url}}
sources:
  - {{first-spec-path-or-url}}
  - {{related-spec-path-or-url}}
---
```

Write each of these sections exactly once: `## Objective`, `## Completion contract`,
`## Authorities`, and `## Stops` (conditions that need a named human decision). Add `## Dependencies`,
`## Constraints`, `## Non-goals`, or `## Workstreams` only when they carry information. Workstreams
may name stable ledger IDs only. When revising a document that already has `## Operating loop`, keep
that section.

Keep checkboxes, counts, SHAs, assignments, pull-request snapshots, and session diaries out of the
epic. Use `status: ready` only when no blocking choice is open, every source resolves, and every
authority names its owner and governing rule.

## Artifact

Write `<root>/.agents/artifacts/<workspace>/<ID>.md` on the same volume (drive) as the repository,
outside it. Run `df -P` on the repository and on the home directory; the last field is the mount
point. If the two match, `<root>` is the home directory; otherwise `<root>` is the repository's
mount point. Outside a repository, use the working directory in its place. `<workspace>` is the
repository or working-directory basename. Keep sidecars, such as evidence receipts and run notes,
beside it and link them. On a collision or an unwritable directory, ask the human; never overwrite,
and never fall back to the repository, a vendor directory, a temporary path, or another volume.
Write local references relative to the artifact. Return only clickable links with absolute
destinations, and explain
only a blocker, a failed write, incomplete verification, or an irreversible-action confirmation.

## Close

When no downstream step needs the set, ask the human once: Delete, Leave, or Promote into
project-owned records. After Delete, confirm every path is gone; a survivor blocks close.

Whenever you ask the human, check the evidence first. Use a native picker where there is one: up to
five real options, or as many as it allows, recommended first, each with a one-line rationale, and
free text. Silence is not approval.
