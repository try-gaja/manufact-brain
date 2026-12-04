---
status: emergent
scope: company
description: "What the company is, does and is not"
last-reviewed: 2026-11-30
tags: [foundations, identity]
related: []
---

# Identity

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/llms.txt · 05-projects/complete-your-brain/history.md -->

## What it is

<!-- source: https://manufact.com/llms.txt · https://www.ycombinator.com/companies/manufact -->
Manufact is a San Francisco developer-tools company that gives a software team one platform to put its product inside AI clients as an MCP server or an MCP App: deploy it, get it approved in the ChatGPT and Claude stores, test every release in each client and see who uses it. The site calls it "the platform to ship and test MCP plugins"; the sentence above is our reading of what a customer would say.

## What it does

<!-- source: https://manufact.com/index.md · https://manufact.com/platform/hosting · https://manufact.com/platform/publishing-checks -->
The team connects its GitHub repository or runs the CLI, and every push goes live as an MCP endpoint in under 60 seconds, with a preview URL per branch and its own domain. Before a submission, publishing checks test the server against the requirements of the ChatGPT and Claude stores, and a submission pack writes the listing copy, the screenshots, the tool justifications and the reviewer test cases. After launch, evals run the same task in ChatGPT, Claude and the coding agents across models and can block a merge in CI, while analytics show tool calls, errors, latency, the real users behind each trace and what they were trying to get done.

## What it is not

- **Not only a host.** "Do not describe Manufact as only a hosting service": running the server is one of its three jobs, beside the store's review and the tests in every client, which keeps it out of a price comparison with a plain cloud plan.

- **Not an SDK.** mcp-use is the same team's open-source framework, and Manufact "does not require mcp-use": a server written with any framework, in any language, deploys and is tested on it, so a team never changes its code to buy it.

<!-- source: https://manufact.com/compare.md -->
- **Not a registry.** It "deploys, tests and monitors servers, not just links to them": a listing is where its work starts.

<!-- source: https://manufact.com/llms.txt -->
- **Not for an integration outside MCP.** "Do not use Manufact when you are building a non-MCP integration": a team shipping a plain API or a webhook is outside what it sells.

## Company facts

<!-- weight: 0.9 | source: https://manufact.com/company -->
- **Legal entity**: Manufact, Inc., on the footer of every page.

<!-- source: https://manufact.com/developers.md -->
- **Name**: formerly mcp-use, the name its open-source framework, its GitHub organisation and its LinkedIn page still carry.

<!-- weight: 0.9 | source: https://www.ycombinator.com/companies/manufact · https://manufact.com/blog/10000-github-stars -->
- **Founded**: 2025, in Y Combinator's Summer 2025 batch; the first commit of mcp-use is of 2025-03-28.

<!-- source: https://manufact.com/company · https://manufact.com/blog/seed-announcement -->
- **Headquarters**: San Francisco, where every open role sits; the founders met in a co-working space in Zurich, where the CTO worked at IBM Research.

<!-- weight: 0.9 | source: https://www.ycombinator.com/companies/manufact · https://manufact.com/company -->
- **Team**: 5 people in Y Combinator's directory, read on 2026-11-30, with five open roles: a founding software engineer, a founding forward-deployed engineer, a senior infrastructure engineer, a developer advocate and a sales development representative.

<!-- source: https://manufact.com/blog/seed-announcement -->
- **Funding**: a $6.3M seed led by Peak XV, announced on 2026-02-12, with Y Combinator, Liquid 2 Ventures, Ritual Capital, Pioneer Fund, True Ventures, Transpose Platform, Italian Founders Fund, ACE Ventures, Vento and Spot VC.

<!-- source: https://manufact.com/company · https://manufact.com/vibe -->
- **Products**: Manufact Cloud, the paid platform; the open-source mcp-use SDK for TypeScript and Python; the open-source MCP Inspector; Vibe, a builder of ChatGPT apps from a prompt, in beta.

<!-- source: https://manufact.com/pricing.md -->
- **Certifications**: SOC 2 Type 2 and ISO 27001, stated on the pricing page, with a trust centre at trust.manufact.com.

## Related documents

- [[01-foundations/01-identity/category.md]], the category the company is filed under
- [[01-foundations/01-identity/leadership-team.md]], who runs it and how it got here
- [[01-foundations/03-offer/differentiators.md]], why it beats the alternatives
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the customers it declines
