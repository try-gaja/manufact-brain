---
status: emergent
scope: company
description: "What they do instead of buying, in three groups"
last-reviewed: 2026-11-30
tags: [gtm]
related: []
---

# Alternatives

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/compare.md · 05-projects/complete-your-brain/history.md -->

**A team that does not buy Manufact stays off the stores, builds the server on the cloud it already uses with the official SDK and its own tests, or pays an agency, a studio or another platform to do it.** [HYPOTHESIS] The one Manufact meets most often is the team's own build on its existing cloud, read from its compare page, which answers the general clouds and Kubernetes before any MCP platform.

## Do nothing

The product stays outside the stores: users reach it through its website and API, agents through its docs, and a developer runs a local server over stdio on a laptop, which "do not need hosting at all".

<!-- source: https://alpic.ai/faq · https://eseospace.com/blog/best-mcp-hosting-platforms/ -->
| Form | What it looks like |
|---|---|
| They do not see it as a problem | "Do I need an MCP server to be agent-ready? Not to start. Agents already use your website and docs", as Alpic answers its own buyers |
| They see it and wait | [HYPOTHESIS] a server works locally or in Cursor, and the listing waits for a quarter with engineers free, read from the local servers that need no hosting |

<!-- source: https://manufact.com/customer-stories · https://manufact.com/blog/meilleurtaux-mcp-app-launch -->
| Field | What it says |
|---|---|
| Why they switch | [HYPOTHESIS] a company in the same market ships its app in ChatGPT or Claude first, read from Manufact's customer stories, where Meilleurtaux was the first French broker in ChatGPT |
| Switching trigger | the ChatGPT and Claude directories open to apps the user installs by name, and a rival's listing appears in them |
| Our advantage | the first listing is what Manufact sells: publishing checks and a submission pack before the first submission, as iAhorro's first deployable build ran in four working days and its app went into the store on the first try |

<!-- weight: 0.55 | source: https://3minapi.com/blog/getting-listed-claude-connectors · https://claude.com/docs/connectors/building/review-criteria -->
Builders also wait with the server already in use: a server added to Claude as a custom connector needs no review and works end to end while the directory listing waits, "Directory listing is about discoverability", and every passing submission lists as a Community connector by default.

## Do it yourself

The team writes the server on the official SDK or an open-source framework, hosts it on the cloud it already uses and tests it by hand in each client.

<!-- source: https://vercel.com/templates/next.js/mcp-apps-next-js-starter · https://www.reddit.com/r/mcp/comments/1w4oiiv/how_is_anyone_actually_running_mcp_in_an/ -->
| Form | What it looks like |
|---|---|
| A personal workaround | a local server on stdio, and a tunnel such as `ngrok http 3000` to try it in Claude and ChatGPT, as Vercel's own template tells |
| An internal build | the server on the team's own cloud, Docker or Kubernetes, with its own OAuth, CI and monitoring: "Our in-house MCP server has an authn engine that handles multiple authentication scenarios", in a practitioner's words |

<!-- source: https://www.truefoundry.com/blog/how-to-build-an-mcp-server · https://alpic.ai/blog/introducing-beacon-what-dozens-of-chatgpt-app-store-submissions-taught-us · https://manufact.com/blog/agentmail-mcp-server-case-study -->
| Field | What it says |
|---|---|
| Why they switch | the tail after the first version: "You can have a working server in an afternoon. The tail is everything that makes it correct and safe", in a gateway vendor's words, and each store submission "a full review cycle" |
| Switching trigger | a rejection from a store, or a client update that breaks a tool already listed |
| Our advantage | Manufact runs a server written with any framework, so the team keeps its code and drops the plumbing; AgentMail put the in-house build at "a quarter of eng time for a ten-person team, minimum" |

## Allocate budget

The company pays someone else: an agency or a studio to build the app, a general cloud stretched to the job, or another MCP platform.

<!-- weight: 0.55 | source: https://transica.dev/guides/alpic-alternatives · https://reflektlab.ai/blog/chatgpt-apps/ · https://eseospace.com/blog/best-mcp-hosting-platforms/ -->
| Form | What it looks like |
|---|---|
| Hire | an agency quoting a production MCP server "from $17,500", or a done-for-you build from $1,500 with three months of hosting |
| Service | Alpic's Studio, "Our team builds with you, from brief to launch"; agencies such as Noodle Seed at "$500/mo + $1,000 setup" |
| An adjacent tool | a general cloud stretched to MCP: [[02-wiki/01-product-marketing/01-context/04-competitive/vercel.md\|Vercel]], Cloudflare Workers from $5 a month, AWS AgentCore, Google Cloud Run, Azure Functions |
| A direct competitor | [[02-wiki/01-product-marketing/01-context/04-competitive/alpic.md\|Alpic]] and [[02-wiki/01-product-marketing/01-context/04-competitive/fastmcp-gateway.md\|FastMCP Gateway by Prefect]] |

<!-- source: https://manufact.com/enterprise · https://manufact.com/index.md -->
| Field | What it says |
|---|---|
| Why they switch | [HYPOTHESIS] an agency hands over the app and leaves every later release untested in the clients, read from Manufact's evals sold for "every release after" |
| Switching trigger | [HYPOTHESIS] the second release after an agency's launch, or a security review that asks for SSO and an audit trail |
| Our advantage | the team that maintains mcp-use, with forward-deployed experts on Enterprise for the launch and the platform for every release after it, on a server the customer owns |

<!-- weight: 0.55 | source: https://www.docket.io/blog/inside-the-build-creating-dockets-chatgpt-app-on-mcp -->
A relationship stands in for a tool too: Docket's review was fast-tracked "significantly" once an investor connected it to its account manager at OpenAI.

## Related documents

- [[02-wiki/01-product-marketing/01-context/04-competitive/_TEMPLATE/competitor.md]], one page per named competitor
- [[01-foundations/01-identity/problem.md]], the problem every alternative answers
- [[01-foundations/03-offer/differentiators.md]], why the company beats each one
- [[01-foundations/04-narrative/positioning.md]], the alternatives the positioning is written against
