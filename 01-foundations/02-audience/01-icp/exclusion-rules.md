---
status: emergent
scope: company
description: "The accounts that are out, general and per segment"
last-reviewed: 2026-11-30
tags: [foundations, audience, icp]
related: []
---

# Exclusion rules

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/llms.txt · 05-projects/complete-your-brain/history.md -->

**An account is out when it builds no MCP integration, or when its product holds nothing an AI client would call.** [HYPOTHESIS] The account that passes every row and should still not be worked is the one that wants an agent or an app built from nothing and run for it, which an agency or Alpic's Studio sells, read from the alternatives.

These rows are our reading of the site, the customers and the price.

## General exclusions

| Exclusion | Fails when |
|---|---|
| [HYPOTHESIS] Not building on MCP | the integration is a plain API, a webhook or a native plugin with no MCP server, read from "Do not use Manufact when you are building a non-MCP integration" |
| [HYPOTHESIS] Nothing for an agent to call | the product has no API, no data and no action a user would ask an AI client for, read from the nine customers, each with an API, data or an agent |
| [HYPOTHESIS] An agent builder with no server to ship | the team builds an agent that consumes tools, with the AI SDK, LangChain or Mastra, and exposes nothing of its own, read from the compare page |
| [HYPOTHESIS] A server that must stay on its own cloud, below Enterprise | the account will not move its hosting and will not buy Enterprise, the only plan that connects a server hosted elsewhere, read from the pricing page |
| [HYPOTHESIS] A company of the same category | an MCP hosting, gateway or registry company, a competitor and never a customer, read from the competitors |

## The first listing exclusions

| Exclusion | Fails when | The question that settles it |
|---|---|---|
| [HYPOTHESIS] No store in the plan | the app serves one internal team and never goes to the ChatGPT or Claude directory | "Is the ChatGPT or Claude directory where your users will find this?" |
| [HYPOTHESIS] A prototype with no owner | a hackathon build with nobody to run it after launch | "Who owns the server once it is listed?" |
| [HYPOTHESIS] Listed and quiet | the listing was approved and the tools rarely change | "When did you last change a tool or a widget?" |

## Every release after exclusions

| Exclusion | Fails when | The question that settles it |
|---|---|---|
| [HYPOTHESIS] One client only | the server lives in one client and no other is planned | "Which clients do your users call this from?" |
| [HYPOTHESIS] No releases | the tools have not changed in months | "How often do you ship a change to the server?" |
| [HYPOTHESIS] Nothing gates a release | no CI and no will to add a check before a merge | "What happens today before a release reaches users?" |

## MCP across the company exclusions

| Exclusion | Fails when | The question that settles it |
|---|---|---|
| [HYPOTHESIS] One team, one server | a single server and no second team asking for one | "How many teams are building or asking for MCP servers?" |
| [HYPOTHESIS] No security review | no requirement on SSO, audit or data residency for a vendor that touches company data | "Who in security signs off a new vendor that touches customer data?" |
| [HYPOTHESIS] A gateway already chosen | the company standardised on an MCP gateway that governs servers hosted elsewhere | "Which gateway or registry fronts your MCP servers today?" |

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], who does fit
- `01-foundations/02-audience/02-segments/`, the segments these exclusions are written for
- [[02-wiki/03-sales-enablement/01-context/01-sales-process/qualification.md]], what only a conversation can settle
- [[01-foundations/01-identity/identity.md]], what the company refuses to be, as opposed to who it refuses to sell to
