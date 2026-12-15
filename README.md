# Corpus skills

Corpus gives the next person or agent a Markdown document they can work
from. Choose the question that needs a lasting answer. A single artifact
may be enough.

![An audit identifies which alerts fire. Research weighs muting options. A spec defines behavior. An epic maps the work across PRs.](docs/overview.svg)

## Choose an artifact

| What needs to survive the conversation? | Ask for… |
| --- | --- |
| The facts behind a bug report | [`/corpus-audit`](skills/corpus-audit/SKILL.md) Trace which alerts a reply sends. Cite the code and tests for each case. |
| The reasoning behind a choice | [`/corpus-research`](skills/corpus-research/SKILL.md) Compare temporary and indefinite muting. Identify what evidence would change the choice. |
| Agreement on intended behavior | [`/corpus-spec`](skills/corpus-spec/SKILL.md) Define which alerts a muted thread can send and how to verify each case. |
| A way to resume work across PRs | [`/corpus-epic`](skills/corpus-epic/SKILL.md) Map the mute control and alert filter, who owns each and how to verify them together. |

New epics use `EPIC-` IDs. Use `/corpus-epic` to continue an existing
`CAMPAIGN-` document in place. Its ID, path and links stay valid.

## Install

Install the catalog globally or pick one skill.

```sh
npx skills add jcosta33/corpus-skills -g
npx skills add jcosta33/corpus-skills --skill corpus-spec -g
```

## When a sentence is enough

> Correct the spelling of “Mute” in the thread menu and verify the label.

Keep a change like this in the conversation or PR. Record the result and have
someone independent review the final change and evidence. A boundary condition
that multiple implementations must agree on can justify a spec.

```markdown
### AC-001 - Muting a thread silences ordinary replies for one member
- When one member mutes a thread, an ordinary reply MUST leave the thread
  visible without alerting that member.
- Verify with two subscribers. Mute the thread for one of them, post a reply
  from a third account and check that only the unmuted subscriber gets an alert.
```

Artifacts live outside the repository but on its volume, at
`<root>/.agents/artifacts/<workspace>/<ID>.md`, and move by absolute path. See [where artifacts live](docs/method.md#where-artifacts-live).

## How Corpus fits

Invoke a [Corpus author](skills/README.md) by name. Each writes one artifact.
The artifact guides the work. Your project still owns the commands, tests, issue
tracker, review and delivery rules.

[Method](docs/method.md) · [Artifact formats](docs/formats.md) · [Glossary](docs/glossary.md) · [Decision history](docs/adrs/README.md)

## Verify

Run `sh scripts/lint-all.sh` to check the decision history and artifact skills.

## Related catalogs

Each catalog works independently.

| Catalog | Use | Install |
| --- | --- | --- |
| [jam-skills](https://github.com/jcosta33/jam-skills) | Short conversational tasks such as judging a proposal or reporting progress. | `npx skills add jcosta33/jam-skills -g` |
| [composition-skills](https://github.com/jcosta33/composition-skills) | Repeatable procedures for design, review and coordinating agents. | `npx skills add jcosta33/composition-skills -g` |
