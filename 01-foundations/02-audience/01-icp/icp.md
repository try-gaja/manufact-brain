---
status: emergent
scope: company
description: "Who fits, as criteria a list can be filtered by"
last-reviewed: 2026-11-30
tags: [foundations, audience, icp]
related: []
---

# ICP

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/customer-stories · 05-projects/complete-your-brain/history.md -->

**Manufact sells to companies putting their product inside ChatGPT, Claude and the coding agents as an MCP server or an MCP App: software companies whose product is an API, data or an agent, and consumer brands with a digital product their customers already ask about in ChatGPT, from a ten-person team to an enterprise rolling MCP out to several teams.** [HYPOTHESIS] It starts with API and data companies in the United States that have a server and no store listing yet, read from four of its nine customer stories and from its team and sales hire in San Francisco.

## Segments

<!-- source: https://manufact.com/llms.txt · https://manufact.com/customer-stories · https://manufact.com/enterprise -->
| Segment | Band | Who signs | Sales cycle |
|---|---|---|---|
| [[01-foundations/02-audience/02-segments/01-the-first-listing.md\|A. The first listing]] | a server or a prototype built, no listing in the ChatGPT or Claude store yet | the founder or the CTO in a software company; the product and tech lead in a consumer brand | [HYPOTHESIS] one to six weeks: AgentMail in production a week after paying, iAhorro's first deployable build in four working days, Meilleurtaux connected in "just under two months" by its own release |
| [[01-foundations/02-audience/02-segments/02-every-release-after.md\|B. Every release after]] | a server live in at least one store or client, shipping releases | the CTO or VP Engineering | [HYPOTHESIS] two to six weeks: a change of host and of test process, read from Alpha Vantage's move off its planned cloud stack |
| [[01-foundations/02-audience/02-segments/03-mcp-across-the-company.md\|C. MCP across the company]] | several teams building MCP servers, for customers or employees, under a security review | the CTO, with security and procurement | [HYPOTHESIS] two to six months: a security review and a custom contract, read from the Enterprise plan and its forward-deployed experts |

The segments are cut by job and overlap: a company can ship its first listing while it plans servers for other teams. An account is tested in the order A, B, C and takes the first segment that holds.

## Firmographic criteria

<!-- source: https://manufact.com/customer-stories · https://manufact.com/company · https://manufact.com/startups -->
| Criterion | Sweet spot | Acceptable range |
|---|---|---|
| Industry | software whose product is an API, data or an agent: data providers, developer tools, SaaS with an agent inside | consumer brands with a digital product and a question that starts in ChatGPT, mortgage brokers first; event organisers |
| Geography | the United States, where the team and its sales hire sit | Europe, with France, Spain and Italy among the named customers |
| Stage and funding | seed to Series B software companies, from a ten-person team | startups under $2M raised through the startup programme; enterprises on the Enterprise plan |
| Their customers | developers, operators and knowledge workers who already work in ChatGPT, Claude or Cursor | consumers who ask a purchase question in ChatGPT: "More mortgage questions are starting in ChatGPT" |

## Technology criteria

<!-- source: https://manufact.com/platform/hosting · https://manufact.com/index.md · https://manufact.com/blog/alpha-vantage -->
| Criterion | Sweet spot | Acceptable range |
|---|---|---|
| Stack maturity | a public API or a product with an agent, a GitHub repository and CI | a prototype MCP server, or a product with a documented API and no server yet |
| System of record | the GitHub repository the server lives in, connected once | another code host, deployed through the CLI |
| Tools the product replaces | its own hosting on AWS, Azure or GCP and a test suite built by hand for each client | a general cloud such as Vercel or Cloudflare Workers already running the server |
| Tools the product connects to | ChatGPT, Claude, Cursor, Codex and Claude Code; the frameworks mcp-use, FastMCP and the official SDKs | Gemini Enterprise, Copilot 365, Grok and Meta Muse |
| AI tools | a coding agent used by the engineers, Claude Code, Cursor or Codex, which can drive Manufact through its own MCP server | agents built inside the product with the AI SDK, LangChain or Mastra |

## Edge cases

<!-- source: https://www.ycombinator.com/companies/manufact · https://manufact.com/blog/wave-by-vento-conference-mcp-server · https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt · https://developers.openai.com/plugins/deploy/app-review -->
| Case | How to read it |
|---|---|
| A large company that uses mcp-use | the open-source framework "used by developers at 20% of US500" counts developers, never a purchase: the account is a lead for segment C, never a customer to name |
| A company with no engineers on the project | Wave by Vento supplied the content and Manufact built and hosted the server: in, as a deal where Manufact's team builds, read from its story |
| A European project with EU data residency on OpenAI | OpenAI cannot review MCP servers from projects with EU data residency today: in for Claude, hosting and evals, out for a ChatGPT listing until the project uses global residency, read from OpenAI's review requirements |
| An MCP server for employees only | ChatGPT connects custom MCP servers for its Business and Enterprise customers: in segment C, with the admin of the company's ChatGPT or Claude workspace beside the CTO [HYPOTHESIS] |

## Related documents

- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the accounts that are out whatever else is true
- `01-foundations/02-audience/02-segments/`, one page per segment
- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], who decides inside these accounts
- [[01-foundations/01-identity/category.md]], the category these buyers file the company under

<!-- CTA -->
---

## Want to know which of these criteria predicted your wins?

The rows above describe the customer the team believes in, read from the outside. Your closed deals say which criteria every won deal had and which ones made no difference.

gaja reads your closed-won and closed-lost deals in your CRM, tests every row against them, and writes the result beside each criterion. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
