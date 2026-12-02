---
status: emergent
scope: company
description: "The questions that decide a first conversation"
last-reviewed: 2026-11-30
tags: [marketing]
related: []
---

# FAQ

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/index.md · 05-projects/complete-your-brain/history.md -->

**The questions that decide whether Manufact is worth a conversation, each answered from what the company publishes.**

| Question | Answer |
|---|---|
| Why not the cloud we already deploy on? | A general cloud runs the MCP server and stops at a URL. Manufact adds what it leaves to the team: checks against the ChatGPT and Claude store rules with a submission pack, evals inside the real clients and coding agents, and analytics built on tool calls, clients and users. |
| How is it different from an MCP registry or hub? | A registry lists a server so people can find it. Manufact deploys, tests and monitors the server itself, and prepares it for the stores where users install it. |
| Can we build this ourselves? | Building it means deployment, auth, secrets, observability and scaling for a protocol that changes fast, "a multi-week project" by Manufact's account, plus a test suite per client rewritten whenever a client changes. AgentMail put building it in house at "a quarter of eng time for a ten-person team, minimum". |
| Who on our side runs it? | The engineer who owns the MCP server: the repository is connected once and every push deploys, and checks and evals run from the dashboard, the CLI, CI or an agent through the Manufact MCP server. |
| What do we need in place to start? | An MCP server in any language, or none: a template or `npx create-mcp-use-app` starts one. The Free plan needs no card, and a push is live in under 60 seconds. |
| Is our data safe? | SOC 2 Type 2 and ISO 27001, documented from the Pro plan up and published at trust.manufact.com. Enterprise adds SSO and SAML, RBAC, and self-hosting or its own cloud with data residency; Pro runs in the US, EU and APAC regions. |
| When is it not for us? | "Do not use Manufact when you are building a non-MCP integration that doesn't involve the Model Context Protocol." |
| Can we use Manufact without hosting the server there? | Yes, on Enterprise: an existing remote MCP server is connected and gets the evals, the publishing checks and the submission pack, without moving its hosting. |

## Related documents

- [[01-foundations/03-offer/differentiators.md]], why the company beats each alternative
- [[02-wiki/01-product-marketing/01-context/04-competitive/alternatives.md]], what buyers do instead
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the customers it declines
