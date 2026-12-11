# RevOps wiki and complete audit

> **This repository has moved.** The RevOps wiki and the `revops-complete-audit` skill now live in
> [davidc-revops](https://github.com/davidcelekli/davidc-revops), next to the skills the audit runs, at
> [`skills/revops-complete-audit/`](https://github.com/davidcelekli/davidc-revops/tree/main/skills/revops-complete-audit).
> Read the wiki on the web at [davidcelekli.com/wiki](https://davidcelekli.com/wiki/). This copy is archived and
> no longer updated.

A sourced RevOps knowledge wiki and an agent skill that audits a whole revenue engine with it, from
first touch to renewal. Built on hands-on operating experience from Series B startups to public tech
companies, and checked against independent research.

- **The wiki** ([start here](skills/revops-complete-audit/references/wiki/overview.md)): 750 pages
  covering marketing and demand, sales and deal execution, contract to cash and revenue
  recognition, delivery and customer success, renewal and expansion, and the RevOps operating
  system (planning, data model, systems, handoffs, reporting, cadences, enablement and RevOps team
  design). Every claim carries a footnote to a source page with its publisher, date and evidence
  label.
- **The audit skill** ([SKILL.md](skills/revops-complete-audit/SKILL.md)): profiles a company,
  plans the questions that apply to it, scores maturity by area and stage, ranks the failure modes
  found, and writes a fix plan with the metric to watch, the metric that proves the fix, the owner,
  ready-to-use templates and a 30/60/90-day plan. Every recommendation cites the wiki page it
  comes from.

Companion skills for the deep dives (deal desk, CPQ, pipeline and forecast, renewals, territories,
ICP scoring, data audit, dashboards, lead lifecycle, quota and capacity, billing and collections,
onboarding and support, marketing performance and more) are in
[davidc-revops](https://github.com/davidcelekli/davidc-revops).

## How the wiki is built

The wiki loads top down, so an agent reads only what a question needs:

| Layer | Pages | Use it for |
|---|---|---|
| 0 | [overview.md](skills/revops-complete-audit/references/wiki/overview.md) | the whole revenue engine on one page |
| 1 | [stages/](skills/revops-complete-audit/references/wiki/stages/) | six stage hubs in funnel order |
| 2 | the `## Summary` of each area and topic page | one area, in at most 350 words |
| 3 | areas, connective topics, metrics, failure modes, roles, templates, cases, segments, sources | the detail and the evidence |

Pages are linked by typed relations (`hands_off_to`, `governed_by`, `runs_on`, `reviewed_in`,
`occurs_in`, `causes`, `signalled_by`, `fix_verified_by`, `measures`, `input_to`,
`leading_indicator_of`, `part_of`, `owned_by`, `implements`, `illustrates`, `applies_to`), so an
agent can walk from a symptom to its cause, its fix, the metric that proves the fix and the role
that owns it. The rules are in
[SCHEMA.md](skills/revops-complete-audit/references/wiki/SCHEMA.md); what to load for each task is
in [CONTEXT.md](skills/revops-complete-audit/references/wiki/CONTEXT.md).

What's inside:

- 13 funnel areas and 12 connective topics, each with practices, auditor questions (300 in all),
  a 0–4 maturity rubric and handoffs
- 66 failure modes (signal, how to check, fix, how to verify the fix) and 80 metrics (one
  definition each, with benchmarks by cohort)
- 26 segment pages: company size and stage, PLG / sales-led / hybrid, seat / usage / services /
  marketplace pricing, horizontal and vertical, deal complexity, data sensitivity
- RevOps team design and 14 role pages, with team compositions by company type
- 18 templates (data dictionary, stage gates, validation rules, routing spec, metric SQL, discount
  matrix, comp plan, forecast call, QBR, board deck, health score, renewal playbook and more)
- 10 cases: 5 anonymised from the maintainer's own operating experience, 5 public
- About 500 source pages and a [further reading](skills/revops-complete-audit/references/wiki/further-reading.md)
  list of the best independent blogs, newsletters, podcasts and research

## Evidence and honesty

- Each source page records an evidence label: standard, filing, research, survey, company
  handbook, practitioner, vendor or operator. Vendor material is flagged.
- About 7% of footnotes are marked `[^unsourced]` (the drafting agent's reasoning). An
  independent sample check suggests the true share of weakly supported claims is nearer 11%.
  Layer 0 and 1 pages and every Summary carry no `[^unsourced]` claims.
- A fact-check of 159 benchmark rows against the original filings and reports found 9 errors,
  all corrected.
- The pages were drafted with AI agents and accepted as `stable` by the maintainer on 11 December
  2026, after the lint checks, the sampled fact-check above and an independent unsourced-claim
  check. Not every page has had a line-by-line human read: treat benchmarks as ranges to test, not
  targets, and report errors as issues.

## Use it

```bash
# check the wiki (fails on errors, prints the research backlog)
python3 skills/revops-complete-audit/scripts/wiki_graph.py lint

# plan an audit for a company profile, then score the answers
python3 skills/revops-complete-audit/scripts/run_audit.py --profile skills/revops-complete-audit/examples/profile.json --plan --out out/
python3 skills/revops-complete-audit/scripts/run_audit.py --profile skills/revops-complete-audit/examples/profile.json \
  --answers skills/revops-complete-audit/examples/answers.json --out out/

# tests
python3 -m unittest discover -s skills/revops-complete-audit/scripts
```

Python 3.9+ standard library only. To install the skill for an agent, copy
`skills/revops-complete-audit/` into your agent's skills folder.

## Credits and licence

The page format follows the Open Knowledge Format; the layered loading follows the Interpretable
Context Methodology. See [references/sources.md](skills/revops-complete-audit/references/sources.md).
Sources are summarised and cited, never copied.

MIT licence. See [LICENSE](LICENSE).
