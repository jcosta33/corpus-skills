# Corpus skills

Corpus gives the next person or agent a Markdown document they can work
from. The skills only write documentation. Choose the question that needs a
lasting answer. A single artifact may be enough.

![An audit identifies which alerts fire. Research weighs muting options. A spec defines behavior. An epic bundles related specs.](docs/overview.svg)

## Choose an artifact

| What needs to survive the conversation? | Ask for… |
| --- | --- |
| The facts behind a bug report | [`/corpus-audit`](skills/corpus-audit/SKILL.md) Trace which alerts a reply sends. Cite the code and tests for each case. |
| The reasoning behind a choice | [`/corpus-research`](skills/corpus-research/SKILL.md) Compare temporary and indefinite muting. Identify what evidence would change the choice. |
| Agreement on intended behavior | [`/corpus-spec`](skills/corpus-spec/SKILL.md) Define which alerts a muted thread can send and how to verify each case. |
| A bundle of related specs | [`/corpus-epic`](skills/corpus-epic/SKILL.md) Group the mute control and alert filter specs into a Notifications epic. |

New epics use `EPIC-` IDs. Use `/corpus-epic` to continue an existing
`CAMPAIGN-` document in place. Its ID, path and links stay valid.

## Install

Install the catalog globally or pick one skill.

```sh
npx skills add jcosta33/corpus-skills -g
npx skills add jcosta33/corpus-skills --skill corpus-spec -g
```

Run `npx skills update -g` later to get new versions. The skills never start
themselves in Claude Code or Codex. Call one by name, such as `/corpus-spec` in Claude Code or
`$corpus-spec` in Codex. Other clients may
[behave differently](docs/method.md#invocation).

## When a sentence is enough

> Correct the spelling of “Mute” in the thread menu and verify the label.

Keep a change like this in the conversation or PR. Record the result and have
someone else independently review the final change and evidence. A boundary condition
that multiple implementations must agree on can justify a spec.

## What a requirement looks like

A spec pairs each requirement with a way to check it.

```markdown
### AC-001 - Muting silences ordinary replies for one member
- When: a third account replies in a thread that one of two subscribers muted
- Then: the thread MUST stay visible to both, and only the other subscriber gets an alert
- Verify with: post that reply and compare both subscribers' threads and alerts
```

## How Corpus fits

Invoke a [Corpus author](skills/README.md) by name. Each writes one artifact.
The artifact guides the work. Your project still owns the commands, tests, issue
tracker, review and delivery rules.

Artifacts live outside the repository but on its volume, at
`<root>/.agents/artifacts/<workspace>/<ID>.md`, and move by absolute path. See [where artifacts live](docs/method.md#where-artifacts-live).

[Method](docs/method.md) · [Artifact formats](docs/formats.md) · [Glossary](docs/glossary.md) · [Decision history](docs/adrs/README.md)

## Verify

Run `sh scripts/lint-all.sh` to check the decision history and artifact skills.

## Related projects

Each project works independently.

| Project | Use | Install |
| --- | --- | --- |
| [jam-skills](https://github.com/jcosta33/jam-skills) | Short conversational tasks such as judging a proposal or reporting progress. | `npx skills add jcosta33/jam-skills -g` |
| [composition-skills](https://github.com/jcosta33/composition-skills) | Repeatable procedures for design, review and coordinating agents. | `npx skills add jcosta33/composition-skills -g` |
| [tracks-cli](https://github.com/jcosta33/tracks-cli) | A CLI that takes a change from an isolated Git worktree through review to merge. | [Build from source](https://github.com/jcosta33/tracks-cli#build-and-set-up) |
