---
status: emergent
scope: company
description: "Segment B: a server live, shipping releases"
last-reviewed: 2026-11-30
tags: [foundations, audience, icp]
related: []
---

# Segment B: Every release after (a server live, shipping releases)

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/blog/alpha-vantage · 05-projects/complete-your-brain/history.md -->

**Segment B, every release after: companies with an MCP server live in at least one store or client, shipping changes to it.** Each new client is one more surface to test, and each client changes how it calls tools on its own schedule. A release that works in one client can render blank in another and put the listing at risk.

## Segment at a glance

| Item | Value |
|---|---|
| Revenue | / |
| Employees | from a ten-person API company to a data provider serving enterprises |
| Funding | Series A and later, or a profitable API business, as Alpha Vantage, which serves solo developers up to large enterprises |
| Team it serves | the engineers and the QA team who own the server's releases |
| Typical stack | GitHub, a CI pipeline, a server live in ChatGPT, Claude, Cursor and the coding agents |

## Pain points

<!-- source: https://manufact.com/blog/alpha-vantage · https://www.docket.io/blog/inside-the-build-creating-dockets-chatgpt-app-on-mcp · https://github.com/modelcontextprotocol/ext-apps -->
| Pain | How they say it | What it costs | Deeper truth |
|---|---|---|---|
| A test suite per client | "every one meant manual testing, prompt evaluation, and hand-built test suites the team would have to rewrite whenever a client changed" | engineering and product cycle time on every release | each client calls tools and renders widgets its own way: a widget can render blank in Claude with no error shown |
| Every change back to review | "Every change goes back through the review cycle. That gets expensive fast", Docket | one MCP server per surface, built and kept apart | OpenAI's own rules say a server-only fix that keeps the published contract needs no new review |
| Blind to usage | which tool fails for which user, in which client | users who leave without a report | request metrics count calls, never the goal |

## Goals

| Goal | How they measure it |
|---|---|
| No regression in any client | evals passed per release, per client and model |
| A tool that works when called | error rate and latency per tool |
| Users who come back | active users per client, week on week |

## Value proposition

**Ship every release to every client knowing it works, with evals in CI and analytics on who uses each tool.** It leads here because this segment already has a listing to protect, which segment A does not have yet.

## Current alternatives

<!-- source: https://manufact.com/blog/alpha-vantage · https://www.mcpjam.com/blog/build-test-debug-chatgpt-apps-locally-mcpjam · https://alpic.ai/solutions/cloud -->
| Alternative | What it looks like here | What we answer |
|---|---|---|
| Do nothing | a manual pass in each client after a release, and the users report what broke | the same task run in every client before the merge |
| Do it yourself | hand-built suites per client, or a separate server per surface, as Docket runs | one suite across clients and models, with a fix prompt per failure |
| Allocate budget | local testing with MCPJam, Alpic's Beacon audit, a general cloud's preview deployments | evals judged on the rendered app inside ChatGPT and Claude, and analytics on the same platform |

## Barriers

- **Evals for MCP are a new line in a budget.** Teams test APIs with unit tests, and a test run inside ChatGPT is a purchase they have never made.
- **The answer they reach for is architecture.** Teams split servers per surface to escape re-review, which the store's rules do not require.
- **The server already runs somewhere.** Moving hosting to get the analytics is a migration; evals and checks without hosting are on Enterprise only.

## Buying process

| Item | Value |
|---|---|
| Who signs | the CTO or VP Engineering |
| Budget | Pro, then usage above the included credits |
| Sales cycle | [HYPOTHESIS] two to six weeks, the time to move hosting or wire a suite into CI |
| Way in | the engineer who owns the releases, the week a client update breaks a tool |
| Owner after the signature | the engineer who owns the server's releases |

## Channels

<!-- source: https://manufact.com/sitemap.xml · https://www.linkedin.com/in/pietrozullo -->
- **The evals and monitoring posts.** "How do you monitor your MCP server?" and the evals guides, read by engineers after a client broke them.
- **The leaderboard.** The score of a live server and what moves it.
- **The CI step.** The GitHub Actions for evals and checks, found where the team already ships.
- **The founders' posts.** How to test across coding agents, in numbered steps.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria every segment shares, and the segments side by side
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the exclusions of this segment
- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], who decides inside these accounts
- [[01-foundations/02-audience/03-archetypes/champion.md]], who carries the deal inside
- [[01-foundations/02-audience/03-archetypes/decision-maker.md]], who signs
