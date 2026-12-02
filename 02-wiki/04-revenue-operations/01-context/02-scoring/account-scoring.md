---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-30
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/customer-stories · 05-projects/complete-your-brain/history.md -->

**An account scores from 0 to 100 on eight rows read from outside, the most points on a public MCP server that has no store listing yet.** [HYPOTHESIS] The weights are our reading, built on 2026-11-30 from the nine customer stories and the ICP with no closed deal behind them, and re-derived after 20 closed deals, won and lost.

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | the United States, **10** | Europe, **5** | elsewhere, **0** |
| 2 | Business model | a product that is an API, data or an agent, **10** | a consumer brand with a digital product, **5** | a product with nothing an AI client would call, **0** |
| 3 | Size | 10 to 500 employees, **15** | 501 to 5,000, **8** | under 10 or above 5,000, **0** |
| 4 | Their customers | developers, operators or knowledge workers who work in ChatGPT, Claude or Cursor, **10** | consumers who ask a purchase question in ChatGPT, **5** | neither, **0** |
| 5 | The role that opens the door | an engineer or a product manager who owns the MCP server or the API platform, hired in the last six months, **10** | present, **5** | absent, **0** |
| 6 | The technographic tell | a public MCP server in the company's GitHub, the MCP registry or Manufact's leaderboard, with no store listing yet, **25** | a public API or SDK and no MCP server, **12** | none, **0** |
| 7 | Funding or momentum | a round in the last six months, **10** | in the last twelve, **5** | older or none, **0** |
| 8 | Hiring into the function | several open roles that name MCP, agents or AI integrations, **10** | one role, **5** | none, **0** |

## Where each row is read

| Row | Read from |
|---|---|
| Geography | the headquarters country on the LinkedIn company page |
| Business model | the company's site: a developer docs or API reference link in the navigation |
| Size | the LinkedIn headcount |
| Their customers | the company's own customers page and its pricing page |
| The role that opens the door | LinkedIn profiles with MCP, developer platform or AI integrations in the title |
| The technographic tell | a GitHub search for an MCP server in the company's organisation, the MCP registry, the leaderboard at manufact.com/leaderboard, and the ChatGPT and Claude directories |
| Funding or momentum | a funding database or the company's press page |
| Hiring into the function | the company's job board and LinkedIn jobs, searched for MCP, agent and AI integration |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
