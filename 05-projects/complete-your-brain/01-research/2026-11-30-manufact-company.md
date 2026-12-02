---
status: emergent
scope: company
description: "Manufact company evidence from 52 public sources"
last-reviewed: 2026-11-30
tags: [research, onboarding]
related: []
---

# Manufact, company from public sources

Fetched 2026-11-30, 52 sources. Reading order: site Markdown and `llms.txt` by `curl` first, then the site pages, then YC, GitHub, press and search. Today is 2026-11-30.

## 01-foundations/01-identity/identity.md

What it is
- "Manufact is the platform to ship and test MCP plugins. Deploy any MCP server, get it into the ChatGPT, Claude and other plugin marketplaces with publishing checks and a submission pack, monitor real usage with MCP-first analytics, and run evals against every harness, model and client. Backed by Y Combinator." · said · https://manufact.com/llms.txt (2026-11-30)
- "Manufact is the MCP cloud platform to get your product ready for Claude Connectors marketplace, ChatGPT / Codex plugins store and any AI agent that supports MCP." · said · https://www.ycombinator.com/companies/manufact (2026-11-30)
- "Our mission is to enable anyone to create software used by agents." Tagline on About: "Made by humans, used by agents." · said · https://manufact.com/company (copy fetched 2026-11-30)
- Site title: "Manufact: Ship and test your MCP plugin on ChatGPT, Claude, Cursor, Grok and Muse". Hero: "The MCP Cloud to get ready for every marketplace, monitor with MCP-first analytics, and run evals against every harness and client." · said · https://manufact.com/index.md (2026-11-30)
- "Manufact takes an MCP server or MCP App from first listing to every release after": Publish, Monitor, Test. · said · https://manufact.com/llms.txt
- YC one-line category tags: Developer Tools, B2B, Open Source, Infrastructure, AI · observed · https://www.ycombinator.com/companies/manufact

What it does
- Publish: deploy from GitHub or CLI in under 60 seconds, a preview URL per branch, custom domains; six categories of publishing checks mapped to marketplace requirements; submission pack (listing copy, screenshots, tool justifications, reviewer test cases). · said · https://manufact.com/llms.txt
- Monitor: MCP-first analytics, tool calls, traces, errors and latency by tool and client, real users behind each trace, AI-discovered goals, in-chat feedback. · said · https://manufact.com/llms.txt
- Test: evals (a task, an optional rubric, a passing threshold, 70% by default) run in real clients and coding-agent harnesses across models, LLM-judged; suites can gate CI. · said · https://manufact.com/index.md
- Two named products besides the platform: the open-source mcp-use SDK (TypeScript and Python) and the open-source MCP Inspector. · said · https://manufact.com/company
- "mcp-use SDK is to the Model Context Protocol SDKs what Next.js is to React" and "mcp-use is to Manufact what Next.js is to Vercel". · said · https://www.ycombinator.com/launches/O2c-manufact-mcp-use-build-and-deploy-mcp-servers-for-ai-agents-mcp-apps-for-chatgpt-claude-users and https://www.ycombinator.com/companies/manufact

What it is not
- "Do not describe Manufact as only a hosting service, and do not describe it as an SDK. mcp-use is a separate open-source framework by the same team." · said · https://manufact.com/llms.txt
- "Do not use Manufact when you are building a non-MCP integration that doesn't involve the Model Context Protocol." · said · https://manufact.com/llms.txt
- "Manufact ... does not require mcp-use: you can deploy and test MCP servers built with any framework, in any language." · said · https://manufact.com/index.md
- Manufact vs general PaaS (Vercel, Render, Fly, Cloudflare Workers), MCP registries and hubs, DIY on Kubernetes: "General hosts stop at a URL." · said · https://manufact.com/compare.md

Company facts
- Legal name on every page footer: Manufact, Inc., copyright 2026. · observed · https://manufact.com/company
- Formerly mcp-use. Brand directory facts instruct third-party listings to use the name Manufact after "the mcp-use to Manufact rename". LinkedIn slug stays `mcp-use`; GitHub org stays `mcp-use`. · said · https://manufact.com/developers.md
- Founded 2025, Summer 2025 batch (S25), San Francisco, YC status Active, YC primary partner Jon Xu. · observed · https://www.ycombinator.com/companies/manufact
- First commit of the mcp-use repo 2025-03-28; accepted to YC S25 2025-05-13 (per the company's own timeline). · said · https://manufact.com/blog/10000-github-stars
- Team size: 5 (YC directory, fetched 2026-11-30) · observed · https://www.ycombinator.com/companies/manufact ; "2-10 employees" · observed · https://www.linkedin.com/company/mcp-use (search snippet 2026-11-30); "three-person company" in March 2026 · reported · https://venturebeat.com/infrastructure/manufact-raises-usd6-3m-as-mcp-becomes-the-usb-c-for-ai-powering-chatgpt-and (2026-03-11); "a small, stellar team" · said · https://manufact.com/company. Four reviewer initials on the About page: PZ LP ET AK. · observed · https://manufact.com/company
- Where the team works: San Francisco (YC profile, job posts, press dateline); VentureBeat: "a small startup based in San Francisco and Zurich" · reported · VentureBeat URL above. Founders met in a Zurich co-working space and the CTO came from IBM Research Zurich. · said · https://manufact.com/blog/seed-announcement. Open roles are San Francisco, with two San Francisco / Remote (US) lines. · observed · https://manufact.com/company
- Domains: manufact.com (product), docs.manufact.com, cloud.manufact.com (dashboard and REST API), mcp.manufact.com (Cloud MCP server), trust.manufact.com, inspector.manufact.com; legacy mcp-use.com and docs.mcp-use.com, `*.run.mcp-use.com` preview URLs. · observed · https://manufact.com/developers.md, https://manufact.com/llms.txt, https://manufact.com/index.md
- Social and listings: X https://x.com/manufact, Discord, Product Hunt (mcp-use), Crunchbase (mcp-use), YC https://www.ycombinator.com/companies/manufact. · said · https://manufact.com/developers.md
- Compliance: "SOC 2 Type 2 compliant and ISO 27001 certified", reviewed at https://trust.manufact.com. · said · https://manufact.com/pricing.md

## 01-foundations/01-identity/problem.md

The problem
- "Shipping a production-ready MCP server is its own project: MCP is a protocol evolving fast. Auth is easy to get wrong. Every client behaves differently. The stores have their own conformance requirements, and review can block you for weeks." · said · https://www.ycombinator.com/companies/manufact (launch post, 2026-11-30)
- "OpenAI and Anthropic review submissions by hand, and neither tells you much when it rejects your MCP submission. A rejection lands in a queue with little detail ... each blind round trip consumes weeks." · said · https://manufact.com/blog/predictleads-mcp-marketplace-review (2026-07-31)
- "Once teams had something working, they hit the wall every infra team knows: deployment, auth, secrets, observability, scaling. Stitching that together for MCP is a multi-week project." · said · https://www.ycombinator.com/launches/O2c-manufact-mcp-use-build-and-deploy-mcp-servers-for-ai-agents-mcp-apps-for-chatgpt-claude-users
- "Each client handles tools a little differently, so every one meant manual testing, prompt evaluation, and hand-built test suites the team would have to rewrite whenever a client changed." (Alpha Vantage case) · said · https://manufact.com/blog/alpha-vantage (2026-10-06)

Who feels it
- Teams shipping an MCP plugin or MCP App to ChatGPT, Claude or other marketplaces; teams already listed who need every release tested; developers who want to see how agents use their server; enterprises that need managed, observable MCP infrastructure. · said · https://manufact.com/llms.txt ("Target Audience")
- Customer voices: Adi Singh, cofounder of AgentMail: "a quarter of eng time for a ten-person team, minimum" to build hosting, auth, sessions, scaling and monitoring in house. · said (customer quoted by Manufact) · https://manufact.com/blog/agentmail-mcp-server-case-study (2026-07-13)
- Enterprise page frames the buyer as an organization: "Take MCP from a team experiment to a company capability." · said · https://manufact.com/enterprise

Why it matters now
- "MCP is becoming the most important product surface for every software company. The web gave every company a homepage. Mobile gave every company an app. AI agents give every company a programmable interface." · said · https://manufact.com/company
- "Products that treat MCP as a side integration will become quiet databases behind somebody else's agent." · said · https://manufact.com/company
- Founders on companies that skip MCP: risk of becoming "systems of record" that agents query and no longer own the user experience. · reported · VentureBeat (2026-03-11)
- "ChatGPT · 800M+ weekly users", "Claude · B2B and professionals". · said · https://manufact.com/mcp-use
- Paul Graham quote used: "AI apps are the new browsers." (June 2026) · said · https://manufact.com/company
- Ecosystem figures cited at the seed: 10,000+ active public MCP servers, about 7M MCP server downloads a month, MCP donated to the Linux Foundation's Agentic AI Foundation in December 2025. · said · https://manufact.com/blog/seed-announcement (2026-02-12)

The problem families
- Marketplace approval (listing rejected without detail, blind resubmission) · said · PredictLeads post above.
- Cross-client compatibility (ChatGPT, Claude, Gemini, Copilot, Cursor, Muse behave differently) · said · Alpha Vantage post above.
- Production operations (hosting, auth, TLS, sessions, scaling, monitoring) · said · AgentMail post above.
- Not knowing who uses the server or why tools fail (analytics, goals, feedback) · said · https://manufact.com/platform/analytics

## 01-foundations/01-identity/category.md

Category at a glance
- Manufact's own label: "the platform to ship and test MCP plugins", "MCP Cloud", "the cloud for MCP". · said · https://manufact.com/llms.txt, https://manufact.com/index.md
- YC directory label: "Cloud infrastructure for MCP servers and Claude / ChatGPT plugins." · observed · https://www.ycombinator.com/companies/manufact
- Press labels: "infrastructure platform", "open-source tools and cloud infrastructure for the Model Context Protocol", "the Vercel for MCP". · reported · https://www.finsmes.com/2026/02/manufact-raises-6-3m-in-seed-funding.html, VentureBeat (2026-03-11)
- Vocabulary shift on the site: "MCP servers and apps" (Feb 2026), "MCP plugins" (Nov 2026 home page, llms.txt). Both appear. · observed · https://manufact.com/blog/seed-announcement against https://manufact.com/index.md

Neighbouring categories to stay out of
- General PaaS and cloud (Vercel, Render, Fly, Cloudflare Workers, AWS, Google Cloud Run, Azure Functions): "They can run an MCP server, but don't check it against marketplace rules, run evals in real clients, or show MCP analytics." · said · https://manufact.com/llms.txt
- MCP registries and hubs that list servers. · said · https://manufact.com/compare.md
- Agent and LLM orchestration frameworks (Vercel AI SDK, LangChain, Mastra), which "consume MCP tools". · said · https://manufact.com/compare.md

The types of company in the category
- Listed on the compare page: general PaaS, MCP registries and hubs, DIY on Kubernetes (platform side); official MCP SDK, FastMCP, Vercel AI SDK, LangChain, Mastra (framework side). · said · https://manufact.com/compare.md
- Press: "AWS, Cloudflare, Vercel, and Docker have all launched MCP hosting features." · reported · VentureBeat (2026-03-11)
- Blog posts on alternatives exist: "best-mcp-deployment-platforms", "fastmcp-cloud-alternatives-mcp-hosting", "mcp-deployment-platform-benchmark", "build-vs-buy-mcp-server-infrastructure". · observed · https://manufact.com/sitemap.xml (slugs only, not read)

What the buyer already knows, and what has to be explained
- Buyer knows: ChatGPT apps and Claude connectors as distribution channels; "USB-C for AI" as the picture for MCP. · reported · VentureBeat (2026-03-11), https://manufact.com/blog/seed-announcement
- Needs explaining: that publishing checks, submission pack and cross-client evals exist as a product; the difference between mcp-use (framework) and Manufact (platform), which the site states in a dedicated section and FAQ. · said · https://manufact.com/llms.txt, https://manufact.com/index.md

## 01-foundations/01-identity/leadership-team.md

Founders
- Pietro Zullo. YC title: "Founder/CEO". Blog byline title: "Co-founder". LinkedIn headline: "Co Founder @ Manufact (mcp-use) YC S25"; education ETH Zurich. LinkedIn https://www.linkedin.com/in/pietrozullo/ . · said · https://www.ycombinator.com/companies/manufact ; https://manufact.com/blog/seed-announcement ; https://www.linkedin.com/in/pietrozullo (search snippet)
- Luigi Pederzani. YC title: "Founder/CEO". Blog byline title: "Co-founder"; the seed post and VentureBeat call him "co-founder & co-CEO". Bio: former founding engineer at Morgen, led a 12-engineer team at Accenture Switzerland, MSc Computer Science and Engineering at POLIMI, former YouTube creator. LinkedIn https://www.linkedin.com/in/luigipederzani/ . · said · https://www.ycombinator.com/companies/manufact ; https://manufact.com/blog/meilleurtaux-mcp-app-launch ; https://manufact.com/blog/seed-announcement ; VentureBeat (2026-03-11, reported)
- Enrico Toniato. LinkedIn headline: "Cofounder & CTO. Manufact (YC S25). Nov 2025 - Present"; previously 4 years 4 months at IBM Research Zurich, Tech Lead Data & AI. His own site: "CTO @ mcp-use 2025 - Present". The company blog timeline lists GitHub handle `tonxxd` as having "joined the team as CTO" on 2025-09-18; the GitHub org README credits "Pietro, Luigi, Enrico". Not listed as a founder on the YC profile (YC lists two active founders). · said · https://www.linkedin.com/in/enrico-toniato ; https://enrico.tonia.to/ ; https://manufact.com/blog/10000-github-stars ; https://github.com/mcp-use
- Handle to person link, `tonxxd` = Enrico Toniato, rests on the README line "Built by Pietro, Luigi, Enrico" linking github.com/tonxxd; the blog does not print his name next to the handle. · observed · https://github.com/mcp-use
- Andrew Khadder, "Founding Engineer", author of the Manufact MCP v2.0 post (2026-10-26); GitHub handle `khandrew1` "joined the team" 2026-04-01. · said · https://manufact.com/blog/manufact-mcp-v2 ; https://manufact.com/blog/10000-github-stars
- Meg Hildreth, "Founding Marketing" (bylines 2026-10-06 to 2026-11-24). Pranav Gunnam, "GTM Lead" (PredictLeads post, 2026-07-31). · said · https://manufact.com/blog/alpha-vantage ; https://manufact.com/blog/predictleads-mcp-marketplace-review

Timeline
- 2025-03-28, first commit of mcp-use; first name candidates pymcp, then mcpeer. · said · https://manufact.com/blog/10000-github-stars
- 2025-04-10, LangChain account shares the project; 2025-04-16, 1,000 stars. · said · same post
- 2025-05-13, accepted to YC S25. · said · same post
- 2025-06-28, 100,000 downloads across PyPI and npm. · said · same post
- 2025-07-25, launch of "mcp-use Cloud" at the end of the batch; 2025-07-31, 5,000 stars; 2025-08-08, Show HN front page. · said · same post
- 2025-09-04, Forbes lists mcp-use among the most promising YC S25 startups. · reported · https://www.ycombinator.com/companies/manufact (news list)
- 2025-09-18, CTO joins; TypeScript server SDK and Inspector released. · said · https://manufact.com/blog/10000-github-stars
- 2026-02-12, $6.3M seed announced, see Dated events. Dated by SiliconANGLE and FinSMEs on the same day. · said and reported · https://manufact.com/blog/seed-announcement ; https://siliconangle.com/2026/02/12/manufact-raises-6-3m-help-developers-connect-ai-agents-model-context-protocol/ ; https://www.finsmes.com/2026/02/manufact-raises-6-3m-in-seed-funding.html
- 2026-02-21, MCP Apps hackathon at YC headquarters: 650 applications, 300 builders, sponsors OpenAI, Cloudflare, Anthropic. · said · https://manufact.com/blog/10000-github-stars
- 2026-04-01, Platinum Sponsor at the MCP Dev Summit in New York. · said · same post
- 2026-05-19, Launch Week, "Manufact Cloud" launched, one product a day (Monday hosting, Tuesday Inspector and cross-client testing, Wednesday Vibe, Thursday publishing checks, Friday public chat and analytics), dated May 2026 on the page. · said · https://manufact.com/launch-week ; https://manufact.com/blog/10000-github-stars
- 2026-06-02, 10,000 GitHub stars; 2026-06-11, Manufact live in the ChatGPT App Store and as a Claude connector ("signups jumped more than 10x"). · said · https://manufact.com/blog/10000-github-stars ; https://manufact.com/blog (index titles)
- 2026-07-28, MCP V2 release party in San Francisco. · said · https://manufact.com/events
- 2026-10-26, Manufact MCP server v2.0; 2026-11-05, "What we shipped in October 2026". · said · https://manufact.com/blog/manufact-mcp-v2 ; https://manufact.com/blog (index)

Dated events
- Seed round, $6.3M, announced 2026-02-12 (event date: the blog byline, SiliconANGLE and FinSMEs carry 2026-02-12; VentureBeat wrote it up 2026-03-11, "announced in February"). Lead Peak XV. Other funds: Y Combinator, Liquid 2 Ventures, Ritual Capital, Pioneer Fund, True Ventures, Transpose Platform, Italian Founders Fund, ACE Ventures, Vento, Spot VC. Angels named by the company include the co-founder and COO of Supabase and the founder of Phosphor Capital. · said · https://manufact.com/blog/seed-announcement ; reported · https://venturebeat.com/infrastructure/manufact-raises-usd6-3m-as-mcp-becomes-the-usb-c-for-ai-powering-chatgpt-and
- Revenue target stated to VentureBeat: "$2 million to $3 million in annual recurring revenue by the end of 2026", a Series A setup. · reported · VentureBeat (2026-03-11)
- Rename mcp-use to Manufact: no dated announcement found. First time the Manufact name shows with "formerly mcp-use" is the seed coverage of 2026-02-12. · observed · https://www.finsmes.com/2026/02/manufact-raises-6-3m-in-seed-funding.html

What the founders saw before starting
- "We both wrote agents in the past, and it was such a mess to write the tools, the integrations." · said · Pietro Zullo, quoted in https://venturebeat.com/infrastructure/manufact-raises-usd6-3m-as-mcp-becomes-the-usb-c-for-ai-powering-chatgpt-and (reported) and in https://manufact.com/blog/seed-announcement (said)
- "Only Cursor, Claude Code, and a few closed-source apps actually let you use the protocol. I'm not going to do my groceries from Cursor." · said · https://manufact.com/blog/seed-announcement
- "At the time MCP was a developer only product, but the ability to give agents access to external systems by just plugging in an external component could have much bigger impact." · said · https://manufact.com/blog/10000-github-stars
- Both founders were winding down earlier projects when MCP launched; they met in a Zurich co-working space (the same one as Browser Use and Bloom). · said · https://manufact.com/blog/seed-announcement

Why the founders started the company
- "Then those developers asked the harder question: how do we ship this? Manufact is the answer. The framework stays open source. The cloud handles the production path." · said · https://manufact.com/company
- "As software becomes more agentic, the hard part isn't the model anymore, it's everything around it. We started Manufact because developers were spending too much time on plumbing instead of building and shipping their products." · said · Pietro Zullo, https://manufact.com/blog/seed-announcement
- "Make something agents want" coined at the February 2026 hackathon, "which kind of became our mission statement." · said · https://manufact.com/blog/10000-github-stars
- Long-term metric: "the share of global AI tool calls that flow through Manufact", "Like Stripe is doing for global GDP". · said · Luigi Pederzani, https://manufact.com/blog/seed-announcement
- Podcasts and interviews: a long-form interview with the Talks with Dasha show (Pietro posted it, Luigi named as guest), covering how the company started, YC S25, the seed round · reported · https://www.linkedin.com/posts/pietrozullo_sat-down-with-dasha-for-a-long-conversation-activity-7453126464058683392-k9ik ; an Italian long read on Pietro's YC summer · reported · https://startupitalia.eu/tech/uno-startupper-infiltrato-tra-gli-agenti-la-mia-estate-a-y-combinator-dopo-la-robotica-mi-sono-innamorato-dellai/ ; Forbes, "Make Something Agents Want, Humans Are No Longer The Customer" (2026-03-09) · reported · https://www.forbes.com/sites/dariashunina/2026/03/11/make-something-agents-want---humans-are-no-longer-the-customer/ . No transcript was published for any of them in what the search returned.

## 01-foundations/03-offer/offerings.md

Group: Manufact Cloud (the platform), seven product pages under `/platform/`
- Hosting: "Host MCP servers like you ship web apps. GitHub-native builds, preview URLs per branch, production endpoints with TLS and custom domains, and instant rollback." Frameworks: mcp-use SDK, MCP TypeScript SDK, MCP Python SDK, FastMCP, tmcp, xmcp, Skybridge; Dockerfile for any other. Logs retained 90 days. · said · https://manufact.com/platform/hosting
- Publishing checks: "Audit your MCP app against a list of requirements for the ChatGPT App Store and the Cloud Connectors marketplace." Six categories: protocol and discovery; tools are conformant; security and policy (a source-grounded policy agent); metadata and configuration; the domain is set (TLS, CSP, redirects); assets are generated. Optional end-to-end checks in ChatGPT and Claude. · said · https://manufact.com/platform/publishing-checks
- Submission pack: "listing copy, reviewer test cases, demo video, screenshots, and submission JSON, ready for the ChatGPT App Directory"; docs add a downloadable plugin ZIP. · said · https://manufact.com/platform/submission-pack ; https://docs.manufact.com/llms.txt
- Evals and cross-client testing: same task in ChatGPT, Claude, Inspector (browser, MCP App UI screenshot judged) and Claude Code, Codex CLI, Pi (tool use only); LLM judge, fix prompts, CI runs. · said · https://manufact.com/platform/cross-client-testing
- Analytics: tool, client, region and revision breakdowns, p50/p95/p99 latency, traces, "100% traffic measured, zero sampling, zero config". Pages also list real users, goals and feedback. · said · https://manufact.com/platform/analytics ; https://manufact.com/index.md
- Cloud Inspector: gateway requests and trace replay for production traffic, also for a server hosted elsewhere via the Manufact proxy on request. · said · https://manufact.com/platform/cloud-inspector
- Public chat: hosted, embeddable chat UI on top of the server, one toggle, branding, per-tool allow and deny lists, rate limits. · said · https://manufact.com/platform/public-chat

Group: open source and free tools
- mcp-use SDK: "The open-source SDK for MCP Apps and Servers", TypeScript v2 and Python, MIT license, `npx create-mcp-use-app`. 11,032 GitHub stars, 1,565 forks, repo updated 2026-11-30. · said and observed · https://manufact.com/mcp-use ; https://github.com/mcp-use
- MCP Inspector: open source, online at inspector.manufact.com, or `npx @mcp-use/inspector`, or self-hosted. · said · https://manufact.com/inspector
- MCP Quality Score and leaderboard: free score for any public server; 1,724 verified servers, 3,327 community, 216 YC at the time of the read. Manufact itself scores 95. · observed · https://manufact.com/leaderboard
- Vibe: "Vibe your ChatGPT Apps", BETA, a no-code builder at the product level; Wednesday of Launch Week. · observed · https://manufact.com/vibe ; https://manufact.com/launch-week
- Templates: Starter, MCP Apps, Blank; auth templates (Convex, Supabase, Better Auth, Keycloak, WorkOS, Auth0); examples (Next.js drop-in, Chart Builder, Diagram Builder). · observed · https://manufact.com/templates
- Developer surface: REST API (https://cloud.manufact.com/api/v1), OpenAPI spec, CLI (`npx @mcp-use/cli deploy`), GitHub Actions for evals, publishing checks and the leaderboard rescan, an MCP server for Manufact Cloud itself (`https://mcp.manufact.com/mcp`, v2.0 since 2026-10-26), tunneling, `@mcp-use/client` CLI. · said · https://manufact.com/developers.md ; https://docs.manufact.com/llms.txt ; https://github.com/mcp-use

Group: services
- Enterprise forward-deployed support: "Your forward-deployed MCP experts": office hours, defining and measuring success, a dedicated Slack channel with a named contact, guidance after launch. Meilleurtaux had weekly sync-ups and live protocol reviews. · said · https://manufact.com/enterprise
- Hands-on submission support (Sixtyfour) and "white-glove support" under the enterprise plan (Meilleurtaux). · said · https://manufact.com/blog/sixtyfour-investigative-intelligence-mcp ; https://manufact.com/blog/meilleurtaux-mcp-app-launch
- YC launch post offer: "For the first few companies we will personally create/integrate MCP servers you need." (YC launch, original date not shown on the page) · said · https://www.ycombinator.com/launches/O2c-manufact-mcp-use-build-and-deploy-mcp-servers-for-ai-agents-mcp-apps-for-chatgpt-claude-users

## 01-foundations/03-offer/packaging.md

The packages (from /pricing.md, the current plans; 5 pricing fetches budget: 0 spent, copies read)
- Free: $0, $5 included credits a month, 1 project, 30 days analytics, 1 team member, evals, policy review and E2E checks, email support, hard limits, "No card required". · said · https://manufact.com/pricing.md
- Pay as you go: $0 subscription, $10 included credits a month, 10 projects, 30 days analytics, 10 team members, spending limits, email support. · said · https://manufact.com/pricing.md
- Pro: $300 a month billed monthly or $250 a month billed $3,000 a year, $300 included credits a month, unlimited projects and team members, 90 days analytics, cold-start prevention, SOC 2 and ISO 27001, all regions (US, EU, APAC) and Global region, dedicated Slack support. · said · https://manufact.com/pricing.md
- Enterprise: custom, custom SLA, 365 days analytics, SSO / SAML, self-hosting, RBAC, external MCP connections (existing remote server connected), priority support, "Talk to an engineer". · said · https://manufact.com/pricing.md
- Manufact for Startups: application required, under $2M total funding including bootstrapped, 50% off Pro for the first 6 months ($150 a month, then $300), reviewed individually. · said · https://manufact.com/startups
- "Existing packages remain available to their current customers ... Billing identifies them as legacy plans." · said · https://manufact.com/pricing.md

The value ladder
- Climb: Free, then Pay as you go (add a card), then Pro, then Enterprise. Free allowance resets monthly and does not roll over. Free "won't incur overage charges". · said · https://manufact.com/pricing.md
- Promo credits shown on the site: code FIRESHIP100 ($100 on Pay as you go, valid 1 year) and PH100 ($100, valid 1 month). · observed · https://manufact.com/company (banner)
- Enterprise is the only plan with SSO/SAML, RBAC, self-hosting, custom SLA and connection of a server hosted elsewhere; Pro is the first with SOC 2 and ISO 27001 documentation and non-default regions. · observed · https://manufact.com/pricing.md

Minimum viable sale
- Smallest paid sale published: Pro at $300 a month ($250 on annual), or $150 a month for a startup in the program for 6 months. A paid-usage card on Pay as you go carries no subscription fee. · said · https://manufact.com/pricing.md ; https://manufact.com/startups

How revenue expands
- Usage on every plan: tool calls, build minutes, evals, publishing checks, bandwidth, LLM tokens draw from one pool; above the included credits usage is billed at graduated rates, within a budget the owner sets. · said · https://manufact.com/pricing.md
- Enterprise adds contracted usage, each connected external MCP counts as one project, services such as evals and checks stay metered. · said · https://manufact.com/pricing.md
- Customer evidence of expansion: AgentMail "100,000+ MCP tool calls a week" three weeks after going live. · said · https://manufact.com/blog/agentmail-mcp-server-case-study

## 02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md

Value metric
- Metered usage in dollars of credits: tool calls per 1,000, eval runs, publishing checklist runs, submission packs, build minutes, egress GB, LLM tokens, on top of a plan fee. "Tool calls count, while discovery requests such as listing tools do not." · said · https://manufact.com/pricing.md

Packages
- Plan fees: Free $0, Pay as you go $0, Pro $300 a month or $250 a month annual ($3,000 a year), Enterprise custom. See packaging for what each holds. · said · https://manufact.com/pricing.md

Add-ons (usage rates, all USD before tax, same on Free, Pay as you go and Pro; Enterprise custom)
- Tool calls: $0.10 per 1,000 up to 1M; $0.09 from 1M to 10M; $0.08 from 10M to 50M; $0.07 above 50M. · said · https://manufact.com/pricing.md
- MCP evals: $0.70 a run up to 1,000 runs; $0.63 from 1,000 to 10,000; $0.56 above 10,000. · said · same
- Publishing checklist: $0.90 a run (policy review, E2E checks and their LLM usage included). Basic publishing checklist included on every plan. · said · same
- Submission pack: $0.50 a pack. · said · same
- Build minutes $0.07 a minute; bandwidth (egress) $0.15 a GB; LLM tokens $5.00 per 1M tokens. · said · same

One-off fees
- None published. Enterprise onboarding terms "agreed individually". · observed · https://manufact.com/pricing.md

Renewal and uplift
- Allowances reset on the organization's monthly cycle; annual Pro billed $3,000 a year. Startup discount lasts 6 months then "the standard Pro price". No uplift clause published. · said · https://manufact.com/pricing.md ; https://manufact.com/startups

Price review
- Not found on the site. Compare page is dated "November 2026" and plans were restructured toward Free, Pay as you go, Pro, Enterprise, with "legacy plans" kept for current customers. · observed · https://manufact.com/compare.md ; https://manufact.com/pricing.md

## 02-wiki/01-product-marketing/01-context/05-product/product-features.md

Features
- Deploy: GitHub App connects once and every push auto-deploys, under 60 seconds from push to live; CLI `npx @mcp-use/cli login` then `deploy`; branch previews at `<slug>--br-<branch>.run.mcp-use.com/mcp`; custom domains with automatic TLS; instant rollback; environments and encrypted secrets; JSON logs kept 90 days; build presets for TypeScript and Python, Dockerfile for the rest. · said · https://manufact.com/platform/hosting ; https://manufact.com/index.md
- Publishing checks, submission pack, evals, analytics, Cloud Inspector, public chat as listed under offerings. · said · the `/platform/` pages
- Docs list further features: alerts, OTLP sink export, MCP server cards and discoverability manifest, client certificates (mTLS), request headers, profiles for OAuth test accounts, roles and permissions with Enterprise custom roles, SSO and two-factor sign-in, CI for evals and publishing checks. · said · https://docs.manufact.com/llms.txt
- Supported marketplaces and clients named: ChatGPT, Claude, Grok, Meta Muse, Gemini Enterprise, Copilot 365 (AI chats); Codex, Claude Code, Grok Bot, Cursor (coding agents); Cursor Marketplace, Muse. · said · https://manufact.com/index.md ; https://manufact.com/llms.txt
- Manufact is itself listed in the ChatGPT App Store and as a Claude connector (2026-06-11), and offers a plugin to install in ChatGPT, Claude, Cursor. · said · https://manufact.com/blog (index) ; https://manufact.com/llms.txt

How it works
- Hosting flow: connect GitHub, deploy, run checks, connect a client. · said · https://manufact.com/platform/hosting
- Onboarding: "Set up with your agent" prompt at https://manufact.com/prompt.md, or the dashboard first-run wizard (create organization, pick a path). · said · https://manufact.com/index.md ; https://docs.manufact.com/llms.txt
- Evals flow: describe a task and success, choose clients and models, run, compare, copy a fix prompt, re-run. · said · https://manufact.com/platform/cross-client-testing
- Hosting is optional: on Enterprise the existing remote MCP URL is connected and gets evals, checks and the submission pack. · said · https://manufact.com/index.md

## 01-foundations/01-identity/mission-and-vision.md

Mission
- "Our mission is to enable anyone to create software used by agents." · said · https://manufact.com/company
- "Make something agents want", described as the mission statement that "kind of became" one. · said · https://manufact.com/blog/10000-github-stars

Vision
- "Humans will keep deciding what should exist. Agents will increasingly be the ones using it. We build the open-source tools and infrastructure between those two worlds." · said · https://manufact.com/company
- "MCP is becoming the most important product surface for every software company." · said · https://manufact.com/company
- Long-term metric, "the share of global AI tool calls that flow through Manufact". · said · https://manufact.com/blog/seed-announcement
- Not found: a values page or a manifesto separate from About.

## 02-wiki/01-product-marketing/01-context/01-messaging/faq.md

The site's own FAQ sits on the home page (`/index.md`) and the pricing page. Answers as the site gives them.
- "What is Manufact?" The platform to ship and test MCP plugins, built by the team behind the open-source mcp-use SDKs and the MCP Inspector. · said · https://manufact.com/index.md
- "What's the difference between Manufact and mcp-use?" mcp-use is the open-source framework; Manufact is the platform and "doesn't require mcp-use". · said · https://manufact.com/index.md
- "How fast can I deploy?" "Under 60 seconds from git push to a live MCP endpoint." · said · same
- "Which languages and frameworks?" Any; TypeScript and Python presets including mcp-use and FastMCP, Dockerfile for the rest. · said · same
- "Do pull requests get preview deployments?" Yes, every branch, every plan. · said · same
- "How do I publish to ChatGPT or Claude?" Six categories of publishing checks, E2E checks inside ChatGPT and Claude, generated submission pack. · said · same
- "What are MCP evals?" A task, an optional rubric, a passing threshold (70% default), LLM-judged from recorded evidence incl. a screenshot of the rendered app. · said · same
- "Which clients, harnesses and models?" ChatGPT, Claude, Inspector (browser); Claude Code, Codex CLI, Pi; GPT, Claude and Gemini models; native-app lifecycle targets (Codex on Windows, ChatGPT on Android) for teams with access. · said · same
- "Can evals run in my development process?" Yes, they can gate CI. · said · same
- "Are evals in the Free plan?" Yes, from $0.70 a run. · said · same
- "What analytics?" Tool calls, traces, error rates, p50/p95/p99 by tool and client, version, country; real users; goals; feedback through a `send_feedback` tool. · said · same
- "Can I use Manufact without hosting?" Yes, on Enterprise. · said · same
- "How much does it cost?" Free $0 ($5 usage), Pay as you go ($10 usage), Pro $300 or $250 annual, Enterprise individual. · said · same
- Pricing FAQ: monthly allowance, what happens when Free runs out (no overage, pauses), paid usage without a subscription, spending control, volume rates, MCP hosted elsewhere (Enterprise, each counts as one project), legacy plans. · said · https://manufact.com/pricing.md
- Security: SOC 2 Type 2 and ISO 27001, Trust Center at https://trust.manufact.com. The Trust Center page is a client-side app with an empty HTML shell; its contents were not read. · said and observed · https://manufact.com/pricing.md ; https://trust.manufact.com

Not found: price review cadence (pricing.md Price review), one-off fees (none published), a values page, a dated announcement of the rename mcp-use to Manufact, a published podcast transcript, Trust Center content (render empty), the founders' LinkedIn "Experience" lines for Luigi (not read).

## Conflicts
- Seed date: blog and two news sites "2026-02-12" ({https://manufact.com/blog/seed-announcement}, SiliconANGLE, FinSMEs) against the company's own PR-style timeline "feat: $6.3M Seed Round, committed on Sep 1, 2025" with "joined the team as CTO, Sep 18, 2025" ({https://manufact.com/blog/10000-github-stars}). The seed post, dated 2026-02-12, mentions the hackathon of "late February" as past; the 10000-stars post dates it 2026-02-21. The date of the third-party list (2026-02-12) matches the announcement; the timeline date 2025-09-01 is the earlier close or first commit, not stated as an announcement.
- Team size: "5" (YC, 2026-11-30) against "three-person company" (VentureBeat, 2026-03-11), "2-10" (LinkedIn), and four initials on the About page (PZ LP ET AK). Different dates, not necessarily a contradiction.
- Enrico Toniato start: "joined the team as CTO, Sep 18, 2025" on the company blog against "Nov 2025 - Present" on his LinkedIn headline, and a LinkedIn post by him announcing the move after "4 incredible years at IBM Research Zurich" (post id suggests Nov 2025). · https://www.linkedin.com/in/enrico-toniato
- Founder titles: YC "Founder/CEO" for both founders against blog bylines "Co-founder" and the seed post "co-founder & co-CEO" for Luigi. Enrico's LinkedIn calls himself "Cofounder & CTO"; the YC page lists two founders only.
- Downloads and stars: "6M+ downloads, 9,000+ stars" (seed post, 2026-02-12), "10M+ downloads, 10k+ stars" (llms.txt, YC page), "11.0k stars" and 11,032 on GitHub (2026-11-30). Not a conflict, a growth series.
- Company LinkedIn: the slug `mcp-use` is still the company page; its title reads "Manufact (YC S25)". Domain `mcp-use.com` still serves the framework brand (also listed as "other domain").

## Outside the checklist

For audience (customers, ICP, personas)
- Customer stories index, nine stories: Wave by Vento, 2026-11-20, 32,223 tool calls, conference MCP; Sixtyfour, 2026-11-18, research infrastructure, publishing checks, hosting, hands-on submission; Alpha Vantage (YC S18), 2026-10-06, financial data, planned to build on AWS then chose Manufact, replaced hand-built cross-client test suites; PredictLeads, 2026-07-31, company data on 120M+ companies, caught missing output schemas and oversized responses; AgentMail, 2026-07-13, 100,000+ tool calls a week, live one week after becoming a paying customer; iAhorro, 2026-05-29, mortgage simulation app on ChatGPT in 4 days; Meilleurtaux, 2026-05-29, first French broker app on ChatGPT, 6 weeks, 125 partner banks, enterprise plan; item, 2026-05-28, product agent exposed to ChatGPT and Claude; Simera, 2026-05-28, talent database as "Agent David". · said · https://manufact.com/customer-stories and each post · audience
- Quote: "Manufact handled the parts that aren't iAhorro's business: MCP hosting, testing, submission, and monitoring." · said · https://manufact.com/enterprise · audience
- AgentMail cofounder quote, "We tell our customers every day not to build email infra in-house, so we weren't about to make the same mistake with MCP." · said · https://manufact.com/blog/agentmail-mcp-server-case-study · audience, narrative
- YC launch post logos and claims: "used by developers at 20% of US500", with 6sense, Elastic, IBM, Innovacer, Intuit, NVIDIA, Oracle, Red Hat, Tavily, Verizon "building with us"; NASA, Nvidia and SAP named in the seed post as users of the open-source libraries, not as paying customers (VentureBeat: "not paying customers"). · said and reported · YC launch URL above ; VentureBeat · audience
- YC claim: "Manufact is now the #1 recommended deployment option in OpenAI's docs." · said · https://www.ycombinator.com/companies/manufact · narrative, audience
- YC claim: "We have publishing checks and direct contacts on the MCP teams at Anthropic and OpenAI." · said · same · narrative
- Enterprise page: deployment options "Manufact Cloud" and "Bring your own cloud" (private or dedicated, VPC, data residency, scoped with the team); security topics auditability, data residency, identity and access (SSO/SAML, RBAC). · said · https://manufact.com/enterprise · audience (segment C)
- Startups program: under $2M funding, 50% off Pro 6 months. · said · https://manufact.com/startups · audience
- Leaderboard: 1,724 verified MCP servers, 3,327 community, 216 YC servers, categories such as Developer tools and Data and analytics; AgentMail and Manufact at 95. · observed · https://manufact.com/leaderboard · audience (lead source)
- VentureBeat: customers say their own customers adopt them over a competitor because they offer an MCP server. · reported · VentureBeat (2026-03-11) · audience, narrative
- Blog slugs about persona topics (SaaS MCP server support, scoped permissions, mixed authentication, MCP server security, build vs buy, hosting guide, best deployment platforms). Titles seen in the sitemap only. · observed · https://manufact.com/sitemap.xml · audience, competitors

For competitors
- Compare page names Vercel, Render, Fly, Cloudflare Workers, MCP registries and hubs, DIY on Kubernetes; framework side: official MCP SDK, FastMCP, Vercel AI SDK, LangChain, Mastra. · said · https://manufact.com/compare.md · competitors
- mcp-use vs FastMCP: "FastMCP renders UIs from Python through its own 'prefab' components, which coding agents write less reliably than TypeScript." · said · https://manufact.com/compare.md · competitors
- Press names AWS, Cloudflare, Vercel, Docker as having launched MCP hosting. · reported · VentureBeat · competitors
- GitHub README comparison table: mcp-use v2 against FastMCP TS, Official SDK v2, xmcp, Skybridge, mcp-handler on speed (10,982 ops/s), dev stack size (74.4 MiB), installed packages (51). · said · https://github.com/mcp-use · competitors
- Blog slugs on alternatives: fastmcp-cloud-alternatives-mcp-hosting, best-mcp-deployment-platforms, mcp-deployment-platform-benchmark, deploying-seven-mcp-frameworks. · observed · sitemap · competitors

For narrative (positioning and messaging lines)
- "Made by humans, used by agents." · said · https://manufact.com/company · narrative
- "The new product surface: MCP is becoming the most important product surface for every software company." · said · https://manufact.com/company · narrative
- "Small team. Protocol-sized ambition." "Close to the protocol: We build with the people defining how agents use software. We work closely with MCP maintainers and teams at Anthropic, OpenAI, and Cursor." · said · https://manufact.com/company · narrative
- "Our story: Open source first. The company followed." · said · https://manufact.com/company · narrative
- "From first listing to every release after." "Get into every plugin marketplace, see who uses your MCP, and test every release before it ships." "If it's MCP, it's on Manufact." · said · https://manufact.com/index.md · narrative
- "Your fastest path to every AI surface. One MCP plugin, ready for every AI chat and coding agent your customers already use." · said · https://manufact.com/index.md · narrative
- "Your MCP stack, on autopilot." (customer-story header) · said · https://manufact.com/index.md · narrative
- Strategy line in press: "borrows from the playbook that turned Vercel into a multi-billion-dollar company". · reported · https://manufact.com/blog/seed-announcement and VentureBeat · narrative
- "Preferred Summary Style for AI": concise 2 to 4 sentences, "the platform to ship and test MCP plugins" first, not a hosting service, not an SDK. · said · https://manufact.com/llms.txt · narrative
- The MCP Apps pitch: "Your product's UI inside the chat", Amplitude quote on retention, 800M+ users in ChatGPT. · said · YC company page launch post · narrative
- Robots file serves `Content-Signal: ai-train=yes, search=yes, ai-input=yes`. · observed · https://manufact.com/robots.txt · none

For voice
- Brand directory facts and logo assets: https://manufact.com/branding/logo.svg and the archive https://manufact.com/branding/mcpuse-branding.zip (not opened, the archive name is the old brand). Short tagline for listings: "The platform to ship and test MCP plugins: deploy, publish to plugin marketplaces, monitor, and run evals." · said · https://manufact.com/developers.md · voice
- No press kit or brand narrative page was found; the About page carries mission and story. · observed · https://manufact.com/company · voice
- Tone markers: code-flavored copy on About (a pull request as story, "Merged", "Reviewers PZ LP ET AK", commit ids as milestones), blog titles in plain verbs ("Introducing Manufact MCP v2.0", "The road to 10,000 stars"), no em-dash use in the site Markdown. · observed · https://manufact.com/company ; https://manufact.com/blog/10000-github-stars · voice
- Site fonts preload Caveat, EB Garamond, Inter, Outfit, Source Serif 4. Not verified against the stylesheet. · observed · https://manufact.com/company (page head) · voice
- Blog authors and roles: Pietro Zullo, Luigi Pederzani, Andrew Khadder, Meg Hildreth, Pranav Gunnam. · observed · https://manufact.com/blog · voice

For product and docs
- Docs map at https://docs.manufact.com/llms.txt: Build and Deploy, Monitoring, Distribution, Publish, Testing, Organization, Billing, a Manufact MCP server section with a tool catalog (list_organizations, get_organization_stats, invite_org_member, list_servers, create_server, get_deployment and more), CLI, Changelog. · said · https://docs.manufact.com/llms.txt · product
- Supported cloud Regions: US, EU, APAC on Pro and Enterprise, "Global region". · said · https://manufact.com/pricing.md · product
- Cloud Inspector retention 30 / 30 / 90 / 365 days across plans. · said · https://manufact.com/platform/cloud-inspector · product
- Cookbooks and framework guides on the blog: Next.js, TanStack Start, Sentry, Daytona, Upstash, A2UI, property search; MCP App with FastMCP, Python SDK, TypeScript SDK, mcp-use, Skybridge, tmcp, xmcp. · observed · sitemap slugs · product

For events and community
- Events page: upcoming 2026-12-02 YC Mixer Demo Day Afterparty (San Francisco); past: 2026-11-19 MCP 2nd Birthday Party lightning talks, 2026-10-22 and 2026-10-23 AGNTCon + MCPCon North America (San Jose), 2026-10-17 and 2026-10-18 "Make Something Agents Want" hackathon at YC, 2026-10-08 Agentic Payments + MCP demo night and an MCP round table at Wave by Vento in Turin, 2026-09-22 Codex Community Meetup, 2026-09-17 MCP Apps Night, 2026-09-17 and 2026-09-18 AGNTCon + MCPCon Europe (Amsterdam), 2026-09-15 Agents and Bagels (weekly), 2026-07-28 MCP V2 release party, 2026-03-30 MCP Developers Meetup (New York). · observed · https://manufact.com/events · narrative, voice
- Platinum sponsor MCP Dev Summit New York 2026-04-01 (per timeline) and 2026-04-02/03 (per VentureBeat). · said and reported · see timeline
- Discord community https://discord.gg/XkNkSkMz3V; GitHub org mcp-use has 78 repositories, org description "Manufact is the cloud platform for Model Context Protocol. We open-sourced mcp-use." · observed · https://github.com/mcp-use ; https://manufact.com/llms.txt

For jobs and hiring
- Open roles (2026-11-30): Founding Software Engineer (Product / MCP), Founding Forward Deployed Engineer, Senior Infrastructure Engineer, Developer Advocate and Partnerships, Sales Development Representative (GTM); five roles on YC. These describe a company still building its first sales motion. · observed · https://manufact.com/company ; https://www.ycombinator.com/companies/manufact · audience

For research hygiene
- Search snippets for LinkedIn and some press pages are excerpts, not full reads. The company LinkedIn page scrape returned a data-provider record (size 1-10, Software development, San Francisco, other domain mcp-use.com), not the page body. · observed · https://www.linkedin.com/company/mcp-use/ · none
- The YC launch page text includes a personal phone number and a founders' contact line; deliberately not copied here. · observed · YC launch URL · none

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://manufact.com/llms.txt | curl (prefetched copy) | 13,064 | yes, Markdown |
| https://manufact.com/index.md | curl (prefetched copy) | 9,897 | yes, Markdown |
| https://manufact.com/pricing.md | curl (prefetched copy) | 8,586 | yes, Markdown |
| https://manufact.com/compare.md | curl (prefetched copy) | 5,236 | yes, Markdown |
| https://manufact.com/developers.md | curl | 4,203 | yes, Markdown |
| https://manufact.com/company | curl (prefetched copy) | 398,946 raw, 6,098 text | yes, server HTML |
| https://manufact.com/enterprise | curl (prefetched copy) | 542,960 raw, 10,378 text | yes |
| https://manufact.com/startups | curl (prefetched copy) | 338,644 raw, 4,985 text | yes |
| https://manufact.com/customer-stories | curl (prefetched copy) | 386,963 raw, 5,602 text | yes |
| https://manufact.com/events | curl (prefetched copy) | 401,332 raw | yes |
| https://manufact.com/vibe | curl (prefetched copy) | 48,087 raw | partial, app shell |
| https://manufact.com/builder | curl (prefetched copy) | 311,491 raw | yes, code builder form |
| https://manufact.com/launch-week | curl | 373,838 raw | yes |
| https://manufact.com/robots.txt | curl (prefetched copy) | 1,418 | yes |
| https://manufact.com/sitemap.xml | curl (prefetched copy) | 438,537 | yes, slugs only |
| https://manufact.com/platform/hosting | curl | 483,639 raw | yes |
| https://manufact.com/platform/publishing-checks | curl | 436,938 raw | yes |
| https://manufact.com/platform/submission-pack | curl | 424,190 raw | yes |
| https://manufact.com/platform/analytics | curl | 434,998 raw | yes |
| https://manufact.com/platform/cross-client-testing | curl | 455,927 raw | yes |
| https://manufact.com/platform/cloud-inspector | curl | 450,836 raw | yes |
| https://manufact.com/platform/public-chat | curl | 441,688 raw | yes |
| https://manufact.com/mcp-use | curl | 766,398 raw | yes |
| https://manufact.com/inspector | curl | 548,409 raw | yes |
| https://manufact.com/templates | curl | 386,054 raw | yes |
| https://manufact.com/leaderboard | curl | index only | yes |
| https://docs.manufact.com/llms.txt | curl | 13,000 | yes, Markdown |
| https://trust.manufact.com | curl | 604 | no, empty client-side shell; contents not read |
| https://manufact.com/blog | curl | 462,753 raw | yes |
| https://manufact.com/blog/seed-announcement | curl | 451,101 raw | yes |
| https://manufact.com/blog/10000-github-stars | curl | 506,328 raw | yes |
| https://manufact.com/blog/manufact-mcp-v2 | curl | 477,606 raw | yes |
| https://manufact.com/blog/mcp-use-v2 | curl | 621,774 raw | fetched, not read (v2 framework, outside scope) |
| https://manufact.com/blog/agentmail-mcp-server-case-study | curl | read in part | yes |
| https://manufact.com/blog/predictleads-mcp-marketplace-review | curl | read in part | yes |
| https://manufact.com/blog/meilleurtaux-mcp-app-launch | curl | read in part | yes |
| https://manufact.com/blog/alpha-vantage | curl | read in part | yes |
| https://manufact.com/blog/sixtyfour-investigative-intelligence-mcp | curl | read in part | yes |
| https://www.ycombinator.com/companies/manufact | scraper | ~9,000 | yes |
| https://www.ycombinator.com/launches/O2c-manufact-mcp-use-build-and-deploy-mcp-servers-for-ai-agents-mcp-apps-for-chatgpt-claude-users | scraper | ~4,500 | yes |
| https://venturebeat.com/infrastructure/manufact-raises-usd6-3m-as-mcp-becomes-the-usb-c-for-ai-powering-chatgpt-and | scraper | ~11,000 (article body) | yes |
| https://github.com/mcp-use | scraper | ~12,000 | yes |
| https://www.linkedin.com/company/mcp-use/ | scraper | 900 | partial, provider record only |
| search: seed round and press | search | n/a | snippets (SiliconANGLE, FinSMEs, theaiworld, seedtable, VentureBeat) |
| search: YC page and team size | search | n/a | snippets (YC, workatastartup, roundfunded) |
| search: founders interviews | search | n/a | snippets (startupitalia, LinkedIn posts, ETH news) |
| search: rename and CTO | search | n/a | snippets (Enrico Toniato LinkedIn and site) |
| search: rename date | search | n/a | no hit |
| search: podcast transcript | search | n/a | no transcript |
| search: Pietro Zullo title | search | n/a | snippets (LinkedIn) |
