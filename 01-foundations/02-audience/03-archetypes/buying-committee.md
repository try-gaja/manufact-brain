---
status: emergent
scope: company
description: "Who takes part in a purchase, and how they move"
last-reviewed: 2026-11-30
tags: [foundations, audience, persona]
related: []
---

# Buying committee

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/customer-stories · 05-projects/complete-your-brain/history.md -->

**Six roles take part in buying Manufact: the engineer who builds the server carries the deal, the CTO or the founder signs, and security and procurement can stop it as the account grows.** [HYPOTHESIS] The committee is one or two people in a startup going for its first listing, three in a company shipping releases across clients, and five or more in an enterprise, read from the roles the customer stories name and from the Enterprise plan.

## Roles at a glance

<!-- source: https://manufact.com/blog/meilleurtaux-mcp-app-launch · https://manufact.com/blog/agentmail-mcp-server-case-study · https://manufact.com/enterprise -->
| Role | What they do | A. The first listing | B. Every release after | C. MCP across the company |
|---|---|---|---|---|
| Decision maker | signs | the founder or CTO of a software company; the product and tech lead of a consumer brand, as Meilleurtaux's | the CTO or VP Engineering | the CTO, with procurement |
| Champion | carries the deal inside, cannot sign | the AI or platform engineer who built the server | the engineer who owns the server and its releases | [HYPOTHESIS] the head of the developer platform, or the tech lead of the first team |
| Influencer | gives an opinion, has no veto | [HYPOTHESIS] investors and founder peers who shipped an app in the stores | [HYPOTHESIS] the support team that hears where users fail | [HYPOTHESIS] an AI steering group or the innovation office |
| Gatekeeper | says no on the money, cannot say yes | the founder in a startup | [HYPOTHESIS] the engineering manager who owns the cloud budget | procurement and finance |
| Technical gate | says no on risk and fit, cannot say yes | [HYPOTHESIS] the CTO, on where the code runs and who holds the keys | [HYPOTHESIS] the platform or SRE team, on the CI gate | security and IT, on SSO, audit logs, data residency and SOC 2 |
| End user | uses the product every day after the signature | the engineer, then the product manager reading the analytics | the engineers and the QA team writing the evals, as Meilleurtaux's QA and product managers used the Inspector | the engineers of every team shipping a server |

The Champion, the Decision maker and the End user have a page of their own: [[01-foundations/02-audience/03-archetypes/champion.md]], [[01-foundations/02-audience/03-archetypes/decision-maker.md]], [[01-foundations/02-audience/03-archetypes/end-user.md]]. The sections below describe the Gatekeeper, the Technical gate and the Influencer.

## Gatekeeper

[HYPOTHESIS] Our reading, from the plans and the customer stories.

| | A. The first listing | B. Every release after | C. MCP across the company |
|---|---|---|---|
| Who holds it | the founder | the engineering manager who owns the cloud budget | procurement and finance |
| What it can block | Pro at $300 a month against the Free plan or a $20 cloud plan | usage billed above the included credits | a custom contract with an SLA |
| What it fears | paying for a channel before it brings a user | a bill that grows with tool calls nobody forecast | a vendor of five people holding a production surface |
| What it needs to say yes | the startup programme at $150 a month, or a launch date the store review threatens | a spending limit set by the owner and a usage forecast | SOC 2 and ISO 27001 reports, a named contact, a self-hosting option |
| How it stops the deal | "run it on the cloud we already pay for" | caps the budget below the traffic | sends the deal to vendor review and waits |

## Technical gate

<!-- source: https://manufact.com/enterprise · https://manufact.com/pricing.md · https://manufact.com/platform/hosting -->
| | A. The first listing | B. Every release after | C. MCP across the company |
|---|---|---|---|
| Who holds it | [HYPOTHESIS] the CTO | [HYPOTHESIS] the platform or SRE team | security and IT |
| What it can block | moving the server off the team's own cloud | a new gate in CI and a new host for production | any vendor that touches company or customer data |
| What it fears | secrets and OAuth tokens held by a third party | a vendor outage that takes the listing down | data leaving the region, no SSO, no audit trail |
| What it needs to say yes | encrypted secrets, its own domain, rollback | preview URLs per branch, logs kept 90 days, cold-start prevention | SSO and SAML, RBAC, audit logs, data residency, self-hosting or its own cloud |
| How it stops the deal | keeps the server on the existing stack | refuses a second CI system | fails the security questionnaire |

## Influencer

[HYPOTHESIS] Our reading, from the customer stories, the investors and the events.

| | A. The first listing | B. Every release after | C. MCP across the company |
|---|---|---|---|
| Who holds it | investors and founder peers who shipped an app in the stores | the support team and the developer advocates | an AI steering group or the innovation office |
| What it can block | nothing, but sets the shortlist | nothing, but names the failing client | nothing, but sets the standard the teams follow |
| What it fears | a launch that slips behind a rival's | user reports from a client nobody tested | each team building its own MCP stack |
| What it needs to say yes | a peer's story: approved on the first try | evidence that a release broke nothing | one platform every team can use |
| How it stops the deal | recommends the rival a peer used | asks for more manual testing instead | backs a gateway already chosen |

## One person, two roles

| Who | The two roles | What it changes |
|---|---|---|
| [HYPOTHESIS] the founder of a startup in segment A | Decision maker and Gatekeeper | the price and the decision come in one call, so the startup programme goes in the first meeting |
| [HYPOTHESIS] the CTO of a ten-person company | Decision maker and Technical gate | where the code runs is settled by the person who signs, so the hosting demo carries the deal |

## Owner after the signature

| Segment | Who holds it | The role they already hold | Typical job title |
|---|---|---|---|
| A. The first listing | the engineer who built the server | builds the product's API or agent | Software Engineer, AI or Platform |
| B. Every release after | the engineer who owns the server's releases | owns the API and its integrations | Senior Software Engineer, Developer Platform |
| C. MCP across the company | the head of the developer platform | runs the internal platform other teams build on | Head of Platform Engineering |

## Committee dynamics

<!-- source: https://manufact.com/customer-stories · https://job-boards.greenhouse.io/apolloio/jobs/6178932004 -->
| Pair | What happens | What we do |
|---|---|---|
| [HYPOTHESIS] Champion and Decision maker | the engineer has a server working and the founder sees no reason to pay before users arrive | show the store rejection cost: "each blind round trip consumes weeks" |
| [HYPOTHESIS] End user and Champion | the product manager wants the analytics, the engineer wants the deploy | demo both in one call: the push that deploys and the dashboard of who used which tool |
| [HYPOTHESIS] Technical gate and Gatekeeper, segment C | security asks for self-hosting, finance asks why a five-person vendor | bring the SOC 2 and ISO 27001 reports and the bring-your-own-cloud option to the first security call |
| [HYPOTHESIS] A partner manager beside the Champion | where a company hires a "Partner Manager, AI Ecosystems", as Apollo does, the review and the store relationship are theirs and the server is the engineer's | sell the publishing checks and the submission pack to the partner manager, the deploy and the evals to the engineer |
| [HYPOTHESIS] Influencer, segment A | a founder peer names Alpic or the cloud they already use | answer with a customer of the same kind approved on the first submission |

## Related documents

- [[01-foundations/02-audience/03-archetypes/champion.md]], who carries the deal inside
- [[01-foundations/02-audience/03-archetypes/decision-maker.md]], who signs
- [[01-foundations/02-audience/03-archetypes/end-user.md]], who uses the product after the signature
- [[01-foundations/02-audience/01-icp/icp.md]], the segments the columns follow
- [[02-wiki/03-sales-enablement/01-context/01-sales-process/qualification.md]], the questions that find each role on a call

<!-- CTA -->
---

## Want the committee read from your own deals?

This committee is read from the outside. Your recordings and your CRM show who joined the calls, who raised the objection and who stopped answering before the signature.

gaja reads them and names the role each person played in the deals you won and lost, so this page describes the people who decide your deals. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
