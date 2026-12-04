---
status: emergent
scope: company
description: "The path a prospect walks, from first sight to the buy"
last-reviewed: 2026-11-30
tags: [gtm, playbook]
related: []
id: prospect-experience-design
---

# Prospect experience

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/index.md · 05-projects/complete-your-brain/history.md -->

**The path a prospect walks, from the first post or score they see to Pro or an Enterprise contract, with what Manufact sees and gives at each moment.** The moments are set in advance so that every approach maps onto one, and a prospect skips some, repeats others and comes back.

[HYPOTHESIS] Our reading, built on the channels Manufact runs: the founders' and the company's LinkedIn, X, the blog and the docs, the leaderboard, the open-source repositories, the Free plan, events and launches on Product Hunt and Hacker News, and no paid ads.

## Rules of the sequence

- **A direct touch never arrives from nowhere.** It lands only after the indirect ones have built familiarity. The cold email is warm because the experience preceded it.
- **Each touch escalates.** No touchpoint repeats what a prior one said. *Just checking in* is not a touchpoint.
- **The stage gates which touch may fire.** A direct touch at Aware burns the account, and the score of the awareness stages says whether the account is past that.

## TOFU, first contact

### Sees a post on the store rules

| Item | Value |
|---|---|
| What they think | "Is that why our submission would get rejected?" |
| What they do | reads a founder's numbered post on a store's rules on LinkedIn |
| What we see | a like or a comment, or nothing |
| How we show up | Pietro Zullo's how-to posts, one a week |
| What we give them | the submission guide for that store on the blog |

### Searches a rejection

| Item | Value |
|---|---|
| What they think | "What does this rejection actually mean?" |
| What they do | searches the rejection text and lands on a guide |
| What we see | a blog visit, or nothing |
| How we show up | the submission guides for ChatGPT, Claude, Muse, Grok and Cursor |
| What we give them | the guide and a link to run the checks |

### Asks an AI assistant

| Item | Value |
|---|---|
| What they think | "Where do people host and test MCP servers?" |
| What they do | asks ChatGPT or Claude, which read Manufact's `llms.txt`, or meets the Manufact plugin in the store |
| What we see | nothing, until the plugin is installed |
| How we show up | the `llms.txt`, the Markdown pages and the Manufact plugin in the stores |
| What we give them | the onboarding prompt |

### Hears from a peer

| Item | Value |
|---|---|
| What they think | "Who did your MCP app?" |
| What they do | asks a founder in their batch or at an event |
| What we see | nothing |
| How we show up | the customers' own posts, as Wave by Vento's |
| What we give them | the customer story of their kind |

### Sees the leaderboard

| Item | Value |
|---|---|
| What they think | "How does our server rank against our rivals?" |
| What they do | looks up their own server or a rival's on the leaderboard |
| What we see | a scan, and a server claimed if they sign in |
| How we show up | the leaderboard and the founders' posts on its numbers |
| What we give them | the MCP Quality Score |

## MOFU, research and trial

### Scores their own server

| Item | Value |
|---|---|
| What they think | "What would we have to fix?" |
| What they do | enters their server's URL on the leaderboard |
| What we see | the scan and the domain |
| How we show up | the score with fix prompts |
| What we give them | the report and the fixes |

### Builds with the open-source tools

| Item | Value |
|---|---|
| What they think | "Will this framework save us the plumbing?" |
| What they do | runs `npx create-mcp-use-app` and the Inspector |
| What we see | downloads and GitHub stars, never the account |
| How we show up | the mcp-use docs and the Discord |
| What we give them | the SDK, the Inspector, the templates |

### Deploys on the Free plan

| Item | Value |
|---|---|
| What they think | "Can I get this online today?" |
| What they do | pushes the server or pastes the onboarding prompt |
| What we see | a signup, a deploy, the first tool calls |
| How we show up | the dashboard's first-run path |
| What we give them | the Free plan and a hosted endpoint |

### Runs the checks

| Item | Value |
|---|---|
| What they think | "What will the reviewer stop on?" |
| What they do | runs the publishing checks on the preview |
| What we see | the checklist run and its findings |
| How we show up | the findings with fixes |
| What we give them | What the ChatGPT reviewer will reject in your server |

### Checks the alternatives

| Item | Value |
|---|---|
| What they think | "Is this different from Alpic, or from hosting on Vercel?" |
| What they do | reads the compare page and the roundups of MCP hosting |
| What we see | a visit to /compare, or nothing |
| How we show up | the compare page and the benchmark post |
| What we give them | the compare page, and the evals no host in the roundup runs inside the clients |

### Reads the pricing

| Item | Value |
|---|---|
| What they think | "What does credits mean on the pricing page?" |
| What they do | reads the plans and the usage card |
| What we see | a visit to /pricing |
| How we show up | the pricing page and its FAQ |
| What we give them | the plans, the spending limit and the startup programme |

### Hears from Manufact first

| Item | Value |
|---|---|
| What they think | "How did they know we were building this?" |
| What they do | reads a message tied to their scan, their signup or their launch |
| What we see | the reply, or nothing |
| How we show up | a founder or the sales development representative, within a day of the signal |
| What we give them | One tool, three clients, one call |

### Decides to talk

| Item | Value |
|---|---|
| What they think | "Worth thirty minutes before we submit." |
| What they do | books a call from the site |
| What we see | a booked call |
| How we show up | "Book a call", and "Talk to an engineer" for Enterprise |
| What we give them | Your endpoint tested with you before the reviewers see it |

## BOFU, the decision

### The first call

| Item | Value |
|---|---|
| What they think | "Will it run our server as it is?" |
| What they do | shows their server and their launch date |
| What we see | [HYPOTHESIS] a deal opened at its first stage in the CRM |
| How we show up | a founder or an engineer, on their server |
| What we give them | the checks and one eval run live |

### The CTO or security joins

| Item | Value |
|---|---|
| What they think | "Where does it run, and who holds our tokens?" |
| What they do | asks for the security answers and the plan |
| What we see | [HYPOTHESIS] the deal at evaluation |
| How we show up | an engineer with the trust centre |
| What we give them | the SOC 2 and ISO 27001 status, the regions, the self-hosting option |

### The champion's choice

| Item | Value |
|---|---|
| What they think | "This is the one I will put my release on." |
| What they do | deploys the real server and adds the evals to CI |
| What we see | usage on the account after the call, the only trace of a choice made where Manufact cannot see |
| How we show up | support in the shared channel |
| What we give them | the eval suite set up with them |

### The evaluation inside

| Item | Value |
|---|---|
| What they think | "Can we forecast what this costs as calls grow?" |
| What they do | compares the usage to the build in house |
| What we see | nothing; afterwards, a request for a quote or a spending limit set |
| How we show up | a usage forecast from their own traffic |
| What we give them | the pricing with the startup discount or an Enterprise proposal |

### The decision

| Item | Value |
|---|---|
| What they think | "Ship it." |
| What they do | upgrades to Pro, or signs Enterprise |
| What we see | [HYPOTHESIS] the deal at won, the plan in billing |
| How we show up | the forward-deployed experts on Enterprise |
| What we give them | the onboarding and the first submission together |

## Related documents

- [[02-wiki/01-product-marketing/01-context/01-messaging/buyer-journey.md]], how well the prospect knows their own problem at each stage
- [[02-wiki/04-revenue-operations/01-context/02-scoring/awareness-stages.md]], the stage score that gates which touch may fire
- [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]], the wedges given at each moment
- [[02-wiki/02-demand-generation/01-context/04-content/funnel.md]], what the content asks at each stage
- [[01-foundations/02-audience/03-archetypes/champion.md]], what the champion fears and needs to say yes
- [[02-wiki/03-sales-enablement/01-context/05-collaterals/sales-deck-outline.md]], the deck sent after the first call

<!-- CTA -->
---

## Want this path drawn from what your buyers did?

The moments above are read from the channels you run. Your CRM, your site analytics and your inbox record which moments the buyers who signed went through, and where the others stopped.

gaja reads those records and rewrites the path from the buyers who signed. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
