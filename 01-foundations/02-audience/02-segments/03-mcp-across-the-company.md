---
status: emergent
scope: company
description: "Segment C: several teams shipping MCP, one platform"
last-reviewed: 2026-11-30
tags: [foundations, audience, icp]
related: []
---

# Segment C: MCP across the company (several teams, under a security review)

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/enterprise · 05-projects/complete-your-brain/history.md -->

**Segment C, MCP across the company: enterprises taking MCP from one team's experiment to a company capability, for their customers and their employees.** Several teams build servers at once, each on its own stack, and security asks to be in the room before any vendor touches company data. The question has moved from one app to one way of building every app.

## Segment at a glance

| Item | Value |
|---|---|
| Revenue | / |
| Employees | [HYPOTHESIS] above 1,000, read from the Enterprise plan's SSO, RBAC and self-hosting |
| Funding | / |
| Team it serves | the platform engineering team that serves several product teams |
| Typical stack | SSO and SAML, its own cloud, ChatGPT Enterprise or Claude Enterprise for employees, an internal agent platform such as Salesforce Agentforce |

## Pain points

<!-- source: https://manufact.com/enterprise · https://job-boards.greenhouse.io/apolloio/jobs/6178932004 · https://developers.openai.com/plugins/deploy/app-review -->
| Pain | How they say it | What it costs | Deeper truth |
|---|---|---|---|
| The same infrastructure built twice | "Your teams shouldn't have to build the same infrastructure twice", in Manufact's words | each team's auth, hosting and tests built again | each team started before the company had a standard |
| Every surface is its own product | "every new surface (an MCP server, a skill, a plugin, an agent tool) as its own product decision", Apollo's job ad | a partnerships hire at $180,000 to $245,000 to own the stores | the store review is now a partner relationship to run, beside the engineering |
| Security first | "bring your security team into the conversation early" | months of vendor review | a five-person vendor holding a production surface is the risk security sees |
| A multi-tenant gate | per-customer server URLs are "only supported for trusted developers with whom we have an established relationship", OpenAI | / | the store decides who may ship one server per customer |

## Goals

| Goal | How they measure it |
|---|---|
| One path for every team | teams shipping on the shared platform; days to a team's first server |
| Compliance on every server | servers under SSO, audit logs and the company's region |
| Value from MCP | usage per server and per surface, reported to the executives |

## Value proposition

**Give every team one path to build, ship and run MCP servers, with SSO, audit logs and the company's own cloud, and the team that built mcp-use beside them.** It leads here because this segment buys a standard for many servers, where A and B buy for one.

## Current alternatives

<!-- source: https://manufact.com/blog/meilleurtaux-mcp-app-launch · https://www.prefect.io/fastmcp/gateway -->
| Alternative | What it looks like here | What we answer |
|---|---|---|
| Do nothing | each team builds and hosts its own server | one platform before the fifth team builds the fifth stack |
| Do it yourself | a platform team on Kubernetes with a self-hosted gateway | self-hosting or the company's own cloud, with the store checks and evals the gateway lacks |
| Allocate budget | an enterprise MCP gateway such as FastMCP Gateway, Alpic Enterprise, or an agent platform such as Salesforce Agentforce, which Meilleurtaux runs | the path to the stores and the tests in every client, on top of the company's security |

## Barriers

- **No named enterprise customer for an employee-facing MCP.** The one enterprise story, Meilleurtaux, faces consumers, so the internal case rests on the plan, not on a reference.
- **A five-person vendor.** Procurement weighs a team of five against a production surface.
- **A gateway chosen first.** A company that standardised on a gateway reads Manufact as a second platform.
- **European data residency.** OpenAI cannot review MCP servers from projects with EU data residency, which European enterprises meet before any vendor.

## Buying process

| Item | Value |
|---|---|
| Who signs | the CTO, after security and procurement |
| Budget | an Enterprise contract, priced individually |
| Sales cycle | [HYPOTHESIS] two to six months, from the security review to a custom contract |
| Way in | the first team that shipped on Manufact, or the head of the developer platform |
| Owner after the signature | the head of the developer platform |

## Channels

<!-- source: https://manufact.com/enterprise · https://manufact.com/events -->
- **The first team in.** A team that shipped its first listing on Manufact opens the company.
- **Forward-deployed engineers.** Office hours and a named contact during the rollout.
- **The protocol's events.** AGNTCon and MCPCon, the MCP Dev Summit, where platform teams meet the maintainers.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria every segment shares, and the segments side by side
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the exclusions of this segment
- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], who decides inside these accounts
- [[01-foundations/02-audience/03-archetypes/champion.md]], who carries the deal inside
- [[01-foundations/02-audience/03-archetypes/decision-maker.md]], who signs
