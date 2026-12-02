---
status: emergent
scope: company
description: "Manufact audience evidence from 30 public sources"
last-reviewed: 2026-11-30
tags: [research, onboarding]
related: []
---

# Manufact, audience from public sources

Fetched 2026-11-30, 30 sources. Two questions kept apart: who Manufact SAYS it serves, and who is visibly buying. Customer stories are read from the raw HTML of each post (curl with `Accept: text/markdown` returned HTML, stripped locally).

## Customers, the nine stories (proof of who buys)

Wave by Vento (event, Italy)
- Wave by Vento, formerly Italian Tech Week, "brought 10,000 founders, investors, and tech operators to OGR Torino on October 7-9, 2026"; conference MCP server for ChatGPT and Claude · said · https://manufact.com/blog/wave-by-vento-conference-mcp-server
- Sector: conferences and events, consumer-facing audience. Shipped: a conference MCP server, built by Manufact with mcp-use, hosted on Manufact Cloud, published to "both the ChatGPT Plugins and Claude Connector directories" · said · same
- Led on their side by the Event Manager (role quoted: "Our team's job was to gather all the information attendees would need ... Manufact took it from there and handled the whole technical side") · said · same. No engineer named: the client supplied content, Manufact did the build.
- Trigger: attendees searched the website and app by hand; wanted them to use the LLMs "they used each day" · said · same
- Outcome: 32,223 tool calls; 31,871 successful, 352 errors; 784 distinct users across ChatGPT and Codex; peak day 11,236 calls; ChatGPT 15,086, Claude 8,560, Codex 4,195 · said · same. Published 2026-11-20.

Sixtyfour (research infrastructure)
- "builds research infrastructure to help teams investigate people and companies" for risk, threat and fraud work · said · https://manufact.com/blog/sixtyfour-investigative-intelligence-mcp
- Had "already built an MCP server" and came for "publishing checks, submitting to ChatGPT and Claude, client compatibility, hosting, and deployment" · said · same. Segment A pattern, built before the platform was chosen.
- Led by "Sixtyfour's engineers" (role only, no title) · said · same. Size not stated.
- Trigger: "Building the MCP server was the first step. Sixtyfour also needed to keep up with all of the maintenance" · said · same. Outcome: publishing-check findings resolved, submission to both directories handled, runtime logs tied to its own monitoring. No usage number. Published 2026-11-18.

Alpha Vantage (financial data, YC S18)
- "makes institutional-grade financial data available to anyone who wants to build on it"; users "range from solo developers and retail investors to fintech companies and large enterprises" · said · https://manufact.com/blog/alpha-vantage
- Plan was to "build their MCP the way most API companies would: by standing up its own hosting stack on AWS, Azure, or GCP"; chose Manufact because of "manual testing, prompt evaluation, and hand-built test suites" per client (Claude, ChatGPT, Gemini, Microsoft Copilot) · said · same. Segment B pattern.
- Led by the company's engineers (quoted as the company, no role). Outcome: "hosting, feature deployment, cross-client testing, monitoring, and analytics" on Manufact; no number. Published 2026-10-06.

PredictLeads (company data)
- "sells company intelligence with structured data on 120M+ companies: news, hiring signals, firmographics" · said · https://manufact.com/blog/predictleads-mcp-marketplace-review
- Trigger: hand review by OpenAI and Anthropic, "each blind round trip consumes weeks". Pre-submission checks found missing output schemas and responses too large for ChatGPT to use · said · same
- Outcome: "PredictLeads is approved and their MCP is now live" · said · same. Author is Manufact's GTM Lead. Published 2026-07-31. Their lead role not named.

AgentMail (email infrastructure for agents)
- "builds email infrastructure for AI agents"; a "ten-person team" per its cofounder · said · https://manufact.com/blog/agentmail-mcp-server-case-study
- Led by a cofounder: "We tell our customers every day not to build email infra in-house, so we weren't about to make the same mistake with MCP." and "a quarter of eng time for a ten-person team, minimum" · said · same
- Trigger: users start agents from "Claude, ChatGPT, and Cursor directly"; MCP "was never a checkbox integration". Outcome: server in production one week after becoming a paying customer; "100,000+ MCP tool calls a week" (index card); six figures of weekly calls by week 3 · said · same. Published 2026-07-13.

iAhorro (consumer finance, Spain)
- "Spain's leading independent mortgage advisor" · said · https://manufact.com/blog/iahorro-mcp-app-launch
- Shipped: a ChatGPT mortgage simulation app calling its own pricing API, with a lead handoff to its CRM and then to an advisor; live for ChatGPT users in Spain · said · same
- Trigger: "More mortgage questions are starting in ChatGPT"; "no previous experience with the ChatGPT App Store, and no bandwidth to figure out submission and post-launch monitoring" · said · same. Segment A pattern.
- Outcome: first deployable build in four working days; publishing checks run before submitting, fixes "in an afternoon", "the app went into the store on the first try"; analytics on call volume and drop-off before `request_callback` · said · same. Role of who led it not named. Published 2026-05-29.

Meilleurtaux (consumer finance, France)
- "one of the largest credit and mortgage brokers in France"; founded 1999; "one of the largest omnichannel financial services brokerage platforms in France, covering credit, insurance, and investments"; 125 partner banks · said · https://manufact.com/blog/meilleurtaux-mcp-app-launch
- Roles on their side: "Damien on product and tech, Emeline on PMO, Dimitri as tech lead" (first names only here; roles kept) · said · same. Their QA team and product managers could not "spin up a local MCP server", so the hosted Inspector was the unblock.
- Trigger: "AI First" strategy inside "a broader plan to double the size of the group within three years"; internal AI already on Salesforce Agentforce · said · same
- Outcome: "first broker in France to launch a dedicated mortgage lending app inside ChatGPT" on 2026-05-29; live in "less than 6 weeks"; enterprise plan with "weekly sync-ups and live reviews" · said · same. Segment A on an enterprise contract.

item (agent product)
- "item's product is an agent. It lives inside their Next.js app" · said · https://manufact.com/blog/item-customer-case-study. Sector and size not stated.
- Trigger: "their customers started asking ... can we use item from our own agents?" Shipped: MCP server in the same Next.js source tree, reusing AI SDK tools, plus the agent itself exposed as one tool · said · same
- Outcome after "about a week live": outside agents "prefer to ask the agent"; no number. Led by their engineering team, no role named. Published 2026-05-28.

Simera (remote talent marketplace)
- Database of pre-screened remote developers, designers and marketers · said · https://manufact.com/blog/simera-agent-david
- Shipped "Agent David", first an MCP server, then an MCP app with interactive React views in ChatGPT and Claude, also embedded at simera.io/agent-david and used by its own operations team · said · same
- Trigger: customers "could not self-serve"; "Even a simple query meant waiting for a teammate". Led by "Simera's engineering team" (role only). Outcome: qualitative, no number; roadmap of interview scheduling and skill assessment · said · same. Published 2026-05-28.

Pattern across the nine, as shown: 4 API or data companies (Alpha Vantage, PredictLeads, Sixtyfour, AgentMail), 2 consumer financial brokers (iAhorro, Meilleurtaux), 1 marketplace (Simera), 1 agent product (item), 1 events organiser (Wave by Vento). Four of nine are European (Spain, France, Italy). Where a role is named it is a cofounder (AgentMail), an Event Manager (Wave), product, PMO and tech lead (Meilleurtaux), otherwise "engineers". Only Meilleurtaux names the enterprise plan. · observed · the nine URLs above

## Open-source users, kept apart from customers

- "used by developers at 20% of US500", with 6sense, Elastic, IBM, Innovacer, Intuit, NVIDIA, Oracle, Red Hat, Tavily, Verizon "building with us" · said · https://www.ycombinator.com/launches/O2c-manufact-mcp-use-build-and-deploy-mcp-servers-for-ai-agents-mcp-apps-for-chatgpt-claude-users (via the company evidence file)
- The same "20 percent of US 500 companies" claim repeated by a news wire; seed post names NASA, Nvidia and SAP as open-source library users · reported · https://pulse2.com/manufact-6-3-million-seed-funding-raised-to-power-mcp-based-agents-and-chatgpt-apps/ ; the VentureBeat note "not paying customers" is in the company evidence file
- GitHub: mcp-use "10k GitHub stars and ~10M+ downloads" · said · https://www.ycombinator.com/companies/manufact
- Note: Intuit shows both as an open-source name and as an employer hiring for MCP (see jobs). That is two facts, not one customer.

## Job ads at companies like the customers (public boards, LinkedIn via the search provider)

Search snippets only, not full reads. Titles and what the ad says the role owns:
- Senior Software Engineer, AI Developer Experience at Sanity (content platform): "Advance our MCP server, add new capabilities, tools, and integrations that let AI agents interact deeply with Sanity's content platform" · observed · https://www.linkedin.com/jobs/view/senior-software-engineer-ai-developer-experience-at-sanity-4255077332
- Product Manager, Developer Platform at Figma (San Francisco): "deeply technical Product Managers to own the developer platform: Figma's MCP Server, REST API, and key first-party integrations" · observed · https://www.linkedin.com/jobs/view/product-manager-developer-platform-at-figma-4438386808
- Principal Product Manager, Mailchimp API & MCP Strategy at Intuit: "Define and lead a bold, multi-year vision and strategy for Mailchimp's public API platform, developer portal, and official MCP server as first-class surfaces" · observed · https://www.linkedin.com/jobs/view/principal-product-manager-mailchimp-api-mcp-strategy-at-intuit-4463698814
- Staff / Senior Growth Product Manager at OpusClip (Mountain View): "You've launched a product inside an AI agent platform (an MCP server, connector, ChatGPT app, or plugin) and driven its adoption" as a bonus · observed · https://jobs.ashbyhq.com/opusclip/17808b7b-9fab-4794-bb0c-a9ff6664982f
- Software Engineer, Platform at Numeral (San Francisco): "Build and evolve our public API and MCP server, making it easy for customers, developers, and AI tools to work with Numeral" · observed · https://www.linkedin.com/jobs/view/software-engineer-platform-at-numeral-4476367826
- Software Engineer, Full Stack (Agentic AI) at Sift: "Develop and maintain Sift's MCP server, the tool surface that lets both our agents and our customers' AI tools query telemetry directly" · observed · https://www.linkedin.com/jobs/view/software-engineer-full-stack-agentic-ai-at-sift-4443990918
- Senior Technical Content Manager at Plain (San Francisco, Series A): "We just shipped MCP Apps inside Claude and ChatGPT" · observed · https://www.linkedin.com/jobs/view/senior-technical-content-manager-at-plain-4494086074
- Senior MCP / AI Integration Engineer at Clinvvo (Bengaluru): "build a production MCP server that connects the Clinvvo platform to AI assistants" · observed · https://in.linkedin.com/jobs/view/senior-mcp-ai-integration-engineer-at-clinvvo-4482212929
- Founding AI Engineer at Klavis AI (Bay Area): "Design, implement, and operate secure MCP server" · observed · https://www.linkedin.com/jobs/view/founding-ai-engineer-at-klavis-ai-4278470686
- Senior Software Engineer, AI Gateway at Docker: "OpenAI-compatible interface and MCP server" among gateway features · observed · https://jobs.ashbyhq.com/docker/ed0ec3c2-aa74-4d81-97d9-f99e6b47d078
- Senior AI Applied Engineer, Product Engineer at Artefact: "Build the connectors your use case needs, for example an MCP server for one business tool" · observed · https://ca.linkedin.com/jobs/view/senior-ai-applied-engineer-%E2%80%93-product-engineer-at-artefact-4493601646
- Internal Tools Engineer at Nutrient lists an MCP server in its stack · observed · https://www.linkedin.com/jobs/view/4494132173
- Vyra (AI video editor) site on Work at a Startup shows "Claude Desktop, ChatGPT app, Cursor ... MCP server" as surfaces · observed · https://www.workatastartup.com/companies/vyra/website
- Reading: the ad titles split into engineers who own the server (Sanity, Numeral, Sift, Clinvvo, Klavis) and product managers who own the platform surface (Figma, Intuit, OpusClip). No ad found that names the ChatGPT or Claude store listing as the job. The jobs search tool returned no rows for three title-word queries (28 and 20 postings read, none matched), so the list above comes from web search snippets. · observed · jobs search, 2026-11-30

## Competitors' customers (read from the competitors file, not researched again)

- Alpic, eleven named: Kiwi.com, Clarifeye, Bitmovin, TwelveLabs, Awaze, Facile.it, Novasol, Touchstream, AirHelp, PGA of America, Snipp; headlines such as "First ChatGPT app in Italian energy comparison" (Facile.it) and "First flight booking app in the Claude Connector Directory" (Kiwi.com); quote from a VP of Growth and Brand at Kiwi.com · said · https://alpic.ai/case-studies · https://alpic.ai/solutions/cloud
- Alpic six industry pages: Travel, Retail, Insurance, Luxury, Skincare, B2B · observed · https://alpic.ai/sitemap.xml
- FastMCP Gateway by Prefect: one quote from a Head Trader at Nitorum Capital; "Prefect products run in production at 2,000+ customers" (Prefect family, not the gateway); buyer "teams deploying to thousands of users" · said · https://www.prefect.io/fastmcp/hosting ; https://www.prefect.io/fastmcp
- Mcpfy logos, indirect: emergence, Sabadell, Smile, ARGENISS, WebSeo, docfyn, creagia, DifferentByte, Zerone · observed · https://www.mcpfy.ai/
- Vercel: no MCP case study found · observed · see competitors file
- Overlap: Alpic's customers sit in consumer travel, retail and finance; Manufact's sit in data, finance and events. Consumer finance is on both sides (Facile.it with Alpic, iAhorro and Meilleurtaux with Manufact). · observed · the pages above

## Who lists in the ChatGPT app directory and the Claude connectors directory

- ChatGPT launch partners were seven pilots: Booking.com, Canva, Coursera, Expedia, Figma, Spotify, Zillow; the App Directory then opened to third-party submissions · reported · https://venturebeat.com/technology/openai-now-accepting-chatgpt-app-submissions-from-third-party-devs-launches
- "300+ app integrations six months after its launch" with "sluggish adoption" · reported · https://www.facebook.com/Techmeme/posts/openais-chatgpt-app-store-now-has-300-app-integrations-six-months-after-its-laun/1380606377435006/ ; also https://www.latimes.com/business/story/2026-03-30/chatgpt-app-store-falters-six-months-after-launch
- "ChatGPT's app directory passed 4,000 listings nine months after it opened. 41.9% of them sit in two categories: productivity (989) and business" · reported · https://www.linkedin.com/posts/30plays_chatgpts-app-directory-passed-4000-listings-activity-7523066027962679296-gj-Q (third-party post, snippet only). The 300 and 4,000 counts are different dates and different sources, not reconciled here.
- ChatGPT for Sales: "more than 30 partner apps including Salesforce and HubSpot", Gong, Docusign, Apollo, Clay, ServiceNow CPQ · reported · https://mlq.ai/news/openai-launches-chatgpt-for-sales-with-a-sales-plugin-and-more-than-30-partner-apps-including-salesforce-and-hubspot/
- Claude connectors: "Anthropic's directory listed 1,127 of them on 15 November 2026" · reported · https://whizi.io/resources/claude-connectors/ ; against "310 companies using Claude Connectors" detected by a crawler · reported · https://bloomberry.com/data/claude-connectors/ ; against "50+" in an older guide · reported · https://www.usecarly.com/blog/claude-connectors/ ; and "278 connectors, 31 categories" on 2026-04-13 · reported · https://github.com/rdmgator12/awesome-claude-connectors (counts differ by date and method)
- Kinds of company, from the above: consumer apps (Spotify, Zillow, Booking.com, Expedia), design and work tools (Canva, Figma), education (Coursera), and sales and business SaaS (Salesforce, HubSpot, Gong, Apollo, Clay). The two directories' own pages were not read (client-rendered). · reported

## Segments, the facts that show who is in each

Segment A, the first listing
- Who: companies with an MCP server or an early prototype and no store experience: iAhorro ("no previous experience with the ChatGPT App Store"), Sixtyfour (server built, needed publishing checks and submission), PredictLeads (pre-submission checks), Meilleurtaux (first French broker on ChatGPT), Wave by Vento · said · the story URLs above
- Trigger: a launch date, or hand review where "each blind round trip consumes weeks" · said · PredictLeads and iAhorro posts
- Budget line, as shown: the iAhorro and Meilleurtaux posts say Manufact took "MCP hosting, testing, submission, and monitoring"; Meilleurtaux was on the enterprise plan; plans are Free $0, Pay as you go (no subscription), Pro $300 a month or $250 a month billed $3,000 a year, Enterprise by contact; startups under $2M raised get 50% off Pro for 6 months · said · https://manufact.com/pricing.md ; https://manufact.com/startups
- What they use today: a self-built prototype (iAhorro, "a first version of the MCP server in a few days"), Sixtyfour's own server; competitor store help (Alpic Studio, Alpic submission helper) · said and observed · stories above; competitors file
- Not found: who signs the budget on the client side for any of these.

Segment B, every release after
- Who: already-listed companies that run releases across clients: Alpha Vantage ("every one meant manual testing, prompt evaluation, and hand-built test suites the team would have to rewrite whenever a client changed"), AgentMail (100,000+ calls a week, dashboard per tool and client), Wave by Vento (per tool and per client analytics) · said · story URLs above
- Trigger: "Each new client adds another surface to test" (Alpha Vantage); a rejection by a store reviewer · said · same
- Budget line: engineering time, framed as "a quarter of eng time for a ten-person team" (AgentMail) and "engineering and product cycle time" (Alpha Vantage); evals cost "$0.70 each" from the FAQ · said · https://manufact.com/index.md
- What they use today: AWS, Azure or GCP hosting plus hand-built test suites (Alpha Vantage, planned); DIY (AgentMail, considered) · said · same
- Not found: a customer that named a number saved in cost.

Segment C, MCP across the company
- Who: the enterprise page speaks to "Take MCP from a team experiment to a company capability", for internal agents and customers alike; the evidence of a buyer is Meilleurtaux (group, "AI First", Agentforce running) and the 20%-of-US500 claim, which counts open-source use, not purchase · said · https://manufact.com/enterprise ; story above
- Trigger as stated: "Your teams shouldn't have to build the same infrastructure twice"; bring "your security team into the conversation early" · said · https://manufact.com/enterprise
- What it asks for: SOC 2 Type II and ISO 27001, audit logs and export, data residency, SSO/SAML and RBAC, self-hosting and bring your own cloud, a named contact, dedicated Slack, office hours · said · same ; https://manufact.com/pricing.md
- Budget line: Enterprise, "Contact sales for custom pricing", 365 days of analytics, custom SLA · said · pricing
- What they use today: Salesforce Agentforce (Meilleurtaux), internal builds; the competitors' enterprise tier (Alpic bring-your-own-cloud, SAML and SCIM; Prefect gateway for thousands of users) · said · stories and competitors file
- Not found: any named customer that bought on the enterprise path for an internal, employee-facing MCP. The only enterprise customer shown is Meilleurtaux, and its app faces customers.

## Personas, what each owns and is measured on

CTO or VP Engineering
- Only a cofounder voice found on a customer side (AgentMail's cofounder), who frames the decision as build against buy and counts engineering weeks · said · https://manufact.com/blog/agentmail-mcp-server-case-study
- Manufact's own enterprise page asks for "your architecture, security requirements, and rollout plans" · said · https://manufact.com/enterprise
- Manufact's CTO is reported as Enrico Toniato, a former IBM Research tech lead (not a buyer, a vendor reference) · reported · https://pulse2.com/manufact-6-3-million-seed-funding-raised-to-power-mcp-based-agents-and-chatgpt-apps/
- Not found: a customer CTO or VP Engineering named in any story.

AI or platform engineer
- Customer-side "engineers" run the builds in Sixtyfour, Alpha Vantage, item and Simera; Meilleurtaux names a tech lead · said · stories above
- Job ads: Sanity, Numeral, Sift, Clinvvo, Klavis, Docker, Artefact, Nutrient, each one asks an engineer to own the MCP server, from "build and evolve" to "operate secure MCP server"; seniority runs senior, founding and platform · observed · the ad URLs above
- Measured on, as the posts frame it: first build in four days (iAhorro), approval at first submission, calls per week, error rate, per-client reliability · said · story URLs

Product manager of the AI channel
- Meilleurtaux: "Damien on product and tech", and its QA team and product managers needed a way to test without a developer; iAhorro tracked "drop-off and conversion at each step" · said · stories above
- Job ads: Figma ("deeply technical Product Managers to own the developer platform: Figma's MCP Server"), Intuit (Principal Product Manager, API and MCP Strategy), OpusClip (growth PM who has launched in an agent platform) · observed · the ad URLs above
- Measured on: adoption in the agent channel (OpusClip), the platform's reach as a first-class surface (Intuit), funnel conversion (iAhorro) · said and observed · same

## The FAQ, last

- The home FAQ on index.md (14 questions) covers what Manufact is, mcp-use against Manufact, deploy speed, languages, previews, publishing checks, evals, clients and models, CI, analytics, hosting elsewhere (Enterprise only) and price. It says nothing on company size, stage, or who is not a fit · said · https://manufact.com/index.md
- The pricing FAQ is billing only: allowance, overage, paid usage, volume rates, connecting an MCP hosted elsewhere (Enterprise) · said · https://manufact.com/pricing.md
- The only fit-by-size statement found: the startups programme, "under $2M funding" · said · https://manufact.com/startups. The quiz and forms were not opened.
- Founder posts: the Y Combinator profile says Manufact is "to get your product ready for Claude Connectors marketplace, ChatGPT / Codex plugins store and any AI agent that supports MCP", team size 5 · said · https://www.ycombinator.com/companies/manufact. Two LinkedIn posts by the founders surfaced (10,000 stars; "What are MCP Apps?") as snippets, with no statement about the buyers they meet. · observed

Not found: any customer's own CTO or VP Engineering by title; a customer's budget owner; a named internal-only enterprise customer; any statement of who is not a fit; the directory pages' own counts from the directories themselves; a price paid by any customer.

## Conflicts
- Customers against open-source users: "used by developers at 20% of US500" (YC launch, https://www.ycombinator.com/companies/manufact) against "not paying customers" (VentureBeat, via the company file). Kept as two groups above.
- Directory size: "300+ app integrations" at six months (Techmeme) against "passed 4,000 listings" at nine months (a LinkedIn post); both third party, different dates.
- Claude directory size: 1,127 (whizi.io, 2026-11-15) against 310 companies (bloomberry) against 278 (GitHub list, 2026-04-13) against "50+" (usecarly). Counts by date and method, not reconciled.
- Customer count: nine named stories, against "thousands of developer teams" (pulse2 wire, repeating the company's claim). The first is observed, the second said.

## Outside the checklist
- Meilleurtaux says its group runs Salesforce Agentforce in back-office automation and plans to double in three years; use as a competitor or alternative note, and as segment C context · said · https://manufact.com/blog/meilleurtaux-mcp-app-launch · competitors, audience
- Wave by Vento is also a conference partner that hosted a Manufact event, "MCP round table at Wave by Vento in Turin" 2026-10-08 · observed · company file · narrative, channels
- Simera shows one MCP app reused in three places: ChatGPT and Claude stores, its own website, and internal ops · said · https://manufact.com/blog/simera-agent-david · narrative (the "build once, deploy everywhere" angle)
- item's pattern, "expose your agent as a tool", and its result that outside agents prefer the agent tool · said · https://manufact.com/blog/item-customer-case-study · narrative
- Customer proof is mostly Manufact-authored posts by its cofounders, its Founding Marketing and its GTM Lead; none is a third-party case study · observed · bylines on the nine posts · narrative, voice
- The pricing page shows Pay as you go as a separate tier with $10 included, plus "legacy plans" for existing customers · said · https://manufact.com/pricing.md · pricing, product
- OpenAI help article: custom MCP server connections in ChatGPT are for Business and Enterprise/Edu customers on web, so the internal-MCP buyer (segment C) enters through ChatGPT Business or Enterprise admins · reported · https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt · audience (segment C), product
- Manufact open roles confirmed on Work at a Startup (five, pay ranges stated, team size 5) and a LinkedIn ad for Senior Infrastructure Engineer: "Build the cloud platform that hosts customer MCP servers with millions of tool calls" · observed · https://www.ycombinator.com/companies/manufact ; https://www.linkedin.com/jobs/view/senior-infrastructure-engineer-at-manufact-yc-s25-4435021186 · company
- Other MCP infrastructure employers surfaced: Runlayer ("launched the first remote MCP server with Anthropic"), Nebuly, Klavis AI · observed · https://jobs.ashbyhq.com/runlayer ; https://jobs.ashbyhq.com/nebuly/be594dcd-2a66-45f9-924f-250178549b7f · competitors (candidate names for spot, not confirmed)
- ChatGPT for Sales plugin and 30+ partner apps: sales SaaS is a visible directory category · reported · mlq.ai link above · audience

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://manufact.com/blog/wave-by-vento-conference-mcp-server | curl, stripped | 11807 | yes |
| https://manufact.com/blog/sixtyfour-investigative-intelligence-mcp | curl, stripped | 8858 | yes |
| https://manufact.com/blog/alpha-vantage | curl, stripped | 9016 | yes |
| https://manufact.com/blog/predictleads-mcp-marketplace-review | curl, stripped | 7215 | yes |
| https://manufact.com/blog/agentmail-mcp-server-case-study | curl, stripped | 8782 | yes |
| https://manufact.com/blog/iahorro-mcp-app-launch | curl, stripped | 10039 | yes |
| https://manufact.com/blog/meilleurtaux-mcp-app-launch | curl, stripped | 11757 | yes |
| https://manufact.com/blog/item-customer-case-study | curl, stripped | 9225 | yes |
| https://manufact.com/blog/simera-agent-david | curl, stripped | 11414 | yes |
| https://manufact.com/index.md , /pricing.md , enterprise page copy | local copies from 2026-11-30 | n/a | yes |
| 2026-11-30-manufact-company.md and 2026-11-30-manufact-competitors.md | read, not refetched | n/a | n/a |
| jobs search, two queries | Firecrawl jobs_search | 0 rows | no result |
| job ads, Ashby/Greenhouse/Lever/WaaS query | Firecrawl search | snippets, 7 | excerpts |
| job ads, LinkedIn query | Firecrawl search | snippets, 15 | excerpts |
| ChatGPT directory query | Firecrawl search | snippets, 8 | excerpts |
| Claude directory query | Firecrawl search | snippets, 8 | excerpts |
| founders and buyers query | Firecrawl search | snippets, 8 | excerpts |
