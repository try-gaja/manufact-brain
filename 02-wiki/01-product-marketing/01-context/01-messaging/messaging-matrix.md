---
status: emergent
scope: company
description: "What each persona perceives from each asset"
last-reviewed: 2026-11-30
tags: [marketing]
related: []
---

# Messaging matrix

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/index.md · 05-projects/complete-your-brain/history.md -->

**What each persona in each segment perceives from each part of Manufact, and what Manufact says to them.** [HYPOTHESIS] Built by us from the offerings, the three segments and the buying committee.

## Matrix by asset, segment and persona

| Asset | Value perceived | Segment | Persona | USP |
|---|---|---|---|---|
| Publishing checks and the submission pack | "Our app went into the store on the first try." | A. The first listing | Champion/[[02-wiki/01-product-marketing/01-context/02-personas/ai-platform-engineer/profile.md\|AI or platform engineer]] | Manufact runs the store's checks and writes the reviewer's pack before the submission, so the first review finds nothing the checks could have found |
| Hosting from a push | "We pushed the server and had an endpoint for ChatGPT and Claude the same day." | A. The first listing | Decision maker/[[02-wiki/01-product-marketing/01-context/02-personas/cto-or-vp-engineering/profile.md\|CTO or co-founder]] | Manufact deploys a server written with any framework in under 60 seconds from a push, auth flows handled, so no engineer builds hosting for a channel still unproven |
| Branch previews and the hosted Inspector | "Our product team tested the app without asking an engineer to run it." | A. The first listing | End user/[[02-wiki/01-product-marketing/01-context/02-personas/ai-channel-product-manager/profile.md\|Product manager of the AI channel]] | Manufact gives every branch a live URL and a hosted Inspector, so the product manager tries the app before the reviewer does |
| Evals across clients, in CI | "A release that broke in Claude never reached our users." | B. Every release after | Champion/[[02-wiki/01-product-marketing/01-context/02-personas/ai-platform-engineer/profile.md\|AI or platform engineer]] | Manufact runs each release inside every client and model and blocks the merge, so a client's breakage is caught in CI |
| Analytics with the users' goals | "We know which tool our users call and what they wanted from it." | B. Every release after | End user/[[02-wiki/01-product-marketing/01-context/02-personas/ai-channel-product-manager/profile.md\|Product manager of the AI channel]] | Manufact reads the goal and the feedback behind each trace, so the next release follows what users tried to do |
| Store rules re-checked on every update | "No release has put our listing at risk." | B. Every release after | Decision maker/[[02-wiki/01-product-marketing/01-context/02-personas/cto-or-vp-engineering/profile.md\|CTO or VP Engineering]] | Manufact re-checks the store's rules on every update, so a release never ships a defect the reviewer would reject |
| Self-hosting, SSO, RBAC and audit logs | "Every team ships MCP on one platform security has already approved." | C. MCP across the company | Decision maker/[[02-wiki/01-product-marketing/01-context/02-personas/cto-or-vp-engineering/profile.md\|CTO]] | Manufact runs on its cloud or the company's own, behind SSO with roles and audit logs, so security reviews one platform once |
| Forward-deployed MCP experts | "Our first team launched with the people who wrote the framework beside it." | C. MCP across the company | Champion/Head of developer platform, [[02-wiki/01-product-marketing/01-context/02-personas/ai-platform-engineer/profile.md\|AI or platform engineer]] | Manufact puts its engineers in office hours and a shared channel with the first team, so the launch sets the standard the others follow |
| One setup for every team | "A new team ships its first server on the setup the first team used." | C. MCP across the company | End user/the engineers of every team, [[02-wiki/01-product-marketing/01-context/02-personas/ai-platform-engineer/profile.md\|AI or platform engineer]] | Manufact holds the templates, the workspaces and the roles in one organisation, so each team starts from the last one's server |

## Lead USP per segment

| Segment | Leading USP | Secondary angle |
|---|---|---|
| A. The first listing | approved on the first submission | an endpoint the same day, from a push |
| B. Every release after | every release tested inside every client | what users wanted, beyond the call count |
| C. MCP across the company | one platform, on your own cloud, under your security | the framework's makers beside the first team |

## Related documents

- [[02-wiki/01-product-marketing/01-context/01-messaging/use-cases.md]], the situation behind each row
- [[02-wiki/01-product-marketing/01-context/01-messaging/selling-propositions.md]], one card per persona, what each one gets
- [[01-foundations/03-offer/differentiators.md]], why the company beats the alternative on each asset
- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], the roles in the Persona column
