---
status: emergent
scope: company
description: "One persona, who they are"
last-reviewed: 2026-11-30
tags: [persona]
related: []
---

# CTO or VP Engineering · Profile

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/blog/agentmail-mcp-server-case-study · 05-projects/complete-your-brain/history.md -->

This profile is our reading of the person, until the role comes up in three of Manufact's own calls.

**The CTO or VP Engineering runs the engineering team and is judged on what it ships, so an MCP channel is a build-or-buy decision on their team's time.** This profile says who they are, and the approach page beside it says how we approach them.

## Persona at a glance

| Field | Value |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/01-the-first-listing.md\|A. The first listing]], often a co-founder who also builds; [[01-foundations/02-audience/02-segments/02-every-release-after.md\|B. Every release after]], the head of an engineering team shipping releases; [[01-foundations/02-audience/02-segments/03-mcp-across-the-company.md\|C. MCP across the company]], the CTO who sets the standard for every team |
| Role in the purchase | [[01-foundations/02-audience/03-archetypes/decision-maker.md\|Decision maker]] in every segment; [[01-foundations/02-audience/03-archetypes/buying-committee.md\|Technical gate]] in A |
| Job titles | CTO · VP Engineering · Head of Engineering · Co-founder and CTO |
| Department | Engineering |
| Reports to | the CEO, or the board in a startup |
| Team size | five to fifteen engineers in A, twenty to a hundred in B, several hundred across teams in C |
| Years in the job | / |
| Came from | a senior or staff engineer, or an engineering manager |

## A day in their life

- **Roadmap and hiring: which bets get engineers this quarter.**
- Architecture reviews where a team asks to build its own MCP server, auth and hosting.
- A call with the CEO on the AI channel: when the app will be in ChatGPT.
- Vendor and security questions on any tool that touches production.

**Their week peaks on releases and on board updates.** They take risks on tools their engineers already love and cover themselves on anything that touches customer data.

## Responsibilities

**Owns**: the engineering roadmap · the architecture · where production runs · the engineering budget. **Blamed for**: a launch that slips · an outage · a security incident.

**They own the decision on the AI channel's infrastructure and rarely own the channel itself**, which sits with product or partnerships.

## Tools

| Tool | What for, and how they feel about it |
|---|---|
| AWS, Azure, GCP, Vercel | where the product already runs; the default answer to "where does the MCP server go" |
| GitHub and its CI | where every change ships; a new tool must fit it |
| Claude Code, Cursor, Codex | the coding agents their team uses daily |
| SOC 2 and security questionnaires | the gate every vendor passes |

**The tool decision they own and cannot take alone, in an enterprise, is a vendor that holds production: security signs with them.**

## Pain points

| How they say it | What is really happening | Deeper truth |
|---|---|---|
| "a quarter of eng time for a ten-person team, minimum" | MCP hosting, auth and sessions eat a team's capacity | the channel is a bet they cannot staff |
| [HYPOTHESIS] "when will it be in ChatGPT?" | the CEO wants a date, and the store sets it | the store review is outside their control |
| "Every client behaves differently" | each release needs a pass in every client | the test process was built for one client |

**The mechanism.** The channel arrived faster than the plan: users and the CEO ask for the app inside ChatGPT and Claude, the store sets the date, and every hour the team spends on MCP plumbing comes off the product.

### What they do about it today

<!-- source: https://manufact.com/blog/alpha-vantage · https://www.docket.io/blog/inside-the-build-creating-dockets-chatgpt-app-on-mcp -->
| Situation | What they do | What it costs |
|---|---|---|
| The first server | a build on their own cloud, as Alpha Vantage planned on AWS, Azure or GCP | weeks of engineering before the first listing |
| A slow review | an investor's contact at the store, as Docket used | favours they spend once |
| Releases across clients | manual testing by the engineers | release time every sprint |

## Jobs to be done

1. **Get the product into the AI clients without a team for it.** "We weren't about to make the same mistake with MCP."
2. **Keep every release working in every client the users run.**
3. **Set one way to build MCP servers before each team builds its own.**

## Fears and concerns

- **A vendor that disappears.** A five-person company holding the production surface of their AI launch.
- **Lock-in.** A platform that ties the server to a framework or a cloud they did not choose.
- **A bill that grows with success.** Usage priced by tool call when they cannot forecast the calls.
- **A security finding.** Tokens and customer data in a third party's hands.

## Objectives

| Item | Value |
|---|---|
| Measured on | roadmap delivered · uptime · engineering cost · security incidents |
| Cares about | the team's time on the product, and the architecture they will live with |
| Measures own success | the launch shipped on the date, with nobody pulled off the roadmap |
| Winning looks like | the app live in the stores, and the next client added without a project |
| Looks bad if | the AI launch slips, or the listing goes down |
| What they want and do not say | [HYPOTHESIS] to not own the store relationship at all |

**They are measured on the roadmap and pulled into the AI channel, which no roadmap planned.**

## Why they matter to us

- **They sign.** Pro or Enterprise needs them; the same power ends the deal with "build it on our cloud".
- **They decide where servers run.** Their yes moves hosting to Manufact; their no limits the deal to evals and checks on Enterprise.

## Disqualifying questions

| Question | Why it kills the deal |
|---|---|
| "Is an MCP server on your roadmap this year?" | no server, nothing to deploy, test or list |
| "Must every service run in your own cloud, with no exception below an enterprise contract?" | a server that cannot move and a budget too small for Enterprise |
| "Do you build agents that call tools, or tools that agents call?" | an agent builder has no server to ship |

## Related documents

- [[02-wiki/01-product-marketing/01-context/02-personas/cto-or-vp-engineering/approach.md]], how we approach this person
- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], the roles in a purchase and who holds them
- [[01-foundations/02-audience/01-icp/icp.md]], the segments the Segment row names
- [[02-wiki/01-product-marketing/01-context/01-messaging/user-stories.md]], the stories told through this person
- [[02-wiki/01-product-marketing/01-context/01-messaging/messaging-matrix.md]], the message for each role and stage
