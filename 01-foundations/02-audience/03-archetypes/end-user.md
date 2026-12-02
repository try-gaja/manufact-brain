---
status: emergent
scope: company
description: "Who uses the product every day after the signature"
last-reviewed: 2026-11-30
tags: [foundations, audience, persona]
related: []
---

# End user

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/index.md · 05-projects/complete-your-brain/history.md -->

**The End user deploys, tests and reads the analytics every day: the engineers and the QA team who ship the server, and the product manager who reads who uses it; they have no part in the contract.** Their adoption decides the renewal, because usage is the invoice: a team that stops deploying and testing on Manufact stops paying for it.

## Role at a glance

| Item | Value |
|---|---|
| What they do | pushes the code, runs the checks and the evals, reads the traces and the users' goals |
| What they cannot do | choose the plan or move hosting |
| Against the Champion | they work on the platform the Champion chose |
| Against the Technical gate | they use what security allowed; security never logs in |
| Against the owner after the signature | they use the platform; the owner keeps it set up for every team |
| Their deadline | the next release |

## Job titles by segment

<!-- source: https://manufact.com/blog/meilleurtaux-mcp-app-launch -->
| Segment | Who holds it | Becomes the owner after the signature |
|---|---|---|
| A. The first listing | the engineer who built the server; the product manager who reads the analytics | the engineer |
| B. Every release after | the engineers and the QA team writing the evals, as Meilleurtaux's QA and product managers used the hosted Inspector | the engineer who owns the releases |
| C. MCP across the company | the engineers of every team that ships a server | no, the head of the developer platform |

## Motivations and fears

| Item | Value |
|---|---|
| How they work | in the terminal, the CI and the dashboard; a product manager in the analytics only |
| How they measure success | a deploy in under a minute, evals that pass, errors that fall |
| Winning looks like | a preview URL per branch to test in a real client, and a fix prompt that works |
| Looks bad if | a release they shipped breaks a tool in a client they did not test |
| What they believe and cannot say | [HYPOTHESIS] they will stop writing evals once the launch is done |
| Risk appetite | they try a new tool in an afternoon and drop it in a week if it gets in the way |

## Pain points by segment

| Segment | The pain | How they say it | Deeper truth |
|---|---|---|---|
| A. The first listing | a product manager who cannot run the server | Meilleurtaux's product managers and QA could not "spin up a local MCP server" | the server lived on an engineer's laptop |
| B. Every release after | a widget blank in one client | "the UI iframe renders blank ... no explicit error is surfaced" | each client renders on its own rules |
| C. MCP across the company | a new team that starts from zero | [HYPOTHESIS] "how did the other team do auth?" | no shared template |

## Buying criteria

| What moves them | What puts them off |
|---|---|
| a deploy from a push, a preview per branch | a deploy step outside git |
| a hosted Inspector anyone can open | a tool only engineers can run |
| a fix prompt for their coding agent | a failure report with no next step |

## Engagement approach

| Segment | How to talk to them |
|---|---|
| A. The first listing | the hosted Inspector, so the product manager tests without a local server |
| B. Every release after | one eval written together in the call, run in two clients |
| C. MCP across the company | the template the first team used, deployed for a second team |

In every segment: on their own server, in under ten minutes.

## Deal risks

**The End user ends the relationship by going back to the cloud and the manual checks they had before.**

| Segment | What it looks like |
|---|---|
| A. The first listing | the app approved and nothing deployed after it |
| B. Every release after | evals left red and then switched off |
| C. MCP across the company | teams that keep their own stacks beside the platform |

## Related documents

- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], every role in the purchase and how they move together
- [[01-foundations/02-audience/03-archetypes/champion.md]], who brought the product in
- [[01-foundations/02-audience/03-archetypes/decision-maker.md]], who bought it
- `01-foundations/02-audience/02-segments/`, the segments the rows follow
