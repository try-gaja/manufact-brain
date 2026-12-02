---
status: emergent
scope: company
description: "Segment A: a server built, no store listing yet"
last-reviewed: 2026-11-30
tags: [foundations, audience, icp]
related: []
---

# Segment A: The first listing (a server built, no store listing yet)

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/customer-stories · 05-projects/complete-your-brain/history.md -->

**Segment A, the first listing: software companies and consumer brands that have an MCP server or a prototype and no listing in the ChatGPT or Claude store yet.** Their users have started to ask for the product inside ChatGPT, Claude or Cursor, and a launch date is set. The store review is done by hand, and the first submission is where the weeks go.

## Segment at a glance

| Item | Value |
|---|---|
| Revenue | / |
| Employees | from a ten-person team, as AgentMail, to a national group, as Meilleurtaux |
| Funding | seed and Series A software companies, those under $2M raised through the startup programme; a consumer brand pays for help on the Enterprise plan |
| Team it serves | the one or two engineers who build the server, and the product lead who owns the launch |
| Typical stack | a public API or an agent inside a Next.js or Python app, the official SDK, mcp-use or FastMCP, a GitHub repository |

## Pain points

<!-- source: https://manufact.com/blog/predictleads-mcp-marketplace-review · https://manufact.com/blog/iahorro-mcp-app-launch · https://3minapi.com/blog/building-chatgpt-app-with-apps-sdk -->
| Pain | How they say it | What it costs | Deeper truth |
|---|---|---|---|
| The review round trip | "each blind round trip consumes weeks", in Manufact's words; "Once rejected, you wait roughly two more weeks for the next review.", in a builder's | about two weeks per rejection on ChatGPT; three months with no answer on the Claude form before its portal | the store's rejection "does not identify the failing test", so the team cannot tell what it got wrong |
| A form learned from its rejection | "We got rejected on our first submission because we left openWorldHint as false on the tools that talk to the outside." | one more round trip per detail | a first-time submitter meets the annotations, the screenshot template and the demo account for the first time at review |
| No one owns the channel | "no previous experience with the ChatGPT App Store, and no bandwidth to figure out submission and post-launch monitoring", iAhorro | a launch date that slips | the team owns the product, and the store is a new channel nobody was hired for |
| The users are already there | "More mortgage questions are starting in ChatGPT" | the questions answered elsewhere while the app is missing | the channel moved before the company planned for it |

## Goals

| Goal | How they measure it |
|---|---|
| Listed by the launch date | approved on the first submission; days from the first build to the listing |
| Users reach the product from the chat | tool calls and users per client in the first weeks |
| The app brings business | conversion at each step, as iAhorro's handoff from the simulation to an advisor |

## Value proposition

**Get your MCP app approved in ChatGPT and Claude on the first submission, with the checks the reviewer runs and the pack the reviewer reads.** It leads here because the first listing is the date this segment works to; segment B already passed it, and segment C buys for more than one app.

## Current alternatives

<!-- source: https://3minapi.com/blog/getting-listed-claude-connectors · https://www.docket.io/blog/inside-the-build-creating-dockets-chatgpt-app-on-mcp · https://alpic.ai/solutions/build/studio -->
| Alternative | What it looks like here | What we answer |
|---|---|---|
| Do nothing | the server is added to Claude as a custom connector, which needs no review, and the ChatGPT listing waits | a custom connector reaches the users who add it by hand; the store is where users find the app, and the checks shorten its review |
| Do it yourself | the official SDK, its own OAuth, the guidelines read by hand and a resubmission after each rejection | the checks run before the submission, and the pack is written from the server |
| Allocate budget | an agency, Alpic's Studio, or an investor's contact at the store, which "fast-track[ed] review significantly" for Docket | the team keeps its server and every release after the launch, with forward-deployed experts on Enterprise |

## Barriers

<!-- source: https://3minapi.com/blog/building-chatgpt-app-with-apps-sdk · https://claude.com/docs/connectors/building/review-criteria · https://developers.openai.com/plugins/deploy/app-review -->
- **The team thinks hosting is solved.** The builders who wrote about their first listing "intentionally left out anything tied to a specific cloud": the pain they name is the review, and hosting is the part of Manufact they do not ask for.
- **The store explains little.** A rejection says that test cases failed and names none, so a buyer doubts that a check can predict the reviewer.
- **Claude can wait.** Every passing submission lists as a Community connector by default, so ChatGPT is the gate and Claude a later step.
- **European data residency.** OpenAI cannot review MCP servers from projects with EU data residency, a block that no publishing check removes.

## Buying process

| Item | Value |
|---|---|
| Who signs | the founder or the CTO; the product and tech lead in a consumer brand |
| Budget | a card on Pay as you go or Pro, or the startup programme; an Enterprise contract where a brand wants the team's help |
| Sales cycle | [HYPOTHESIS] one to six weeks, longer when the launch has no date |
| Way in | the engineer who built the server, the week the first rejection arrives |
| Owner after the signature | the engineer who built the server |

## Channels

<!-- source: https://manufact.com/leaderboard · https://manufact.com/sitemap.xml · https://www.linkedin.com/in/pietrozullo -->
- **The leaderboard.** A free score on a public server, read when a team checks whether it is ready to submit.
- **The submission guides.** The blog's guides for ChatGPT, Claude, Muse and Grok, found by a team that searches a rejection.
- **The open-source framework.** Teams building on mcp-use meet the cloud in its docs and its CLI.
- **The founders' posts.** Pietro Zullo's how-tos on the store rules, one a week.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria every segment shares, and the segments side by side
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the exclusions of this segment
- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], who decides inside these accounts
- [[01-foundations/02-audience/03-archetypes/champion.md]], who carries the deal inside
- [[01-foundations/02-audience/03-archetypes/decision-maker.md]], who signs
