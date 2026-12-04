---
status: emergent
scope: company
description: "The situations in which the company gets bought"
last-reviewed: 2026-11-30
tags: [gtm]
related: []
---

# Use cases

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/customer-stories · 05-projects/complete-your-brain/history.md -->

**A use case describes the company and its situation; the selling proposition paired with it describes the person inside that company and what Manufact says to them.** [HYPOTHESIS] Built by us from the customer stories and the segment pages, in the order of the messaging matrix.

## A. The first listing

### Get the first app approved on the first submission

| Field | What it says |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/01-the-first-listing.md\|A. The first listing]], a server built, no listing yet |
| Description | an API or data company, or a consumer brand, has a working MCP server and a launch date for its ChatGPT app |
| Scenario | the engineer reads the store's guidelines, fills the form, submits, and waits about two weeks for a rejection that names no failing test |
| Desired outcomes | the app approved on the first submission, the listing live by the launch date |
| Business drivers | the launch date set by marketing, and users who already ask for the product inside ChatGPT |
| Business impact | weeks of review round trips removed from the launch; iAhorro's app went into the store on the first try, in Manufact's story |
| Complexity | low: the engineer signs up on Free or Pro and runs the checks in a day; the founder or CTO signs |

### Put the server online the day it is ready

| Field | What it says |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/01-the-first-listing.md\|A. The first listing]], a server built, no listing yet |
| Description | a software company has a server running on an engineer's laptop and no hosting for it |
| Scenario | the team plans its own stack on AWS, Azure or GCP: OAuth, sessions, secrets, TLS and scaling, before the first tool call ships |
| Desired outcomes | a production endpoint with auth, a preview per branch and the company's own domain |
| Business drivers | the store requires a hosted endpoint, and the CTO will not staff an unproven channel |
| Business impact | AgentMail's server ran in production a week after it became a paying customer, against an in-house build it put at a quarter of a ten-person team's engineering time |
| Complexity | low: a push deploys; the CTO signs and the team keeps its framework |

### Let the product team test the app before the reviewer

| Field | What it says |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/01-the-first-listing.md\|A. The first listing]], a server built, no listing yet |
| Description | a consumer brand's product managers and QA team own the launch and cannot run an MCP server themselves |
| Scenario | each check waits for an engineer to start the server locally and share a screen |
| Desired outcomes | the product team opens the app from a link and tests it in the clients |
| Business drivers | a launch reviewed by product, QA and the store at once |
| Business impact | / |
| Complexity | medium: a brand signs an Enterprise contract with forward-deployed help, as Meilleurtaux did |

## B. Every release after

### Catch a client's breakage before users do

| Field | What it says |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/02-every-release-after.md\|B. Every release after]], a server live, shipping releases |
| Description | a data provider's server is live in ChatGPT, Claude and the coding agents, and ships changes every week |
| Scenario | after each release an engineer clicks through each client; a widget renders blank in Claude with no error, and a user reports it |
| Desired outcomes | each release tested in every client and model before the merge |
| Business drivers | a client update or a new client added to the list the users run |
| Business impact | the hand-built suites per client retired, as Alpha Vantage replaced its own with Manufact's evals |
| Complexity | medium: the CTO signs Pro, and the team moves hosting or wires a suite into CI |

### Build the next release on what users asked

| Field | What it says |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/02-every-release-after.md\|B. Every release after]], a server live, shipping releases |
| Description | a SaaS company counts tool calls and cannot tell what its users wanted from them |
| Scenario | the product manager reads request logs; more calls might be use, or an agent retrying the same thing |
| Desired outcomes | the goal behind each session, the failures and the feedback from the chat |
| Business drivers | the roadmap review of the AI channel |
| Business impact | / |
| Complexity | low: the analytics come with hosting on every plan |

### Keep the listing safe through every update

| Field | What it says |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/02-every-release-after.md\|B. Every release after]], a server live, shipping releases |
| Description | a listed company changes its tools and fears a release that breaks a store rule |
| Scenario | the team splits one server per surface to keep changes away from review |
| Desired outcomes | the store's rules checked on every update, the listing never at risk |
| Business drivers | a rejection after an update, or a store policy change |
| Business impact | / |
| Complexity | low: the checks run in CI on every plan |

## C. MCP across the company

### Run every team's MCP inside the company's security

| Field | What it says |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/03-mcp-across-the-company.md\|C. MCP across the company]], several teams, under a security review |
| Description | an enterprise has three teams building MCP servers, for customers and for employees, each on its own stack |
| Scenario | security reviews each team's hosting, auth and data residency one by one |
| Desired outcomes | one platform on the company's own cloud, behind SSO, with roles and audit logs |
| Business drivers | the security review of the second team, and an executive asking for MCP in every product |
| Business impact | / |
| Complexity | high: security, procurement and the CTO sign a custom contract, in months |

### Launch the first enterprise app with the framework's makers

| Field | What it says |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/03-mcp-across-the-company.md\|C. MCP across the company]], several teams, under a security review |
| Description | a group with an AI-first plan launches its first app inside ChatGPT for its customers |
| Scenario | the team has never shipped to a store, and the launch is public |
| Desired outcomes | first in its market inside ChatGPT, with weekly reviews of the protocol |
| Business drivers | a strategy to grow through AI channels, announced by the executives |
| Business impact | Meilleurtaux launched the first mortgage app of a French broker inside ChatGPT, connected "in just under two months" by its own release |
| Complexity | high: an Enterprise contract with forward-deployed experts |

### Start each new team from the first team's setup

| Field | What it says |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/03-mcp-across-the-company.md\|C. MCP across the company]], several teams, under a security review |
| Description | the platform team must serve the next teams asking for MCP servers |
| Scenario | each new team rebuilds auth, hosting and tests from nothing |
| Desired outcomes | templates, workspaces and roles that every team starts from |
| Business drivers | the number of teams asking for a server this year |
| Business impact | / |
| Complexity | medium: the head of the developer platform runs it once the contract is signed |

## Related documents

- [[02-wiki/01-product-marketing/01-context/01-messaging/messaging-matrix.md]], the row each case stands behind
- [[02-wiki/01-product-marketing/01-context/01-messaging/user-stories.md]], each case told as a scene
- [[01-foundations/01-identity/problem.md]], the problem every case is an instance of
- [[01-foundations/03-offer/differentiators.md]], why the company wins each case

<!-- CTA -->
---

## Want your use cases written from the customers you won?

gaja writes each use case from a deal you closed, in the words that customer used on the calls, with the go-to-market engineering method we run on our own brain and on the brains we build for our customers. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
