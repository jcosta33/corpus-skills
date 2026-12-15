# Corpus skills

Corpus gives the next person or agent a Markdown document they can work
from. Choose the question that needs a lasting answer. A single artifact
may be enough.

![An audit records how playback works today. Research compares gestures. A spec pins down rewind behavior. A campaign names who ships each part and in what order.](docs/overview.svg)

## Choose an artifact

| What needs to survive the conversation? | Ask for… |
| --- | --- |
| The facts behind a bug report | [`$corpus-audit`](skills/corpus-audit/SKILL.md) Trace what the Back button does today. Cite the code and tests for each case. |
| The reasoning behind a choice | [`$corpus-research`](skills/corpus-research/SKILL.md) Compare a fixed rewind interval with scrubbing. Identify what evidence would change the choice. |
| Agreement on the intended behavior | [`$corpus-spec`](skills/corpus-spec/SKILL.md) Define rewind at the start of a song and give a test for each boundary. |
| A way to resume work across PRs | [`$corpus-campaign`](skills/corpus-campaign/SKILL.md) Map the engine and player changes, who owns each, and how to verify them together. |

## Install

Install the catalog globally or pick one skill.

```sh
npx skills add jcosta33/corpus-skills -g
npx skills add jcosta33/corpus-skills --skill corpus-spec -g
```

## When a sentence is enough

> Correct the spelling of “Rewind” and verify it in the player.

Keep a change like this in the conversation or PR. Record the result and have
someone independent review the final change and evidence. A boundary condition
that multiple implementations must agree on can justify a spec.

```markdown
### AC-001 - Rewind stops at the beginning of the current song
- When a listener rewinds ten seconds from 0:06, playback MUST resume at 0:00
  in the same song.
- Verify by playing the second song in a queue, rewinding at 0:06 and
  checking the song ID, playback position and queue order.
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
