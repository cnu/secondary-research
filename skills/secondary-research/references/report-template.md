# Report template

Use this skeleton. Keep it scannable: tables for comparisons, short bullets, links inline. When the user keeps a notes vault, add its frontmatter and a short summary at the top for future readers, link people and projects, and register the note in the index.

```
# <Idea> - Market validation and pre-mortem (<geographies>)

## Summary for a future reader
2-3 sentences: what was researched, when, how reliable it is, where related notes live.

## Bottom line
- Verdict (one line, with confidence) and the biggest risk.
- What the evidence supports most strongly / least.
- Recommended next step.

## Hypothesis scorecard
Table: # | hypothesis | status (supported / contradicted / unclear) | evidence that moved it | confidence.

## 1. Urgent with budget, or nice-to-have?
Table: evidence | finding | reliability (sponsor, n, date).
Per segment and country: verdict + confidence. State "no data" explicitly.

Market size, if the sizing module ran: the bottom-up range per country with its weakest input, and any
analyst figures as a labelled spread.

## 2. What would prove or disprove demand
Table: test | proves | disproves. Mark thresholds "heuristic".
Include the kill criterion the user can apply after the first batch of calls.

## 3. Tailwinds and headwinds (3-5 years)
Two lists with source links, dates, confidence, and "so what".
Net table: country x input/data source.

## 4. How people solve it today
Observed workarounds with sources; direct and indirect competitors with price and type.

## 5. Where incumbents fail and what blocks switching
Surface gripes vs high-frequency problems (ranked). Switching costs. What a rival would say.

## 6. Pricing anchors and resistance
Price table (basis: fetched / snippet / third-party). Pricing structures seen.
Recommended anchors per tier and region with confidence.
Reasons customers resist paying. Churn benchmarks with arithmetic.

## 7. Pre-mortem
Assume it failed within 12 months. Unit-economics sketch in two lines (assumptions labelled).
Table: # | failure reason | category | first data to check (including local datasets that can test it).
Cross-cutting early-warning thresholds.

## 8. Interview guide
Who to talk to (buyers, competitors' customers, people who see many buyers), the three-phase guide, the kill
criterion, and the five most valuable open questions. See interviews.md.

## 9. Caveats and gaps
Not verified, blocked, conflicting. Corrections to earlier assumptions. Legal items are summaries, not advice.
```

## Pre-mortem rules

- Five reasons, each in a different failure category where possible: acquisition or distribution, buyer or budget, substitution, retention, unit economics or quality or legal.
- Each "first data to check" must be something obtainable in an afternoon (a keyword pull, a competitor's pricing page, a test against the free substitute, a calculation on data the user already owns).
- Prefer checks the user's own data can answer (for example, an existing dataset of events to measure how often there is anything worth alerting about).
- Show the unit-economics arithmetic: lifetime value is roughly ARPA x gross margin / monthly churn; maximum affordable acquisition cost follows from it.

## Verdict wording

| Evidence state | Wording |
|---|---|
| Strong independent data both ways | "Urgent with budget" or "nice-to-have", with the data |
| Data only from sponsors or at a different price tier | "Mixed, leaning X, low confidence" |
| No data for a country or segment | "No evidence; default to unproven" |
