---
status: emergent
scope: company
description: "What the product does, feature by feature, and how it runs"
last-reviewed: 2026-11-30
tags: [product]
related: []
---

# Product features

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/index.md · 05-projects/complete-your-brain/history.md -->

**Manufact Cloud deploys a team's MCP server or MCP App, checks it against the ChatGPT and Claude store requirements, tests it inside every client and model, and shows who uses it.**

## Features

<!-- source: https://manufact.com/index.md · https://manufact.com/platform/hosting · https://manufact.com/platform/publishing-checks · https://manufact.com/platform/submission-pack · https://manufact.com/platform/cross-client-testing · https://manufact.com/platform/analytics · https://manufact.com/platform/cloud-inspector · https://manufact.com/platform/public-chat · https://manufact.com/blog/manufact-mcp-v2 -->
| Feature | What it does for the buyer |
|---|---|
| Deploy from GitHub or the CLI | every push live in under 60 seconds, a preview URL per branch, custom domains with TLS, instant rollback, encrypted secrets |
| Any framework, any language | build presets for TypeScript and Python, mcp-use and FastMCP among them, and a Dockerfile for any other language |
| Publishing checks | six categories mapped to the store requirements, each failure with its fix and an autofix flow, then live E2E checks inside ChatGPT and Claude |
| Submission pack | listing copy, screenshots, a demo video, tool justifications, reviewer test cases and the submission JSON for each store |
| Evals across clients | one task run in ChatGPT, Claude, the Inspector, Claude Code, Codex CLI and Pi, across GPT, Claude and Gemini models, judged from the recorded evidence with a fix prompt; suites gate CI |
| Analytics | tool calls, traces, errors and p50, p95 and p99 latency by tool, client, version and country; the real users, their goals and the feedback they send from the chat |
| Cloud Inspector | production traffic traced and replayed from a browser |
| Public chat | a shareable, embeddable chat on top of the server, with allow and deny lists per tool and rate limits |
| The Manufact MCP server | the platform run from ChatGPT, Claude or Cursor: servers, deploys, logs, checks, evals and analytics |

## How it works

<!-- source: https://manufact.com/llms.txt · https://manufact.com/index.md -->
1. Connect the GitHub repository once, or run `npx @mcp-use/cli login` then `deploy`; an agent can do it from the onboarding prompt at manufact.com/prompt.md.
2. Every push builds and goes live, with a preview URL for each branch.
3. Run the publishing checks, fix what fails, and generate the submission pack for each store.
4. Write an eval suite, run it across clients and models, then in CI on every merge.
5. Read the analytics once real users arrive.

Under 60 seconds from a git push to a live MCP endpoint, by the site.

## Related documents

- [[01-foundations/03-offer/offerings.md]], the offers built on these features
- [[01-foundations/03-offer/packaging.md]], which plan includes which feature
- [[01-foundations/03-offer/differentiators.md]], why the product beats the alternatives
- [[02-wiki/01-product-marketing/01-context/01-messaging/use-cases.md]], the situations the product is bought for
