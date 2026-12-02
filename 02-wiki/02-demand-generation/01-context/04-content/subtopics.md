---
status: emergent
scope: company
description: "Three subtopics per pillar, each a claim with angles"
last-reviewed: 2026-11-30
tags: [content]
related: []
---

# Subtopics

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://www.linkedin.com/in/pietrozullo · 05-projects/complete-your-brain/history.md -->

**A subtopic is the unit a post is assigned to, and each one sits under one of the [[02-wiki/02-demand-generation/01-context/04-content/pillars.md]].** All nine come from claims the company and its founders already make in what they publish.

The angles under each subtopic show its direction.

## P1: From working server to listed app

### 1.1: A rejection that a checklist would have caught

<!-- source: https://manufact.com/blog/predictleads-mcp-marketplace-review · https://www.linkedin.com/in/pietrozullo -->
Store reviewers reject a submission on details a check can find before it is sent: a missing output schema, a response too large for the client, a tool hint typed as a string. Each blind round trip costs weeks, because the review is done by hand and the rejection explains little. Once the checks run before the submission, the app goes in on the first try.

**Angles**:

- the rejection reasons that come back most often, one by one
- a tool hint set to "true" as a string where a boolean is expected
- what PredictLeads' checks found before it submitted
- Muse's three-step submission, step by step

### 1.2: It works in one client and fails in another

<!-- source: https://manufact.com/blog/alpha-vantage · https://www.linkedin.com/in/pietrozullo -->
Each client handles tools its own way, so a server tested in the Inspector alone ships broken somewhere. The share of servers listed differs by client, 69% in Claude against 33% in ChatGPT on the leaderboard, and each client changes on its own schedule. A team that tests in every client finds the failure before its users do.

**Angles**:

- the Inspector works, ChatGPT and Claude fail: why
- Codex retrying around two server bugs
- where the servers on the leaderboard are listed, client by client
- the hand-built test suites Alpha Vantage would have rewritten for each client

### 1.3: The building is a prompt, the maintenance is the job

<!-- source: https://www.linkedin.com/company/mcp-use/ · https://manufact.com/blog/agentmail-mcp-server-case-study -->
"The problem with MCP is not the building. That's a prompt to Codex. It's the maintenance." Auth, sessions, secrets and scaling for a protocol that changes every quarter are what a team carries after the first version. AgentMail counted the in-house build at a quarter of a ten-person team's engineering time.

**Angles**:

- build against buy, with AgentMail's count
- what the protocol changed this quarter, and what it broke
- the auth flow Claude requires before it connects
- the maintenance list of one MCP server for one year

## P2: Every release, shipped, tested and measured

### 2.1: The listing as engineering work

<!-- source: https://manufact.com/platform/publishing-checks · https://manufact.com/blog/iahorro-mcp-app-launch -->
A store listing has a specification: six categories of checks mapped to each store, then a pack of listing copy, screenshots and reviewer test cases. Treated as engineering work, it ships in days: iAhorro's app went into the store on the first try four working days after its first build.

**Angles**:

- iAhorro, from first build to the store in four days
- the submission pack, field by field
- the ChatGPT pack against the Claude one
- Skills over MCP as a publishing check

### 2.2: Tests where the users are, gated in CI

<!-- source: https://manufact.com/platform/cross-client-testing · https://www.linkedin.com/in/pietrozullo -->
An MCP server is tested where its users run it, in ChatGPT, Claude and the coding agents, and judged on the rendered app, never on a unit test alone. A suite that gates the merge stops a regression in one client before it reaches a listing.

**Angles**:

- how to test an MCP server across coding agents, in five steps
- a fix prompt from a failed eval, pasted into the coding agent
- the 70% passing threshold, and when to raise it
- the release that an eval blocked

### 2.3: Who uses your MCP, and what they asked

<!-- source: https://www.linkedin.com/in/pietrozullo · https://manufact.com/blog/wave-by-vento-conference-mcp-server -->
"With MCP you get to see the tools being called, but not the conversation that led to them." Tool calls say what ran; the goals read from each trace and the feedback sent from the chat say what the user wanted. Wave by Vento's conference server took 32,223 calls from 784 users across ChatGPT, Claude and Codex.

**Angles**:

- Wave by Vento's calls, client by client
- a `send_feedback` tool, and what users wrote into it
- the leaderboard score, and what moves it
- the goals behind a week of traces

## P3: The mcp-use team, in the open

### 3.1: Open source first, the company followed

<!-- source: https://manufact.com/company · https://manufact.com/blog/10000-github-stars -->
Developers adopted mcp-use before there was a company, and the cloud came when they asked how to ship what they had built. The framework stays open source and the platform does not require it, which keeps the team close to the developers who write MCP servers.

**Angles**:

- the road to 10,000 GitHub stars, commit by commit
- why the framework stays open source
- the question developers asked that became the cloud
- renaming mcp-use to Manufact

### 3.2: The running count of tool calls

<!-- source: https://www.linkedin.com/in/luigipederzani -->
Manufact publishes its traffic every month: 368,451 tool calls in June, 39,134,980 in October, past 100 million in November, and "Next stop, 1 Billion". The count shows how fast agents are using MCP servers in production, and on whose platform.

**Angles**:

- the count, month by month
- the busiest day of one customer
- what a billion tool calls a month would take
- the share of servers that ship an MCP App

### 3.3: Close to the protocol

<!-- source: https://manufact.com/company · https://manufact.com/events -->
The team works beside the MCP maintainers and the teams at Anthropic, OpenAI and Cursor, and runs the events where builders meet: a hackathon at Y Combinator, the MCP's second birthday, weekly breakfasts in San Francisco. What the protocol changes reaches its posts first.

**Angles**:

- the hackathon at Y Combinator, and the track most builders picked
- the MCP's second birthday party
- what the maintainers changed this quarter
- Agents and Bagels, every week in San Francisco

## Related documents

- [[02-wiki/02-demand-generation/01-context/04-content/pillars.md]], the three themes and each founder's viewpoint
- [[02-wiki/02-demand-generation/01-context/04-content/formats-storytelling.md]] and [[02-wiki/02-demand-generation/01-context/04-content/formats-non-narrative.md]], the shape a post on an angle takes
- [[02-wiki/02-demand-generation/01-context/04-content/hooks.md]], the first lines of the post

<!-- CTA -->
---

## Want the angles your buyers respond to?

This brain ships three subtopics per pillar, read from what you publish. gaja reads your calls and hands back the subtopics and angles your buyers raise, each filed under its pillar. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
