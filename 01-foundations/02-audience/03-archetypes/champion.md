---
status: emergent
scope: company
description: "Who carries the deal inside and cannot sign it"
last-reviewed: 2026-11-30
tags: [foundations, audience, persona]
related: []
---

# Champion

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/customer-stories · 05-projects/complete-your-brain/history.md -->

**The Champion is the engineer who built or owns the MCP server: they bring Manufact into the company and cannot sign the plan.** The deal needs them because they are the one who meets the rejection, the client that renders blank and the auth flow, and the one who would rebuild it all without Manufact.

## Role at a glance

| Item | Value |
|---|---|
| What they do | connects the repository, runs the checks and the evals, and shows the result to whoever signs |
| What they cannot do | sign Pro or Enterprise, or move a security review |
| Against the Influencer | they run the trial and stake their release on it; the Influencer only recommends |
| Against the End user | they chose the platform; the End user, a QA engineer or a product manager, works in it after |
| Their deadline | the launch date, or the next release a client update threatens |

## Job titles by segment

<!-- source: https://manufact.com/blog/meilleurtaux-mcp-app-launch · https://www.linkedin.com/jobs/view/software-engineer-platform-at-numeral-4476367826 -->
| Segment | Who holds it | Becomes the owner after the signature |
|---|---|---|
| A. The first listing | Software Engineer, AI Engineer, Founding Engineer; the tech lead, as Meilleurtaux's | yes |
| B. Every release after | Senior Software Engineer, Developer Platform; Software Engineer, Platform | yes |
| C. MCP across the company | the tech lead of the first team, or the head of the developer platform | the head of the developer platform |

## Motivations and fears

| Item | Value |
|---|---|
| How they work | in the terminal and a coding agent; they judge a tool by whether it deploys their server unchanged |
| How they measure success | the server live in the stores, the releases that pass, the errors per tool; "does it run my framework?" |
| Winning looks like | approved on the first submission, and a client update caught in CI before users saw it |
| Looks bad if | a rejection after they said it was ready; a tool broken in a client nobody tested |
| What they believe and cannot say | [HYPOTHESIS] the review is a chore below their job, and they would rather not own the store relationship |
| Risk appetite | early: they adopt open-source tools first and want a peer's server as proof |

## Pain points by segment

| Segment | The pain | How they say it | Deeper truth |
|---|---|---|---|
| A. The first listing | the review round trip | "Once rejected, you wait roughly two more weeks for the next review." | the rejection names no failing test |
| B. Every release after | a suite per client | "hand-built test suites the team would have to rewrite whenever a client changed" | each client behaves differently and changes alone |
| C. MCP across the company | a second team rebuilding the first team's stack | [HYPOTHESIS] "we already solved auth once" | nobody owns the standard |

## Buying criteria

| What moves them | What puts them off |
|---|---|
| a server deployed unchanged, from any framework | a framework they must adopt to deploy |
| the checks named by the store's own rules | a check that cannot say what the reviewer will test |
| tests run in the real clients, with a fix prompt | another dashboard to read with no action in it |
| an open-source tool they already use from the same team | a closed platform with no CLI and no API |

## Engagement approach

| Segment | How to talk to them |
|---|---|
| A. The first listing | start from their last rejection or their launch date, and run the checks on their server in the call |
| B. Every release after | start from the client that broke last, and run one eval across clients on their server |
| C. MCP across the company | start from the second team asking for a server, and show the first team's setup as the template |

In every segment: in their tools, on their server, with the protocol named exactly.

## Deal risks

**The Champion stops a deal by building it themselves, because the server already works.**

| Segment | What it looks like |
|---|---|
| A. The first listing | "it's approved now", and the platform loses its moment once the listing is in |
| B. Every release after | a split of the server per surface, built in house in place of evals |
| C. MCP across the company | a gateway the platform team already runs, extended in house |

## Related documents

- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], every role in the purchase and how they move together
- [[01-foundations/02-audience/03-archetypes/decision-maker.md]], who the Champion builds the case for
- [[01-foundations/02-audience/03-archetypes/end-user.md]], who uses what the Champion brought in
- `01-foundations/02-audience/02-segments/`, the segments the rows follow
