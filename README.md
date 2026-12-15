# Corpus skills

Write a Markdown document that another person or session can pick up later.
Start with the question that keeps coming up. Choose the one artifact that answers it.

![For a filtered CSV export, an audit traces current behavior, research compares formats, a spec defines which rows belong and a campaign coordinates API and UI work.](docs/overview.svg)

## Choose an artifact

| What do you need to know? | Try this request |
| --- | --- |
| What happens today? | [`$corpus-audit`](skills/corpus-audit/SKILL.md) Trace the date filter from the report to the export query. Show where it gets lost. |
| What would settle a choice? | [`$corpus-research`](skills/corpus-research/SKILL.md) Compare CSV and XLSX against the tools our customers use. |
| What must hold after the change? | [`$corpus-spec`](skills/corpus-spec/SKILL.md) Define which rows belong in the export and how to test the boundaries. |
| What spans multiple PRs? | [`$corpus-campaign`](skills/corpus-campaign/SKILL.md) Plan the API and UI changes so each can ship safely. |

## Install

Install the catalog globally or pick one skill.

```sh
npx skills add jcosta33/corpus-skills -g
npx skills add jcosta33/corpus-skills --skill corpus-spec -g
```

## When a sentence is enough

> Fix the export button label and verify the new label in the report.

Keep a change like this in the conversation or PR. Record the result and have
someone independent review the final change and evidence. When several people
need to agree on behavior, a spec can give them a testable example.

```markdown
### AC-001 - CSV export honors the selected date range
- When: a user exports a filtered report
- Then: the export endpoint MUST filter rows to the selected date range before generating the CSV
- Verify with: `pnpm test:run export-date-range-filter`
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
