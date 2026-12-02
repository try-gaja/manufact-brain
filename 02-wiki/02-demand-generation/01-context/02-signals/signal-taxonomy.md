---
status: emergent
scope: company
description: "The signals that say an account can buy now, by pattern"
last-reviewed: 2026-11-30
tags: [gtm, signals]
related: []
---

# Signal taxonomy

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/customer-stories · 05-projects/complete-your-brain/history.md -->

**An account has a reason to buy Manufact now when it ships or plans an MCP server and meets a store, a client or a second team for the first time; each signal below carries its pattern and the place it is read.** [HYPOTHESIS] Our reading from the ICP, the customers, the job ads and the store rules.

## Signal patterns

Every signal carries its pattern, because the pattern says which hypothesis the signal supports.

| Pattern | What it is | The hypothesis it carries |
|---|---|---|
| **Change** | something recently changed: a new hire, funding, a market entry, a tool adopted | this change has created a problem they are actively trying to solve |
| **Gap** | something missing or misaligned, readable from the stack or from what is absent | this gap is costing them and they may not have named it yet |
| **Behavior** | the account has acted: engaged with content, visited pages, commented on the problem space | they are actively thinking about this right now |
| **Trajectory** | stage, hiring pattern and stack combine into a predictable inflection point | a known problem arrives at this stage and they are about to hit it |

## Signal combinations

A signal anybody can buy is a commodity: everybody buys the same funding and hiring feeds and writes on the same day, so a hire or a round on its own tells us what every competitor also sees. A signal enters as part of a combination: two or more data points that live in different systems and that no single tool surfaces together. A bought signal paired with one only we hold is the one competitors cannot see.

| Bought signal | Own signal | Why the pair works |
|---|---|---|
| a job ad for an engineer to "build and evolve our public API and MCP server" | a scan of the company's server on the leaderboard by someone at the company | the hire is the plan, the scan says the server exists and its owner is checking it |
| a funding round in the last 90 days | a signup on the Free plan from the company's domain | money for a channel, and an engineer already trying the platform |
| a listing in the ChatGPT directory | an eval run on the Free plan that fails in Claude | the app is live and already breaking in a second client |
| a launch announced for ChatGPT | a visit to the publishing checks or the submission guide pages | a date set, and the team reading what the reviewer asks |
| a "Partner Manager, AI Ecosystems" job ad | attendance at an MCP event or a hackathon | the company now staffs the stores, and its people come to us |

## Signals on every segment

### Job descriptions

<!-- source: https://www.linkedin.com/jobs/view/software-engineer-platform-at-numeral-4476367826 · https://job-boards.greenhouse.io/apolloio/jobs/6178932004 · https://www.linkedin.com/jobs/view/principal-product-manager-mailchimp-api-mcp-strategy-at-intuit-4463698814 -->
| Signal | Pattern | Where it is read |
|---|---|---|
| an engineer hired to "build and evolve our public API and MCP server" | Change | the company's job board and LinkedIn jobs, searched for "MCP server" |
| a product manager for "API & MCP strategy" or the developer platform | Change | LinkedIn jobs, product titles naming MCP |
| a "Partner Manager, AI Ecosystems" who owns "app store/plugin submissions" | Change | LinkedIn jobs and Greenhouse, partnerships titles |

### Public repositories

<!-- source: https://manufact.com/leaderboard · https://github.com/modelcontextprotocol/ext-apps -->
| Signal | Pattern | Where it is read |
|---|---|---|
| an MCP server in the company's GitHub organisation | Trajectory | a GitHub search for "mcp" or `@modelcontextprotocol/sdk` in the organisation |
| a server scored on the leaderboard below 70 out of 100 | Gap | manufact.com/leaderboard, by the company's domain |
| an issue opened on the MCP Apps repository about a widget blank in one client | Behavior | github.com/modelcontextprotocol/ext-apps issues, by the author's employer |

### The site and the LinkedIn page

| Signal | Pattern | Where it is read |
|---|---|---|
| a docs page "Connect to Claude" with a custom connector URL and no directory listing | Gap | the company's docs, beside the Claude and ChatGPT directories |
| "Available in ChatGPT" or "coming soon to ChatGPT" on the site | Change | the home page and the product pages |
| a founder's post about MCP, an app store review or agents using the product | Behavior | the founders' LinkedIn posts |

### Company events

| Signal | Pattern | Where it is read |
|---|---|---|
| a funding round whose release names agents or AI clients | Change | a funding database and the press page |
| a store opening a new marketplace, such as Grok or Muse | Trajectory | the stores' announcements; every listed company has a new client to test |
| a new client release that changes how it renders apps | Trajectory | the clients' changelogs; every listed app may break |

## The first listing signals

Segment: [[01-foundations/02-audience/02-segments/01-the-first-listing.md]]

| Signal | Pattern | Where it is read |
|---|---|---|
| a public MCP server that is in no store directory | Gap | the leaderboard or GitHub, against the ChatGPT and Claude directories |
| a widget or `openai/` metadata in the repository and no listing | Trajectory | the repository's code |
| a rejection talked about in public | Behavior | the OpenAI developer forum, the MCP communities, the founders' posts |

### Proprietary combinations

| Combination | Why it works |
|---|---|
| a public server with no listing + a leaderboard scan from the company | the server is ready and its owner is checking it, from our leaderboard and the directories |
| a launch date announced + a Free plan signup | a deadline and a trial, from the press and our product |

## Every release after signals

Segment: [[01-foundations/02-audience/02-segments/02-every-release-after.md]]

| Signal | Pattern | Where it is read |
|---|---|---|
| a listing in both the ChatGPT and the Claude directory | Trajectory | the two directories |
| weekly releases of the server's tools | Behavior | the repository's commits and release notes |
| a user report of a tool failing in one client | Gap | the company's GitHub issues and community channels |

### Proprietary combinations

| Combination | Why it works |
|---|---|
| a listing in two directories + an eval failing in one client on our platform | the listing is at risk and we saw it first, from the directories and our product |
| a client release + a drop in the account's tool calls on our analytics | the update broke something, from the changelog and our data |

## MCP across the company signals

Segment: [[01-foundations/02-audience/02-segments/03-mcp-across-the-company.md]]

| Signal | Pattern | Where it is read |
|---|---|---|
| two or more MCP servers from different product lines | Trajectory | the directories, the leaderboard and GitHub |
| a head of AI platform or developer platform hired | Change | LinkedIn, by title |
| ChatGPT Enterprise or Claude Enterprise rolled out to employees | Change | the company's press and its engineering blog |

### Proprietary combinations

| Combination | Why it works |
|---|---|
| a second server on the leaderboard + the first team already on Manufact | the second team is the expansion, from our leaderboard and our accounts |
| a security hire + an Enterprise page visit from the domain | security now has a seat, and someone is reading our answers to it |

## Related documents

- [[02-wiki/03-sales-enablement/01-context/01-sales-process/qualification.md]], the critical event these signals point to
- [[02-wiki/02-demand-generation/01-context/02-signals/buying-triggers.md]], the same kind of event as buyers told it on calls
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-library.md]], what can be observed about any company before it is tied to a segment
- [[01-foundations/02-audience/01-icp/icp.md]], the segments each section follows
- [[02-wiki/02-demand-generation/01-context/03-outbound/signal-to-outreach.md]], the outreach each signal opens

<!-- CTA -->
---

## Want your own signal set?

The patterns above are read from your site and your market. The signals worth watching are the ones your won accounts showed in public before they bought.

gaja reads your closed-won and closed-lost deals, finds what the winners had in common before the first call, and checks those signals on every account in your CRM. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
