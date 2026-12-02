# Evidence ledger and working files

The ledger keeps findings small, checkable and reusable. Agents return ledger lines, not prose summaries of pages. The report is built from the ledgers, so nothing in it lacks a source.

## Ledger line

```
[fact|estimate|inference] claim | source URL | source date | source type | target: on|off | confidence H/M/L
```

- **fact**: stated by the source. **estimate**: someone else's projection or model. **inference**: yours; add `derived from: ...` with the arithmetic or reasoning.
- **source type**: fetched, snippet, third-party, vendor-sponsored, paywalled.
- **target**: `on` if the evidence is about the brief's country, segment and buyer; `off` (with what it is about instead) if not.
- **confidence**: H only for a fetched, independent, recent source on target. Snippets and vendor-sponsored sources are at most M.
- Sources more than two years old: add `(old)` after the date.
- Conflicting sources: one line each, next to each other, never averaged.

Examples:

```
[fact] 38% of surveyed clinic managers say no-shows are their top revenue leak (n=240, online survey) | https://example.org/report | 2025-09 | vendor-sponsored | target: on | M
[inference] ~9,000 independent dental clinics in the UK with 3+ chairs; derived from: 12k registered practices (source above) x 75% independent | - | 2026-12 | - | target: on | L
[fact] Cheapest paid tier $39/mo billed annually ($49 monthly) | https://example.com/pricing | 2026-12 | fetched | target: on | H
```

## Hypothesis status

Each hypothesis in `brief.md` carries one status, updated after every module:

| Status | Meaning |
|---|---|
| untested | No module has looked yet |
| supported | On-target evidence of medium or high confidence points this way, and nothing comparable points against |
| contradicted | On-target evidence points against it |
| unclear | Evidence is thin, off-target, or conflicting |

Add one line under each: the ledger lines that moved it. "Unclear" is a normal outcome. It becomes an interview question.

## Working files

```
research/<topic-slug>/
  brief.md            the brief and the live hypothesis statuses
  ledger-<module>.md  one per module: ledger lines, the module table, gaps as questions
  report.md           the deliverable
```

- Save each ledger as soon as its module is verified. If a session ends, the next one resumes from these files.
- The synthesis reads `brief.md` and the ledgers, not earlier chat prose.
- Ledgers and the brief are working notes. `report.md` is what the user reads.
