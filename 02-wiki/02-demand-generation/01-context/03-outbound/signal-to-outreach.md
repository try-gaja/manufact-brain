---
status: emergent
scope: company
description: "How each signal is said in an email or a DM"
last-reviewed: 2026-11-30
tags: [gtm, signals]
related: []
---

# Signal to outreach

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/blog/predictleads-mcp-marketplace-review · 05-projects/complete-your-brain/history.md -->

**Signal to outreach is how a signal is spoken about in an email or a DM: for each kind of signal, the wedge it opens, the pain behind it and the angles that say it.**

An angle states what usually happens on a team like theirs, and the signal stays inside the sentence. No line here is sent as written: an angle goes into a template of [[02-wiki/02-demand-generation/01-context/03-outbound/email-frameworks.md]] or [[02-wiki/02-demand-generation/01-context/03-outbound/dm-frameworks.md]], and the template is adapted to the account. The signals are those of [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], and the wedges those of [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]. The signal picks the wedge. Where the account shows no signal, or only signals nobody has verified, the wedge is the one whose For whom field names the persona we are writing to.

[HYPOTHESIS] The pains and the angles are our reading, from the problem page, the segment pages and the builders' own accounts of their first listing.

## Job descriptions

### An engineer hired to build the MCP server

- **Signals**: an engineer hired to "build and evolve our public API and MCP server" · a product manager for API and MCP strategy
- **Wedge**: What the ChatGPT reviewer will reject in your server
- **Pain**: the server is about to exist, and the team will meet the store's review for the first time with nobody who has been through it.
- **Angles**
  - "When a team opens a role to build its MCP server, the first listing usually takes longer than the build: the review is where the weeks go."
  - "Teams hiring for MCP work tend to learn the ChatGPT reviewer's rules one rejection at a time, about two weeks each."
  - "It may be early for you, but the teams that list fastest seem to run the store's checks before the first submission."

### A partner manager for the AI stores

- **Signals**: a "Partner Manager, AI Ecosystems" · a job ad that names app store or plugin submissions
- **Wedge**: Your endpoint tested with you before the reviewers see it
- **Pain**: the store relationship now has an owner, and that owner cannot see what the reviewer will test on the server.
- **Angles**
  - "When a company hires someone to own the app stores, the review usually stalls on details only the server shows."
  - "Partner teams at this stage tend to chase a reviewer's feedback that names no failing test."
  - "Probably the hardest part of the role in its first quarter is a rejection nobody on the team can read."

## Public sources

### A server built and not listed

- **Signals**: a public MCP server in no store directory · a docs page "Connect to Claude" with a custom connector URL
- **Wedge**: What the ChatGPT reviewer will reject in your server
- **Pain**: the server works for those who add it by hand, and the users who browse the stores never find it.
- **Angles**
  - "A server added as a custom connector usually works end to end, and the listing waits because the review looks like a project of its own."
  - "Teams with a working server and no listing tend to be one checklist away from submitting."
  - "It may be deliberate, but most of the users who would call this server look for it in the directory."

### A low quality score

- **Signals**: a server on the leaderboard below 70 out of 100
- **Wedge**: the MCP Quality Score, from What Manufact gives away
- **Pain**: tool descriptions and definitions that a model reads badly, which is also what a reviewer reads first.
- **Angles**
  - "A score in the sixties usually comes from tool descriptions written for people, which models read differently."
  - "Servers at this score tend to lose on tool documentation and definitions, the two parts a reviewer reads first."
  - "The fixes behind a score like this are often a prompt away for a coding agent."

### A client that broke

- **Signals**: an issue on the MCP Apps repository about a widget blank in one client · a user report of a tool failing in one client
- **Wedge**: One tool, three clients, one call
- **Pain**: the app works in one client and fails in another, and the team finds out from a user.
- **Angles**
  - "A widget that renders in ChatGPT and comes up blank in Claude usually shows no error, which is why it reaches users first."
  - "Teams listed in two clients tend to test in the one they built for."
  - "Probably the cheapest fix is the one found before the merge, in the client nobody opened."

### A founder talking about agents

- **Signals**: a founder's post about agents using the product, MCP or a store review
- **Wedge**: Your endpoint tested with you before the reviewers see it
- **Pain**: the founder has made the AI channel public, and the date now depends on a review they do not control.
- **Angles**
  - "Once a founder talks about agents using the product, the ChatGPT app usually gets a date, and the review decides it."
  - "Companies at this point tend to submit once, learn the rules from the rejection, and submit again."
  - "It may help to have someone who has been through the review test the endpoint before it goes in."

## Company events

### A round that names agents

- **Signals**: a funding round whose release names agents or AI clients
- **Wedge**: The Free plan
- **Pain**: the money is for a channel the team has not shipped to yet, and hosting is the first thing it would build.
- **Angles**
  - "After a round that names agents, the first MCP server usually ships on whatever cloud the team already uses, and the store work starts after."
  - "Teams at this stage tend to build hosting for a channel still unproven."
  - "A server live from a push, on the free plan, may be the cheapest way to test the channel the round was raised for."

### A launch announced for ChatGPT

- **Signals**: "Available in ChatGPT" or "coming soon to ChatGPT" on the site · a launch announced in the press
- **Wedge**: What the ChatGPT reviewer will reject in your server
- **Pain**: the date is public and the review is ahead.
- **Angles**
  - "Once a ChatGPT launch is announced, the date usually depends on the first review more than on the build."
  - "Teams with a public date tend to submit early and plan for one rejection."
  - "The rejections we see most come from tool hints, schemas and response sizes a check finds in minutes."

### A new client or a new store

- **Signals**: a store opens a new marketplace, such as Grok or Muse · a client release that changes how it renders apps
- **Wedge**: One tool, three clients, one call
- **Pain**: every listed app has a new client to work in, tested by nobody yet.
- **Angles**
  - "When a client changes how it renders apps, the listed apps that break usually find out from their users."
  - "Teams listed before the change tend to assume it still works."
  - "One task run in each client may be enough to know."

## Our own surfaces

### A scan or a signup from the account

- **Signals**: a scan of the account's server on the leaderboard · a Free plan signup from its domain · an eval run that fails in one client
- **Wedge**: One tool, three clients, one call
- **Pain**: someone at the account is checking the server and has seen part of the picture.
- **Angles**
  - "Teams that score their server usually want to know next whether it works in each client, beyond what the score reads."
  - "A first eval that fails in one client tends to be the start of a list."
  - "It may be worth thirty minutes to run your main task in three clients together."

### An event or a hackathon

- **Signals**: an attendee at an MCP event · a builder at a hackathon track
- **Wedge**: The Free plan, and Manufact for Startups where the company raised under $2M
- **Pain**: a server built in a weekend, still on a laptop, with no plan to ship it.
- **Angles**
  - "Servers built at a hackathon usually stay on the laptop because shipping them is a second project."
  - "Builders at this stage tend to need an endpoint more than a framework."
  - "Probably the shortest path is the free plan and a push."

## Related documents

- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the signals each section groups
- [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]], the wedges each section opens, and the persona each one fits
- [[01-foundations/01-identity/problem.md]], the pain the signals point to
- [[02-wiki/02-demand-generation/01-context/03-outbound/outreach-guidelines.md]], the rules every angle is written against
- [[02-wiki/02-demand-generation/01-context/03-outbound/email-frameworks.md]] and [[02-wiki/02-demand-generation/01-context/03-outbound/dm-frameworks.md]], the templates an angle goes into

<!-- CTA -->
---

## Want the angles rewritten from what got answered?

The angles above are our reading of your market. The ones worth keeping come out of your own sends: which angle got a reply, on which signal, from which persona.

gaja runs the audit of your sequencer or your Gmail: which emails got a reply, what they have in common, and the angles of this page rewritten from them. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
