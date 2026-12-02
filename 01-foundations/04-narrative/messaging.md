---
status: emergent
scope: company
description: "The points the company makes, in five parts"
last-reviewed: 2026-11-30
tags: [foundations, narrative]
related: []
---

# Messaging

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/blog/build-vs-buy-mcp-server-infrastructure · 05-projects/complete-your-brain/history.md -->

**The AI clients opened stores, and a software product now reaches part of its users only as an approved app inside ChatGPT, Claude and the coding agents; Manufact lets the team ship that app and keep it working without building the platform around it.**

## Market and problem

<!-- source: https://news.ycombinator.com/item?id=48762862 · https://manufact.com/company -->
- **Market insight.** ChatGPT, Claude, Cursor, Grok and Muse opened directories of reviewed MCP apps, and the founders report clients where "already 15+% of their usage comes from their MCP", a second-hand figure with no named source.
- **Status quo.** The team stands a server up in an afternoon with mcp-use or the official SDK, hosts it on its own cloud, reads each store's guidelines by hand and tests each client by clicking through it.
- **Problem.** "An MCP server is easy to stand up and hard to operate": hosting, analytics, cross-client testing and publishing checks are each a layer the team builds alone, [[01-foundations/01-identity/problem.md]].
- **Consequence.** Each rejection costs a round trip of weeks, each client update can break a listed app, and a product left out of the stores becomes one of the "quiet databases behind somebody else's agent".

## Target customer

Software companies and consumer brands putting their product inside the AI clients, [[01-foundations/02-audience/01-icp/icp.md]].

| Segment | The situation they recognise | What makes the problem tangible |
|---|---|---|
| A. The first listing | the server works and the store has not approved it | a rejection that names no failing test, two weeks before the next review |
| B. Every release after | the app is live and every client changes on its own | a widget blank in Claude with no error, found by a user |
| C. MCP across the company | the second and third teams ask for their own servers | the same auth, hosting and tests built again by each team |

- **The progress they want.** The product listed in every AI client its users run, and each release shipped knowing it works there.
- **Buying triggers.** A launch date for the ChatGPT app; a first rejection; a client update that breaks a listed tool; a second team asking for a server.

## Competitive alternatives

What buyers do in its place is on [[02-wiki/01-product-marketing/01-context/04-competitive/alternatives.md]].

<!-- source: https://manufact.com/blog/alpha-vantage · https://manufact.com/blog/best-mcp-deployment-platforms -->
| Cluster | What they do | Where it falls short |
|---|---|---|
| Do nothing | a custom connector in Claude, a local server, the listing postponed | users find the app only in the store, and the rivals get there first |
| Do it yourself | the server on AWS, Azure, GCP, Vercel or Cloudflare, tests built by hand per client, the guidelines read by hand | "A cloud provider gives you servers. What it doesn't tell you is whether your MCP works in Claude, ChatGPT, Meta Muse, and whichever client launches next month." |
| Allocate budget | an agency or a studio builds the app; Alpic or FastMCP Gateway hosts it | the launch is bought once, and the next release is the team's again |

- **The comparison that matters.** Whether the app is tested inside each client before it ships, or only after a user reports it.

## Product and capabilities

Manufact is the MCP cloud that publishes, tests and monitors MCP servers and apps, [[01-foundations/04-narrative/positioning.md]].

<!-- source: https://manufact.com/index.md · https://manufact.com/llms.txt -->
| Capability | What the customer gets | How the company does it |
|---|---|---|
| Publish | "Get into every plugin marketplace" | deploys from GitHub or the CLI, publishing checks mapped to each store, a generated submission pack |
| Test | "Evals for your MCP" | the same task run in each client and model, an LLM judge on the rendered app, suites that gate CI |
| Monitor | "Know who uses your MCP, and what they need" | traces by tool and client, the users behind them, the goal read from each session, feedback from the chat |

- **How it works for the customer.** Before: the server deploys from a push with a preview per branch. During: the checks and the evals run before the submission and on every merge. After: the analytics show who used each tool and where they failed.

## Value and reasons to believe

**The app approved on the first submission and working in every client on every release, with the engineering time a team would spend building it kept for the product, [[01-foundations/04-narrative/uvp.md]].**

| Functional benefit | What changes in their work |
|---|---|
| Fewer review round trips | the rejection reasons fixed before the reviewer sees them |
| No hand-built suites | one eval suite across clients and models, run in CI |
| Usage they can act on | the goals and the feedback behind the tool calls |
| No platform to build | hosting, auth flows and previews handled, on any framework |

- **Emotional and social benefits.** **Confidence**: the release is known to work in Claude before it ships. **Standing**: first in their market inside ChatGPT, as Meilleurtaux among French brokers. **Relief**: the store review is no longer guesswork. **Credibility**: the app scores high on a public leaderboard.

<!-- source: https://manufact.com/customer-stories · https://manufact.com/blog/iahorro-mcp-app-launch · https://www.businesswire.com/news/home/20260529451810/en/Meilleurtaux-Accelerates-AI-Strategy-as-First-Broker-to-Launch-Mortgage-Lending-App-on-ChatGPT-in-France -->
- **Reasons to believe.** iAhorro's app "went into the store on the first try" after its checks were fixed in an afternoon, in Manufact's story; Meilleurtaux launched the first mortgage app of a French broker inside ChatGPT, by its own release; AgentMail's own repository names Manufact as its MCP deployment provider.

<!-- source: https://news.ycombinator.com/item?id=48762862 · https://manufact.com/blog/how-to-measure-mcp-server-quality -->
| Objection | Response |
|---|---|
| "MCP is a deadend. CLI use is the future." | the clients the users already work in, ChatGPT and Claude, list MCP apps in their stores, and a CLI reaches only developers |
| "can't understand what this product does" | "mcp-use is to Manufact what Next.js is to Vercel": the framework writes the server, the platform ships and tests it |
| "what does credits mean on your pricing page?" | every plan includes dollars of usage; tool calls, eval runs and checks draw from it, with a spending limit the owner sets |
| "Will a passing check get us approved?" | no: "platform approval remains with OpenAI or Anthropic"; the checks find what the reviewer's rules name before the reviewer does |

- **Cost of inaction.** Each rejection waits two weeks for the next review, and each client update can break a listed app the team will hear about from a user.

## Related documents

- [[01-foundations/04-narrative/positioning.md]], the position these points render
- [[01-foundations/04-narrative/uvp.md]], the value proposition and the promise
- [[01-foundations/01-identity/problem.md]], the problem in full
- [[01-foundations/02-audience/01-icp/icp.md]], who the target customer is, as criteria
- [[02-wiki/01-product-marketing/01-context/04-competitive/alternatives.md]], the alternatives in full

<!-- CTA -->
---

## Want your messaging written in your buyers' words?

The five parts above are written from what the company publishes. Your calls hold the words your buyers use for the problem, the alternatives they named and the objections that came back.

gaja reads your calls and your won deals and rewrites each part with them, so every message your team sends starts from the same points. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
