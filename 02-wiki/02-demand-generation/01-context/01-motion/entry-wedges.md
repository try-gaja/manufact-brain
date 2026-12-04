---
status: emergent
scope: company
description: "Deliverables a prospect would feel stupid refusing"
last-reviewed: 2026-11-30
tags: [gtm, playbook]
related: []
---

# Entry wedges

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/leaderboard · 05-projects/complete-your-brain/history.md -->

**A deal at Manufact starts on the prospect's own MCP server: a check, a score or an eval run on it, or a free plan and the open-source tools a developer picks up alone.** Custom wedges cost an engineer's hour on one account, standard wedges cost nothing per account. Manufact pays for no ad on Meta or LinkedIn: its giveaways reach buyers through the leaderboard, the framework and its founders' posts.

## Custom wedges, made for one account

[HYPOTHESIS] The first and the third are our reading, built from the publishing checks and the evals; the second is Manufact's own offer.

### What the ChatGPT reviewer will reject in your server

| Item | Value |
|---|---|
| What it is | Manufact runs its publishing checks on the prospect's public MCP server and hands back each finding mapped to the ChatGPT and Claude rule it breaks, with the fix |
| For whom | [[01-foundations/02-audience/02-segments/01-the-first-listing.md\|A. The first listing]]: the engineer with a server and no listing, the week before a submission |
| Why saying no feels stupid | it needs only the server's public URL, runs without calling the tools, and finds what a rejection would cost two weeks to learn |
| What is handed back | the findings by category, protocol, tool conformance, security, metadata, domain and assets, each with the store rule and a fix prompt for the coding agent |
| The gap it leaves open | the submission pack, the live checks inside ChatGPT and Claude, and the same checks on every release after: Pro |
| What it costs us | one checklist run, $0.90 at list price, and twenty minutes of an engineer to read it with them |

### Your endpoint tested with you before the reviewers see it

<!-- source: https://www.linkedin.com/in/pietrozullo -->
| Item | Value |
|---|---|
| What it is | a founder tests the prospect's endpoint with them on a call before a store submission: "I'm happy to test your endpoint with you before the reviewers do" |
| For whom | A. The first listing: a team partway through a ChatGPT, Claude or Muse submission |
| Why saying no feels stupid | an hour of the people who wrote the submission guides, on their own endpoint, for free |
| What is handed back | the test run and the list of what the reviewer would stop on |
| The gap it leaves open | running those tests on every release without the founder: the evals and the checks in CI |
| What it costs us | an hour of a founder per account |

### One tool, three clients, one call

| Item | Value |
|---|---|
| What it is | [HYPOTHESIS] one task the prospect's users run, written as an eval and run on their server in ChatGPT, Claude and Codex while they watch |
| For whom | [[01-foundations/02-audience/02-segments/02-every-release-after.md\|B. Every release after]]: the engineer who owns a listed server, after a client update |
| Why saying no feels stupid | it shows in minutes whether their app works in the clients they never tested by hand |
| What is handed back | a pass or a fail per client and model, the screenshot of the rendered app and a fix prompt for each failure |
| The gap it leaves open | the whole suite on every merge, gated in CI: Pro |
| What it costs us | a few eval runs, from $0.70 each, and thirty minutes of an engineer |

## Standard wedges, the same for everyone

### The Free plan

<!-- source: https://manufact.com/pricing.md -->
| Item | Value |
|---|---|
| What it is | $0 a month with $5 of usage included: one project hosted, the evals, the policy review and the E2E checks, with no card |
| For whom | a developer shipping a first server, at the moment it leaves the laptop |
| Why saying no feels stupid | free, no card, live in under 60 seconds from a push |
| What is handed back | a hosted MCP endpoint with a preview per branch, and the checks run on it |
| The gap it leaves open | a second project, a teammate, more than 30 days of analytics, and the compliance documents: Pay as you go, then Pro |
| What it costs us | the hosting and checks within $5 a month per account; each taker gives an account and a server |

### What Manufact gives away

<!-- source: https://manufact.com/blog/how-to-measure-mcp-server-quality · https://manufact.com/mcp-use · https://manufact.com/prompt.md · https://manufact.com/startups · https://manufact.com/events -->
| Giveaway | What the prospect gives | What is handed back | The question it leaves open | What answers it |
|---|---|---|---|---|
| The MCP Quality Score | a public MCP URL, a sign-in for a server behind OAuth | a score out of 100, a report, fix prompts and a rank on the leaderboard, a YC section included | how to fix what the score found and keep it fixed | the publishing checks and the evals |
| A free month for a posted scorecard | a post of their score that tags Manufact | a free month of a standard plan | what to run once the month ends | Pro |
| The mcp-use SDK | nothing, `npx create-mcp-use-app` | a working typed server or MCP App, MIT licensed | where to host it and how to ship it | Manufact hosting |
| The MCP Inspector | nothing, online or `npx @mcp-use/inspector` | the tools called and the widgets rendered from a browser | whether it works in ChatGPT and Claude, not only in the Inspector | the evals |
| The templates and the Code Builder | a sign-in to build | a deploy-ready server, with auth templates for six identity providers | the production path | hosting and the checks |
| Vibe | a sign-in and a prompt | a ChatGPT app built from a prompt, in beta | the listing and the releases after | the checks and the evals |
| The onboarding prompt | a paste into ChatGPT, Claude or Cursor | a template app deployed and a live endpoint, with no GitHub account | the team's own server | hosting |
| The promo codes PH100 and FIRESHIP100 | a card on Pay as you go | $100 of usage | the plan after the credits | Pro |
| Manufact for Startups | an application, under $2M raised | Pro at 50% off for six months | the price after six months | Pro |
| Events and hackathons | attendance | the team, a track prize, a weekly breakfast in San Francisco | a server built at the event, still to ship | the Free plan, then Pro |
| The WebMCP Inspector extension | an install in Chrome | WebMCP tools tested on any page | the MCP server behind them | hosting and the evals |

## Related documents

- [[02-wiki/02-demand-generation/01-context/03-outbound/signal-to-outreach.md]], which wedge reaches which account, on which signal
- [[02-wiki/02-demand-generation/01-context/01-motion/account-prioritization.md]], the tier each wedge is offered to
- [[02-wiki/02-demand-generation/01-context/01-motion/prospect-experience.md]], the moment each wedge is given
- [[01-foundations/03-offer/packaging.md]], the paid offer each gap leads to

<!-- CTA -->
---

## Want a wedge run on your own company?

gaja runs two of these wedges on your company: an audit of your CRM or of your call archive, and a reading of your site the way an AI agent reads it. The report is yours to keep. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
