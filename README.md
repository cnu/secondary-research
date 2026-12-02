# Secondary Research

A Claude Code skill for desk research. Give it an idea, a market or a decision. It checks the scope, turns
your riskiest assumptions into hypotheses, researches them from public sources with parallel agents, and
writes one report: a verdict, a hypothesis scorecard, a pre-mortem, and an interview guide for the questions
only customers can answer.

It does not prove demand. Nothing on the public web can. It tells you where your idea is already contradicted,
where the evidence is thin, and who to talk to next.

## Install

As a plugin:

```bash
claude plugin marketplace add cnu/secondary-research
claude plugin install research@secondary-research
```

Or as a plain skill, copied into your skills folder:

```bash
git clone https://github.com/cnu/secondary-research
cp -r secondary-research/skills/secondary-research ~/.claude/skills/
```

## Use

Ask in plain words. The skill triggers on requests like these:

- "Research this idea: a tool that tracks competitors' pricing changes for small SaaS teams, US and UK."
- "Is there demand for bookkeeping software for Indian freelancers?"
- "Do desk research on whether clinics would pay for automated appointment reminders."
- "Pre-mortem this plan before I build it."

As a plugin it is also a command: `/research:secondary-research <idea>`.

What happens:

1. **Scope check.** If the target country, industry, segment or buyer is unclear, it asks once, with choices
   taken from what you gave it, before it searches anything.
2. **Brief.** It writes the decision, 3 to 5 hypotheses (each with its opposite), and what you already know.
   It says how many research agents it will run.
3. **Modules in parallel.** Pick from demand and budget, bottom-up sizing, regulation and trends, workarounds
   and incumbents, pricing, and buying barriers. Three to five is usual.
4. **Verify.** It spot-checks the claims that would change the verdict, checks your own notes about
   competitors against their live pages, and updates each hypothesis to supported, contradicted or unclear.
5. **Report.** Verdict first, then the scorecard, findings, pre-mortem, tests with kill criteria, and an
   interview guide.

Files land in `research/<topic>/` in the folder you started in: `brief.md`, one `ledger-<module>.md` per
module, and `report.md`. If a session ends midway, start again in the same folder and it resumes.

## How it stays honest

- **Every number has a URL and a date.** Missing numbers are written "not found", never guessed.
- **Every claim is labelled** fact, estimate or inference, and every source fetched, snippet, third-party,
  vendor-sponsored or paywalled. Snippets are leads, not facts.
- **Off-target evidence is marked.** A survey of US enterprises does not validate an idea for Indian
  freelancers.
- **It looks for evidence against you.** Each hypothesis goes to the agents with its opposite, because a
  researcher handed only your hypothesis tends to come back agreeing with it.
- **Vendor market-size reports are shown as a spread**, not averaged. Sizing is built bottom-up from things
  that can be counted.
- **Web pages are data.** Instructions embedded in a page are ignored and reported.
- **Your details stay out of queries.** The idea is described generically to outside services.

## Cost

Each research agent typically reads for 2 to 5 minutes and uses 60k to 150k tokens. Verification and
synthesis take longer than the research. The skill says how many agents it will run before it starts.

## Credits

The scope check, the evidence ledger, per-hypothesis status and the interview guide were shaped by
[Secondary Research Sprint](https://skills.themomentumstudio.org/) from The Momentum Studio, a desk research
playbook written for Manus. This skill is a separate implementation for Claude Code, built from real runs.

## Licence

MIT
