---
status: emergent
scope: company
description: "One persona, who they are"
last-reviewed: 2026-11-30
tags: [persona]
related: []
---

# AI or platform engineer · Profile

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://www.linkedin.com/jobs/view/software-engineer-platform-at-numeral-4476367826 · 05-projects/complete-your-brain/history.md -->

This profile is our reading of the person, until the role comes up in three of Manufact's own calls.

**The AI or platform engineer builds and runs the company's MCP server and is judged on whether it works in every client, so the review, the tests and the auth land on their desk.** This profile says who they are, and the approach page beside it says how we approach them.

## Persona at a glance

| Field | Value |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/01-the-first-listing.md\|A. The first listing]], the engineer who built the first server; [[01-foundations/02-audience/02-segments/02-every-release-after.md\|B. Every release after]], the owner of its releases; [[01-foundations/02-audience/02-segments/03-mcp-across-the-company.md\|C. MCP across the company]], the tech lead of the first team |
| Role in the purchase | [[01-foundations/02-audience/03-archetypes/champion.md\|Champion]] and [[01-foundations/02-audience/03-archetypes/end-user.md\|End user]] in every segment |
| Job titles | Software Engineer, Platform · AI Engineer · Senior Software Engineer, AI Developer Experience · Founding AI Engineer · MCP and AI Integration Engineer |
| Department | Engineering, the platform or the developer experience team |
| Reports to | the CTO or the head of the platform team |
| Team size | none; one of two to six engineers on the API or platform |
| Years in the job | / |
| Came from | backend or API engineering |

## A day in their life

<!-- source: https://www.linkedin.com/jobs/view/senior-software-engineer-ai-developer-experience-at-sanity-4255077332 · https://www.linkedin.com/jobs/view/software-engineer-full-stack-agentic-ai-at-sift-4443990918 -->
- **Building and evolving the MCP server: "add new capabilities, tools, and integrations that let AI agents interact deeply" with the product.**
- Testing a change in ChatGPT, then Claude, then Cursor, by hand.
- Reading a store rejection and guessing which test case failed.
- Answering the product manager on why the widget renders blank in one client.

**Their hours follow the releases and the review queue.** They take risks on open-source tools and cover themselves with tests.

## Responsibilities

**Owns**: the MCP server · its tools and descriptions · its auth · its deploys. **Blamed for**: a rejection · a tool broken in a client · an auth flow that leaks a token.

**They own the server and not the listing, yet the rejection lands on them.**

## Tools

| Tool | What for, and how they feel about it |
|---|---|
| the official MCP SDK, FastMCP, mcp-use | the server; they pick the framework they know |
| Claude Code, Cursor, Codex | how they write and test the code |
| the MCP Inspector, a tunnel such as ngrok | to see what a tool returns before a client does |
| GitHub Actions | where releases ship; the place a test belongs |

**The tool decision they own is the framework; hosting and the vendor are the CTO's.**

## Pain points

<!-- source: https://3minapi.com/blog/building-chatgpt-app-with-apps-sdk · https://www.docket.io/blog/inside-the-build-creating-dockets-chatgpt-app-on-mcp · https://manufact.com/blog/alpha-vantage -->
| How they say it | What is really happening | Deeper truth |
|---|---|---|
| "We got rejected on our first submission because we left openWorldHint as false" | the store's rules are learned one rejection at a time | the rejection names no failing test |
| "smaller models corrupt long strings constantly. We saw broken links in nearly every session." | tools that work in a test fail with real models | tool design for agents is a skill nobody taught them |
| "hand-built test suites the team would have to rewrite whenever a client changed" | each client handles tools its own way | there is no shared test across clients |

**The mechanism.** The server is easy to make work once and hard to keep working everywhere: each client, each model and each store rule is one more place it can fail, and the engineer finds out from a user or a reviewer.

### What they do about it today

| Situation | What they do | What it costs |
|---|---|---|
| Before a submission | read the guidelines by hand and fill the form | a rejection per missed detail |
| After a release | click through each client | an afternoon per release |
| A widget blank in one client | read GitHub issues on the ext-apps repository | days on an error no client reports |

## Jobs to be done

1. **Ship the server so it works in every client the users run.**
2. **Get through the store review without guessing.**
3. **Know which tool fails, for whom, before a user writes in.**

## Fears and concerns

- **The rejection they could have caught.** It lands on them in front of the launch date.
- **Rewriting the server for a platform.** A tool that asks them to change framework.
- **A test that lies.** A pass in the Inspector and a failure in ChatGPT.
- **Owning the store forever.** Every release turning into a review.

## Objectives

| Item | Value |
|---|---|
| Measured on | the server live · releases shipped · errors per tool |
| Cares about | code they are proud of, and tools agents call correctly |
| Measures own success | a release that passes every client on the first try |
| Winning looks like | the app approved and a client update caught before users saw it |
| Looks bad if | a tool broken in a client nobody tested |
| What they want and do not say | [HYPOTHESIS] to work on the product and hand the store work to a tool |

## Why they matter to us

- **They run the trial.** A deploy and a check on their own server is the demo that sells; the same power keeps the build in house.
- **They pick the open-source tools.** mcp-use and the Inspector reach them first, and the platform follows.

## Disqualifying questions

| Question | Why it kills the deal |
|---|---|
| "Does your product expose an API, data or actions a user would ask an AI for?" | nothing to put in a server |
| "Who owns the server once it ships?" | no owner, no releases, no usage |
| "Is this server for one internal client only?" | no store, one client, little to test |

## Related documents

- [[02-wiki/01-product-marketing/01-context/02-personas/ai-platform-engineer/approach.md]], how we approach this person
- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], the roles in a purchase and who holds them
- [[01-foundations/02-audience/01-icp/icp.md]], the segments the Segment row names
- [[02-wiki/01-product-marketing/01-context/01-messaging/user-stories.md]], the stories told through this person
- [[02-wiki/01-product-marketing/01-context/01-messaging/messaging-matrix.md]], the message for each role and stage
