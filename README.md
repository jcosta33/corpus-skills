# Corpus skills

Use Corpus to write durable Markdown artifacts for engineering work. Each skill writes one
artifact outside the repository. Invoke it explicitly when the work calls for it.

## Install

Install the catalog globally or pick one skill.

```sh
npx skills add jcosta33/corpus-skills -g
npx skills add jcosta33/corpus-skills --skill corpus-spec -g
```

## Catalog

Choose a [Corpus author](skills/README.md) by the question you need to answer.

| Skill | Question |
| --- | --- |
| [corpus-spec](skills/corpus-spec/SKILL.md) | What must the change do and how can we verify it? |
| [corpus-audit](skills/corpus-audit/SKILL.md) | What exists today and what evidence supports that account? |
| [corpus-research](skills/corpus-research/SKILL.md) | What evidence would settle a decision? |
| [corpus-campaign](skills/corpus-campaign/SKILL.md) | What outcome must survive several pull requests and sessions? |

## Use the least structure that pays

A trivial fix needs no file. Paperwork is not progress:

```text
Fix: expired refresh tokens must redirect to /login, not 500.
Verify with: pnpm test:run auth-refresh-expired-token
```

Implement it, run the command, and preserve the output. Close it through direct non-implementer
review of the final diff and output in the project's native PR, CI, or conversation surface. No
artifact needed.

When intent needs a structured working contract, `corpus-spec` writes a spec with observable
requirements:

```markdown
### AC-001 - CSV export honors the selected date range
- When: a user exports a filtered report
- Then: the export endpoint MUST filter rows to the selected date range before generating the CSV
- Verify with: `pnpm test:run export-date-range-filter`
```

Artifacts live outside the repository but on its volume, at
`<root>/.agents/artifacts/<workspace>/<ID>.md`, and move by absolute path. See [where artifacts live](docs/method.md#where-artifacts-live).

## Method

Every change states intent, receives review, and decides what it taught. Extra structure must pay
for itself, and you invoke it by name, usually after work failed for lack of it. The skills never
start themselves:

- a spec when one precise sentence cannot govern the work, staged when structural work must
  preserve behavior;
- an audit when present behavior, ownership, or risk needs evidence;
- research when a decision needs evidence it does not yet have;
- a campaign when one durable goal spans several pull requests.

Corpus does not replace native plan mode, project guidance, issue trackers, PRs, CI, tests, or human
acceptance. Skills install globally; repository commands, architecture, and policy stay in the
repository that owns them.

Start with [the method](docs/method.md). Exact shapes live in [formats](docs/formats.md) and terms in
the [glossary](docs/glossary.md). Decision history lives in the [ADR ledger](docs/adrs/README.md).

## Verify

Run `sh scripts/lint-all.sh` to check the decision history and artifact skills.

## Related catalogs

Each catalog works independently.

| Catalog | Use | Install |
| --- | --- | --- |
| [motif-skills](https://github.com/jcosta33/motif-skills) | Short conversational tasks such as judging a proposal or reporting progress. | `npx skills add jcosta33/motif-skills -g` |
| [arrangement-skills](https://github.com/jcosta33/arrangement-skills) | Repeatable procedures for design, review and coordinating agents. | `npx skills add jcosta33/arrangement-skills -g` |
