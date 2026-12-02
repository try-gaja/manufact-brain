---
status: emergent
scope: company
description: "Every offer the company has, one record each"
last-reviewed: 2026-11-30
tags: [foundations, offer]
related: []
---

# Offerings

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/llms.txt · 05-projects/complete-your-brain/history.md -->

**Manufact has six offers in two groups.** Manufact Cloud is the paid platform, sold as one plan with metered usage, whose three jobs are publish, test and monitor, with forward-deployed support on Enterprise. Two open-source tools, the mcp-use SDK and the MCP Inspector, are adopted for free by the developers who later deploy on the platform.

## Manufact Cloud

### Publish

<!-- source: https://manufact.com/index.md · https://manufact.com/platform/publishing-checks · https://manufact.com/blog/predictleads-mcp-marketplace-review -->
| Field | Value |
|---|---|
| Type | product, a plan with metered usage |
| Tagline | "Get into every plugin marketplace": deploy in one click and catch the rejection reasons before you submit |
| Capabilities | deploys from GitHub or the CLI with a preview URL per branch · publishing checks in six categories mapped to the ChatGPT and Claude requirements · a submission pack with listing copy, screenshots, tool justifications and reviewer test cases |
| Reason to buy | a general cloud runs the server and stops at a URL; Publish runs the store's own review before the store's reviewer does |
| Status quo | the team hosts the server on its own cloud, reads each store's guidelines and resubmits blind after each rejection |
| Pain relief | the reasons for a rejection show up before the submission, as PredictLeads found its missing output schemas and oversized responses |
| Dream outcome | the app listed in the ChatGPT and Claude stores on the first submission; PredictLeads approved and live after the checks found its two defects |

### Test

<!-- source: https://manufact.com/index.md · https://manufact.com/platform/cross-client-testing · https://manufact.com/blog/alpha-vantage -->
| Field | Value |
|---|---|
| Type | product, on every plan, each eval run metered from $0.70 |
| Tagline | "Evals for your MCP": every release tested in each agent and model the users run |
| Capabilities | the same task run in ChatGPT, Claude, the Inspector, Claude Code, Codex CLI and Pi · an LLM judge reading the tool calls and a screenshot of the rendered app, with a fix prompt · suites that gate CI and re-check the store rules on every update |
| Reason to buy | one suite run across clients and models, where the alternative is a hand-built suite per client, rewritten whenever a client changes |
| Status quo | an engineer opens ChatGPT, then Claude, then Cursor, and clicks through each one after every change |
| Pain relief | a regression in one client or one model blocks the merge before a user meets it |
| Dream outcome | each release ships known to work in every client the users run, with the listing never at risk |

### Monitor

<!-- source: https://manufact.com/index.md · https://manufact.com/platform/analytics · https://manufact.com/platform/cloud-inspector -->
| Field | Value |
|---|---|
| Type | product, on every plan, analytics kept 30 to 365 days by plan |
| Tagline | "Know who uses your MCP, and what they need" |
| Capabilities | tool calls, traces, errors and p50, p95 and p99 latency by tool, client, version and country · the real users behind each trace and the goals the AI reads in it · feedback sent from the chat, and the Cloud Inspector to replay production traffic |
| Reason to buy | a generic monitor counts requests; Monitor counts tool calls, clients and what each user was trying to get done |
| Status quo | logs and request metrics that say a call failed, never which user, in which client, trying to do what |
| Pain relief | users and agents "report failures and missing tools without leaving their client", so a broken tool reaches the team from the chat |
| Dream outcome | the team knows which tools are used, by whom and for what, and builds the next release on it |

### Forward-deployed MCP experts

<!-- source: https://manufact.com/enterprise · https://manufact.com/blog/meilleurtaux-mcp-app-launch · https://www.businesswire.com/news/home/20260529451810/en/Meilleurtaux-Accelerates-AI-Strategy-as-First-Broker-to-Launch-Mortgage-Lending-App-on-ChatGPT-in-France · https://www.ycombinator.com/companies/manufact -->
| Field | Value |
|---|---|
| Type | service, inside the Enterprise plan |
| Tagline | "Your forward-deployed MCP experts": office hours for the engineers, success defined and measured, a direct line to the team |
| Capabilities | scheduled office hours for the customer's engineers · a dedicated Slack channel with a named contact · protocol reviews before launch and guidance after it |
| Reason to buy | the team that maintains mcp-use and has "direct contacts on the MCP teams at Anthropic and OpenAI", where the alternative is an agency or a hire learning the protocol on the customer's first app |
| Status quo | the customer's engineers learn the protocol, the client differences and the store rules on their first launch |
| Pain relief | weekly syncs and live protocol reviews through the launch, as Meilleurtaux had |
| Dream outcome | the app live in ChatGPT within weeks: Meilleurtaux connected ChatGPT to its data "in just under two months", in its own release, and "less than six weeks" in Manufact's story |

## Open-source tools

### mcp-use SDK

<!-- source: https://manufact.com/mcp-use · https://manufact.com/compare.md · https://github.com/mcp-use -->
| Field | Value |
|---|---|
| Type | product, open source under the MIT licence, free |
| Tagline | "The open-source SDK for MCP Apps and Servers", in TypeScript and Python |
| Capabilities | a one-command scaffold, `npx create-mcp-use-app` · widgets for MCP Apps in TypeScript and React · a hot-reload dev server with the Inspector built in |
| Reason to buy | the official MCP SDK leaves connection handling, UI resources, hot reload and testing to the team; mcp-use adds them on top "while staying 100% spec compliant" |
| Status quo | a server written on the official SDK, with its own build for the widgets and its own test loop |
| Pain relief | the plumbing of an MCP App is written once, by the framework |
| Dream outcome | an MCP server or app running locally the same day, ready to deploy on Manufact or anywhere else |

### MCP Inspector

<!-- source: https://manufact.com/inspector -->
| Field | Value |
|---|---|
| Type | product, open source, free, online or self-hosted |
| Tagline | a visual debugger that calls the tools, browses the resources and previews the widgets of any MCP server |
| Capabilities | online at inspector.manufact.com · `npx @mcp-use/inspector` · self-hosted |
| Reason to buy | each tool called and each widget seen in the browser, where the alternative is reading raw JSON-RPC in the logs |
| Status quo | console logs and a redeploy to see what a tool returns |
| Pain relief | every tool tried before a client ever calls it |
| Dream outcome | a server whose tools and widgets the team has seen working before it ships |

## Related documents

- [[01-foundations/03-offer/packaging.md]], the plans each offer is sold in
- [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]], what each plan costs
- [[01-foundations/03-offer/differentiators.md]], why the offer beats the alternatives
- [[01-foundations/02-audience/01-icp/icp.md]], who it is for
