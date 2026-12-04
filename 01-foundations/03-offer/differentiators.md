---
status: emergent
scope: company
description: "The assets that set the company apart, and its moat"
last-reviewed: 2026-11-30
tags: [foundations, offer]
related: []
---

# Differentiators

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/index.md · 05-projects/complete-your-brain/history.md -->

**Manufact leads with tests run inside ChatGPT, Claude and the coding agents on every release, the store's checks and the reviewer's pack before a submission, and a public quality score on more than 3,300 MCP servers.** [HYPOTHESIS] The selection is our reading of Manufact's pages against those of Alpic, FastMCP Gateway and Vercel.

## Assets at a glance

| Group | Assets | When it is used |
|---|---|---|
| In front | evals inside the real clients, in CI · publishing checks and the submission pack* · the MCP Quality Score · analytics with the users' goals | in the pitch, what the company leads with |
| Demo proof | the score on the prospect's own server · one eval run in two clients · the onboarding prompt · Manufact's own app in the stores | in the demo, to show the product working |
| Strategic line | the monthly tool-call count · the share of the world's tool calls as the long-term measure | with a CFO and with investors |
| Background | the team that maintains mcp-use and the Inspector · Y Combinator and Peak XV · contributors to the official MCP Apps repository | in conversation, when the topic comes up |

## Assets in front

<!-- source: https://manufact.com/platform/cross-client-testing · https://manufact.com/platform/publishing-checks · https://manufact.com/leaderboard · https://manufact.com/platform/analytics -->
| Asset | Description | Value for the customer |
|---|---|---|
| Evals inside the real clients | the same task run in ChatGPT, Claude, the Inspector, Claude Code, Codex CLI and Pi across GPT, Claude and Gemini models, judged on the tool calls and a screenshot of the rendered app, gating CI; [HYPOTHESIS] Alpic lists its agent testing as early access, FastMCP Gateway and Vercel test nothing inside the clients | a release that breaks in one client is stopped before a user meets it, with a fix prompt for the coding agent |
| Publishing checks and the submission pack* | six categories mapped to the ChatGPT and Claude requirements, live checks inside both, and a pack of listing copy, screenshots, tool justifications and reviewer test cases | the reasons for a rejection found before the reviewer finds them, as PredictLeads' missing output schemas were |
| The MCP Quality Score | a free score out of 100 on any public MCP server, ranked on a leaderboard of more than 3,300 servers, with fix prompts | a team sees where its server stands, and against its rivals, before it submits |
| Analytics with the users' goals | tool calls, errors and latency by tool and client, the real users behind each trace, the goal read from each session, and feedback sent from the chat | the team knows what users tried to do and where they failed, beyond a count of calls |

*Alpic also audits apps before submission with Beacon on its free plan, and helps with the submission on Pro, by alpic.ai/pricing; the line stays in front as the first promise of Manufact's home page.

## Demo proof

<!-- source: https://manufact.com/blog/how-to-measure-mcp-server-quality · https://manufact.com/prompt.md · https://www.linkedin.com/in/pietrozullo -->
| Asset | Description | Value for the customer |
|---|---|---|
| The score on their own server | the prospect's MCP URL scored in the call, with the fixes to paste into a coding agent | proof on their server, not on a demo app |
| One eval in two clients | the same task run where it passes in one client and fails in another: "Codex retried around two server bugs and passed. Claude hit the same bugs and assigned issues to the wrong team." | the client difference seen, not described |
| The onboarding prompt | a text pasted into ChatGPT, Claude or Cursor that installs Manufact, launches a template app and returns a live endpoint, with no GitHub account | the platform run from the client the buyer ships to |
| Manufact's own app in the stores | the Manufact plugin listed in ChatGPT, in Claude's directory and in the Cursor marketplace | the company passes the review it sells |

## Strategic line

<!-- source: https://www.linkedin.com/in/luigipederzani · https://manufact.com/blog/seed-announcement -->
| Asset | Description | Value for the customer |
|---|---|---|
| The tool-call count | Manufact's own monthly series: 368,451 tool calls in June, 39,134,980 in October, past 100 million in November | the platform carries production traffic of companies like the buyer |
| The share of the world's tool calls | the founders' long-term measure, "the share of global AI tool calls that flow through Manufact" | a vendor whose growth depends on its customers' servers being used |

## Background

<!-- source: https://github.com/mcp-use · https://manufact.com/company · https://www.linkedin.com/in/pietrozullo -->
| Asset | Description | Value for the customer |
|---|---|---|
| The maintainers of mcp-use | the open-source framework for MCP servers and apps, MIT licensed, 11,032 GitHub stars on 2026-11-30, and the MCP Inspector | the people who answer the protocol questions wrote the framework many servers run on |
| Close to the protocol | two engineers listed as contributors to the official MCP Apps repository after their port was merged; "We work closely with MCP maintainers and teams at Anthropic, OpenAI, and Cursor" | store and protocol changes reach the platform early |
| Y Combinator and Peak XV | Summer 2025 batch, a $6.3M seed led by Peak XV | a funded company behind a production surface |

## The moat

**[HYPOTHESIS] The moat is the store and client knowledge gathered from thousands of servers: the leaderboard's 3,300 servers, the submissions it has checked and the framework developers already use, which a new host cannot copy in a year.**

- **What the moat is not**: hosting with a preview per branch and a custom domain, which Vercel, Alpic and FastMCP Gateway all ship.
- **The test**: if the customer moved its server to another host, the evals, the checks and the analytics history would stay behind, and the server's code would move with it, since Manufact runs any framework.

## Related documents

- [[01-foundations/03-offer/offerings.md]], what the assets are built into
- [[01-foundations/04-narrative/positioning.md]], how the assets in front become the position
- [[02-wiki/01-product-marketing/01-context/04-competitive/alternatives.md]], what each asset is compared against
