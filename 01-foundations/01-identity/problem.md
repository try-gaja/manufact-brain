---
status: emergent
scope: company
description: "The problem the company solves, in the buyer's words"
last-reviewed: 2026-11-30
tags: [foundations, identity]
related: []
---

# The problem we solve

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://www.ycombinator.com/companies/manufact · 05-projects/complete-your-brain/history.md -->

## The problem

"Our MCP server works on a laptop. Getting it approved in the ChatGPT and Claude stores, keeping it working in every client on every release and knowing who uses it is a second project our team was never staffed for." This is our reading of how the buyer says it, built on Manufact's launch post: "Shipping a production-ready MCP server is its own project."

## Who feels it

<!-- source: https://manufact.com/blog/agentmail-mcp-server-case-study · https://manufact.com/blog/predictleads-mcp-marketplace-review · https://manufact.com/blog/alpha-vantage -->
| Who | What it looks like |
|---|---|
| The AI or platform engineer who owns the MCP server | Weeks on auth, sessions, secrets, TLS and scaling before the first tool call ships, then a manual pass through ChatGPT, Claude and Cursor after every change, with test suites rewritten whenever a client changes how it handles tools |
| The product manager of the AI channel | A submission sent to the store, rejected with little detail, fixed blind and sent again, each round trip costing weeks while the launch date moves |
| The CTO or VP Engineering | Engineering time spent on MCP infrastructure in place of the product: "a quarter of eng time for a ten-person team, minimum", in AgentMail's estimate of building it in house |

## Why it matters now

<!-- source: https://manufact.com/company · https://manufact.com/mcp-use · https://manufact.com/blog/predictleads-mcp-marketplace-review -->
The AI clients have opened stores that a user installs from by name: ChatGPT, with more than 800 million weekly users in Manufact's figure, and Claude list MCP apps and connectors, and OpenAI and Anthropic review every submission by hand. A software product missing from those stores is reached only through another company's agent, which Manufact's About page calls becoming one of the "quiet databases behind somebody else's agent".

## The problem families

| Family | The problem in one line | What in the company answers it |
|---|---|---|
| Store approval | a submission rejected with little detail, then fixed and resubmitted blind | publishing checks and the submission pack |
| Cross-client behaviour | the same server behaves differently in each chat client and coding agent, and each one changes on its own schedule | evals across clients and models, run in CI |
| Production operations | hosting, auth, sessions, secrets and scaling for a protocol that changes fast | hosting with branch previews, custom domains and rollback |
| Usage blindness | no view of who calls which tool, what they were trying to do and where it failed | analytics with real users, goals and feedback from the chat, and the Cloud Inspector |

### Store approval problems

<!-- source: https://manufact.com/blog/predictleads-mcp-marketplace-review -->
| Problem | What it looks like |
|---|---|
| A rejection that explains little | "A rejection lands in a queue with little detail ... each blind round trip consumes weeks" |
| Requirements read by hand | the team reads each store's guidelines and assembles the listing copy, the screenshots and the reviewer test cases itself |

<!-- weight: 0.55 | source: https://3minapi.com/blog/building-chatgpt-app-with-apps-sdk · https://3minapi.com/blog/getting-listed-claude-connectors · https://community.openai.com -->
The builders who wrote about their own first listing name the wait and the missing feedback before any check: "Once rejected, you wait roughly two more weeks for the next review", three months with no answer on Claude's form before its portal existed, and a rejection that "only states that one or more test cases failed. It does not identify the failing test", on OpenAI's developer forum in 2026-10.

### Cross-client behaviour problems

<!-- source: https://manufact.com/blog/alpha-vantage · https://manufact.com/index.md -->
| Problem | What it looks like |
|---|---|
| Each client handles tools its own way | "every one meant manual testing, prompt evaluation, and hand-built test suites the team would have to rewrite whenever a client changed" |
| A release that breaks a listing | a change that works in one client fails a store rule after the app is live, which is why Manufact re-checks the rules "on every update" |

### Production operations problems

<!-- source: https://www.ycombinator.com/launches/O2c-manufact-mcp-use-build-and-deploy-mcp-servers-for-ai-agents-mcp-apps-for-chatgpt-claude-users -->
| Problem | What it looks like |
|---|---|
| Infrastructure for a moving protocol | "MCP is a protocol evolving fast. Auth is easy to get wrong. Every client behaves differently." |
| A multi-week project | "deployment, auth, secrets, observability, scaling. Stitching that together for MCP is a multi-week project." |

### Usage blindness problems

<!-- source: https://manufact.com/llms.txt · https://manufact.com/platform/analytics -->
| Problem | What it looks like |
|---|---|
| Request metrics with no tool in them | a generic monitor counts requests and knows nothing of a tool call, a client or the user's goal |
| Failures that reach the team late | a user meets a missing tool or an error inside the chat and nothing reaches the team that owns the server |

## Related documents

- [[01-foundations/01-identity/identity.md]], what the company is
- [[01-foundations/02-audience/01-icp/icp.md]], who has the problem, as criteria a list can be filtered by
- [[01-foundations/03-offer/offerings.md]], what the company does about it
- [[01-foundations/04-narrative/messaging.md]], what the problem costs
