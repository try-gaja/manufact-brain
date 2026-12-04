---
status: emergent
scope: company
description: "Manufact narrative evidence from 40 public sources"
last-reviewed: 2026-11-30
tags: [research, onboarding]
related: []
---

# Manufact, narrative from public sources

Fetched 2026-11-30, 40 sources. Read first: the company and competitors evidence files of the same date (positioning and messaging lines are in `## Outside the checklist` of the company file and are not repeated here). Surfaces in the order of the variant: site proof, proof outside the site, per-audience pages, what makes people buy, what it gives away (ad libraries included), founders' and company page's LinkedIn posts.

Rule held throughout: a figure that only Manufact states stays `said`. A customer's own page or post is `said (customer)`. A third party is `reported`.

## 01-foundations/04-narrative/uvp.md

Promise and value lines the company uses (no new line found beyond the company file)
- "Get into every plugin marketplace, see who uses your MCP, and test every release before it ships." · said · https://manufact.com/index.md (copy of 2026-11-30)
- "Think Vercel for MCP, with testing, publishing and analytics built in." · said · Luigi Pederzani, maker comment, https://www.producthunt.com/products/mcp-use/reviews (2026-11-30)
- "Go beyond 'the tool returned a response' to 'the user actually completed their task.'" · said · same Product Hunt page
- "MCP is the most important product surface, and we're building the critical infra that supports companies' servers." · said · Meg Hildreth, Founding Growth, quoted on Luigi Pederzani's post of 2026-11 · https://www.linkedin.com/in/luigipederzani/recent-activity/all/
- "It's clear that your product will be available as MCP or it won't exist anymore, build it on Manufact (YC S25)." · said · Pietro Zullo post (age shown "2s", launch week, May 2026) · https://www.linkedin.com/in/pietrozullo/recent-activity/all/

Point of view and the sales story (the founders' own market story, Launch HN 2026-07-02)
- "Manufact ... is to mcp-use as Vercel is to Next.js. Manufact is an MCP vertical cloud designed for dev teams putting MCP Apps and servers in production." · said · https://news.ycombinator.com/item?id=48762862
- The story told in order: harnesses (Claude Code, ChatGPT, Codex) made standalone agent frameworks redundant; the stores opened (ChatGPT Apps SDK Oct 2025, Claude connector directory, MCP Apps official Jan 2026); "all the major clients fully support MCP and are opening marketplaces of reviewed MCPs"; "many of those are reporting that already 15+% of their usage comes from their MCP"; "an engineer at Amplitude reported that their MCP saw a 2x increase in retention after adding UI". · said · same URL. The 15+% and the Amplitude figure are second hand and carry no named source on the post.
- "If AI apps (Codex, Claude Desktop) are the new browsers, as PG said in a recent tweet, then MCPs are the new webs" · said · same URL.
- Google's connected apps marketplace read as the same trend: "I'm super curious to see how MCP will affect the search algos". · said · Luigi Pederzani post, ~2026-10 · https://www.linkedin.com/in/luigipederzani/recent-activity/all/

How the market answers that story (Hacker News, Launch HN, 111 points and 70 comments, 2026-07-02)
- "MCP is a deadend. CLI use is the future." (sampton) · reported · https://news.ycombinator.com/item?id=48762862
- "stopped using mcp and mostly using skills now. can't understand what this product does or how it could help me." (pacman1337) · reported · same
- "They're essentially the exact same as 1) giving your agent a CLI tool or REST API and 2) pointing it there in an AGENT.md/CLAUDE.md." (rgbrgb) · reported · same
- "we have so many problems with MCP related to auth, scopes etc... how do you guys help solve that?" (ayushrodrigues); the reply names the SDK's auth adapters and templates. · reported · same
- "Having to sign up to browse available MCPs stopped me dead in my tracks" (Brainspackle), about the leaderboard or catalog. · reported · same

Not found: a value-proposition sentence on the home page that names a result in the buyer's own terms (revenue, time, approvals); the closest are the iAhorro table lines under differentiators.

## 01-foundations/04-narrative/positioning.md

Claims about position, each with its proof or absence
- Claim "#1 recommended deployment option in OpenAI's docs" · said · https://www.ycombinator.com/companies/manufact
  - Observed in OpenAI's own docs, archived page `developers.openai.com/apps-sdk/deploy` ("Deploy your app", section "Deployment options"): snapshot 2026-02-11 lists Alpic first, then Vercel, then other hosting; no Manufact. · observed · http://web.archive.org/web/20260211152306/https://developers.openai.com/apps-sdk/deploy
  - Snapshot 2026-05-24: the section names four vendors in this order: Manufact, Vercel, Alpic, MCPcat, then "Other hosting options" (Fly.io, Render, Railway; Google Cloud Run, Azure Container Apps; Kubernetes). Text on Manufact: "maintains mcp-use, a community MCP framework for building MCP servers, clients, agents, and app widgets in TypeScript and Python ... supports deployment through Manufact Cloud." The same snapshot says "Use the OpenAI Apps SDK docs as the canonical reference". · observed · http://web.archive.org/web/20260524042442/https://developers.openai.com/apps-sdk/deploy
  - Snapshot 2026-06-16 (the last one the archive holds): same four names, same order. · observed · http://web.archive.org/web/20260616212633/https://developers.openai.com/apps-sdk/deploy
  - The word "recommended" does not appear on the page: the section is titled "Deployment options" and carries no ranking. Manufact is listed first among four. It is a list position, not a stated rank.
  - Live docs on 2026-11-30: the Apps SDK pages now redirect to "plugins" docs; the deployment section ("Deploy the endpoint", "Choose infrastructure") names no vendor, and a search of the 10.9 MB `llms-full.txt` for "Manufact" and "mcp-use" returns nothing. Infrastructure advice is generic: serverless, container, edge or traditional, judged on runtime, streaming, cold start, data residency, secrets, logging, rollback. · observed · https://developers.openai.com/plugins/build/mcp-server and https://developers.openai.com/llms-full.txt (both 2026-11-30)
  - Reading for the brain: the claim is true of a version of the page from roughly May to June 2026 and is not true of the page today.
- Claim "direct contacts on the MCP teams at Anthropic and OpenAI" · said · https://www.ycombinator.com/companies/manufact
  - Same sentence in softer form on the About page: "We work closely with MCP maintainers and teams at Anthropic, OpenAI, and Cursor." · said · https://manufact.com/company
  - Public traces found: OpenAI's own docs name Manufact (above); the Manufact plugin is listed in the ChatGPT plugin directory, the Claude directory (claude.ai/directory/manufact) and the Cursor marketplace · said · https://manufact.com/prompt.md; "Andrew and Enrico became listed contributors to the official MCP Apps repository after our v2 port was merged upstream" (September 2026) · said · company LinkedIn post "September Wrapped" on https://www.linkedin.com/in/pietrozullo/recent-activity/all/; OpenAI, Cloudflare and Anthropic as sponsors of the 2026-02-21 hackathon · said · https://manufact.com/blog/10000-github-stars
  - No named contact, no joint announcement, no quote from either lab was found. Not found: public proof of the contacts themselves.
- Claim "used by developers at 20% of US500" · said · https://www.ycombinator.com/launches/O2c-manufact-mcp-use-build-and-deploy-mcp-servers-for-ai-agents-mcp-apps-for-chatgpt-claude-users
  - No method, list or date behind the figure was found on any surface. The same launch post names logos (6sense, Elastic, IBM, Innovacer, Intuit, NVIDIA, Oracle, Red Hat, Tavily, Verizon) as "building with us". VentureBeat wrote that NASA, Nvidia and SAP are users of the open-source libraries and not paying customers. · said, and reported · YC URL above; https://venturebeat.com/infrastructure/manufact-raises-usd6-3m-as-mcp-becomes-the-usb-c-for-ai-powering-chatgpt-and
  - Not found: any of those companies stating they use mcp-use or Manufact.
- Claim "Millions of MCP tool calls" (home page) · said · https://manufact.com/index.md and https://manufact.com/llms.txt
  - Founders' own series, all Manufact figures: 368,451 (June), 2,372,368 (July), 8,900,017 (August), 18,811,974 (September), 39,134,980 (October), "39 million MCP tool calls on Manufact last month" · said · Luigi Pederzani, https://www.linkedin.com/in/luigipederzani/recent-activity/all/ (post of about 2026-11-10). 28 million total at end of September, "almost a million tool calls per day" · said · company page post "September Shipped", via https://www.linkedin.com/in/pietrozullo/recent-activity/all/. "We crossed 100 million tool calls on our platform" · said · Meg Hildreth post "November was a wonderful (and rainy) month", published on the company page 2026-11-30 · https://www.linkedin.com/company/mcp-use/posts/. Luigi Pederzani on 2026-11-24: "All we want for Christmas is 100 million tool calls on Manufact... Next stop, 1 Billion". · said · his activity page.
  - No third party measures tool calls. The wording on the home page, "Millions", is below the founders' own current figure of 100 million.
- Claim "10M+ downloads" (llms.txt, YC page) · said · https://manufact.com/llms.txt
  - Registry counts read 2026-11-30: npm `mcp-use` 1,634,339 downloads, `@mcp-use/cli` 1,489,116, `@mcp-use/inspector` 1,614,941, each from 2025-05-30 to 2026-11-30; PyPI `mcp-use` 859,866 in the last 180 days (the stats service keeps 180 days), 65,613 in the last month. · observed · https://api.npmjs.org/downloads/point/2025-05-30:2026-11-30/mcp-use and https://pypistats.org/api/packages/mcp-use/overall
  - The three npm packages plus 180 days of PyPI add to about 5.6M. The 10M+ is not reproduced from these four series; it may count more packages and the PyPI history before the last 180 days. Not found: the company's own method. Earlier company counts: "6M+" (2026-02-12 seed post), "100,000 downloads" on 2025-06-28. · said · https://manufact.com/blog/10000-github-stars
- Claim "most-used MCP framework on GitHub today" (customer story copy) · said · https://manufact.com/blog/iahorro-mcp-app-launch. 11,032 GitHub stars on 2026-11-30 (company file). Not found: a ranking source.
- Claim "MCP Quality Score" and the leaderboard · said · https://manufact.com/leaderboard
  - The scorer is Manufact's. It "connects to the server, discovers its tools" and reads tool metadata, app resources and public web pages "without executing your tools". Five equal categories (tool documentation, tool definitions, protocol compatibility, server metadata, discoverability), plus Apps when present. "A high score is feedback on the measured surface, and it doesn't mean a server is safe or reliable for your task." · said · https://manufact.com/blog/how-to-measure-mcp-server-quality (2026-10-23)
  - Manufact scores 95 on its own leaderboard (company file). The founders note 2,691 servers checked in one cut, 3,303 listed by 2026-11-27. · said · Pietro Zullo posts on https://www.linkedin.com/in/pietrozullo/recent-activity/all/
  - A third party repeats the ranking: "GDELT Cloud MCP is ranked #1 on the Manufact Leaderboard for Search and Research!" · said (by the listed server's owner, reshared by Pietro Zullo) · same page.
- Claim "SOC 2 Type 2 compliant and ISO 27001 certified" · said · https://manufact.com/pricing.md
  - Trust Center read in a real browser on 2026-11-30: header "Monitored and Powered by oneleet" (a compliance automation vendor); status tiles "ISO 27001 Certified" and "SOC 2 Type 2 Compliant"; pages Compliance, Documents, Security Controls, Subprocessors; documents (Risk Management Policy, Business Continuity and Disaster Recovery Policy, Logging and Monitoring Policy) are behind "Request access". Control lists include "Penetration testing performed within the last 12 months". Contact line and status page `status.manufact.com` shown. · observed · https://trust.manufact.com
  - Not on the page: the auditor's name, the certification body, the report period, the certificate numbers or dates. The tiles are the vendor's dashboard status, not the report.
- Claim "Manufact is the #1 platform" (self-benchmark) · said · https://manufact.com/blog/mcp-deployment-platform-benchmark (2026-08-11, Luigi Pederzani)
  - Eight platforms, 12 metrics, scores out of 100: Manufact 95, Cloudflare Workers 50, Smithery (Arcade) 44, MintMCP 42, Vercel 33, MCPHosting.io 26, Stainless 23, Zapier MCP 17. The post states: "this benchmark is maintained by Manufact, which is also ranked in it", scoring is from public docs only ("Not documented scores as absent"), and "no latency or uptime was measured". The set leaves out Alpic and FastMCP Gateway, the two direct competitors of the competitors file. Time-to-deploy values are vendor claims. A hands-on round is described as a planned follow-up. · said · same URL
  - Prose companion: "Manufact (formerly mcp-use) is the most complete option for teams building, deploying, testing, and publishing their own MCP servers and apps"; "Best for: Teams whose product is the MCP server or MCP app itself"; on enterprise IT: MintMCP for governing internal MCP, "Many enterprises will end up with one of each". · said · https://manufact.com/blog/best-mcp-deployment-platforms (2026-08-11)
  - Third party on Manufact: "Choose Manufact for managed MCP hosting, request inspection, testing and publishing workflows for ChatGPT, Claude and other clients." · reported · https://sandbox0.ai/alternatives/manufact (company-adjacent competitors file, 2026-10-19)

Customer outcomes, each read on the customer's own surface where one exists
- AgentMail, "100,000+ MCP tool calls a week" · said · https://manufact.com/blog/agentmail-mcp-server-case-study (2026-07-13, written by Pietro Zullo)
  - The post body: "Week 3: production traffic crosses six figures of tool calls a week" and "A week after becoming a paying customer, their MCP server was in production". The figure is Manufact's, from "Manufact's built-in analytics". The only customer words are two quotes from Adi Singh, cofounder: "We tell our customers every day not to build email infra in-house, so we weren't about to make the same mistake with MCP", and "probably a quarter of eng time for a ten-person team, minimum" for the build option. · said (customer quoted by Manufact)
  - AgentMail's own surface: docs say "AgentMail runs a hosted MCP server at https://mcp.agentmail.to/mcp"; a GitHub repository `agentmail-to/agentmail-manufact-mcp` states "Moved to agentmail-to/agentmail-mcp; no maintained code or deployment lives here. ... Manufact is the current deployment provider, not a separate AgentMail MCP product." So AgentMail confirms Manufact deploys its MCP; it does not state a tool-call figure. · said (customer) · https://docs.agentmail.to/integrations/mcp ; https://github.com/agentmail-to/agentmail-manufact-mcp
- iAhorro, "shipped a mortgage simulation app on ChatGPT in 4 days" · said · https://manufact.com/blog/iahorro-mcp-app-launch (2026-05-29, Luigi Pederzani)
  - The body says narrower things: "The first deployable build was running in four working days of focused effort. The rest of the timeline was about getting right some UI elements and passing ChatGPT app store review." The team had an early prototype of the MCP server built "in a few days" before Manufact. "The app went into the store on the first try", after publishing checks "resolved in an afternoon". The "Before and with" table ("Open-ended" against "A few working days") is Manufact's. The title's 4 days is the first deployable build, not the launch.
  - iAhorro's own surface: no iAhorro announcement, post or press item about the ChatGPT app found in one search. Not found: a customer-written source.
- Meilleurtaux, "in less than six weeks" · said · https://manufact.com/blog/meilleurtaux-mcp-app-launch (2026-05-29); the home page prints it as a quote: "End-to-end, the MCP App went from development to live in less than six weeks." · said · https://manufact.com/index.md
  - Meilleurtaux's own press release of 2026-05-29: Chief Data & AI Officer Adrien Vesteghem, "The MCP protocol enabled us to connect ChatGPT to our real-time data in just under two months." The release and the LinkedIn post of Meilleurtaux name neither Manufact nor mcp-use; they credit "the MCP (Model Context Protocol)". "125 partners" and "first broker in France" are Meilleurtaux's own words. · said (customer) · https://www.businesswire.com/news/home/20260529451810/en/Meilleurtaux-Accelerates-AI-Strategy-as-First-Broker-to-Launch-Mortgage-Lending-App-on-ChatGPT-in-France ; https://www.linkedin.com/posts/meilleurtaux.com_meilleurtaux-chatgpt-pr%C3%AAtimmobilier-activity-7475933359093739520-1bLf
  - The two figures differ: "less than six weeks" (Manufact, from the point the app was ready to go-live, unclear) against "just under two months" (Meilleurtaux, the whole connection). Listed under Conflicts.
- PredictLeads, "weeks avoided" · said · https://manufact.com/blog/predictleads-mcp-marketplace-review (2026-07-31, Pranav Gunnam, GTM Lead)
  - Facts in the post: two defects found by the pre-submission checks (tools with no output schema; responses too large for ChatGPT to use); "PredictLeads is approved and their MCP is now live". The sentence printed on the home page in quotes as a customer line, "Weeks of blind resubmission and waiting time avoided.", is Manufact's own sentence from the post, not a PredictLeads quote. "Weeks" is an estimate with no counterfactual.
  - PredictLeads' own surface: its MCP page and solutions page say the server "works in Claude and ChatGPT and is listed in MCP directories such as Smithery and PulseMCP". They do not name Manufact. · said (customer) · https://predictleads.com/solutions/ai_agents ; https://predictleads.com/data_delivery/mcp
- Alpha Vantage (YC S18), planned to build on AWS, chose Manufact · said · https://manufact.com/blog/alpha-vantage (2026-10-06, Meg Hildreth). Four quotes attributed to "Alpha Vantage (YC S18)" without a named person: "Manufact is solving the exact pain points along the MCP design, hosting, and evaluation workflow. We gave it a try and never looked back." No figure. · said (customer quoted by Manufact)
- Wave by Vento, 32,223 tool calls on a conference MCP · said · https://manufact.com/blog/wave-by-vento-conference-mcp-server (2026-11-20). Wave by Vento's own LinkedIn post, reshared by both founders: "Thanks to Manufact (YC S25), a startup from Vento's portfolio, you can now plan your days at Wave quickly and easily. How? Just ask ChatGPT" and "many of you planned your days at Wave simply by asking ChatGPT or Claude". Names Manufact; gives no figure. · said (customer) · https://www.linkedin.com/in/pietrozullo/recent-activity/all/ and https://www.linkedin.com/in/luigipederzani/recent-activity/all/. Vento is also an investor in Manufact (seed, company file): the customer is in the portfolio.
- item, product agent exposed to ChatGPT and Claude · said · https://manufact.com/blog/item-customer-case-study (2026-05-28). Vanessa Gorman, Founding Operations at item: "MCP immediately makes it super easy for customers to keep working where they are already working, in Claude and Codex" · said (customer quoted by Manufact) · company page post, 2026-09, via https://www.linkedin.com/in/pietrozullo/recent-activity/all/
- Product Hunt as a customer of the product: "Product Hunt MCP" by Mike Ciesielka: "@pederzh thanks for helping to get our MCP ready" · said (customer) · https://www.producthunt.com/products/mcp-use/reviews . OpenRouter, "used Manufact to make sure their MCP had good agent ergonomics and was ready and compliant for the ChatGPT and Claude plugin marketplaces. Thanks for the shoutout!" · said (Luigi Pederzani relaying, no link to OpenRouter's own post) · https://www.linkedin.com/in/luigipederzani/recent-activity/all/
- Hackathon proof: Thump, a football-helmet MCP App, won the Manufact track of the YC "Make Something Agents Want" hackathon, "which 80% of the 180+ builders competed in" · said (participant) · Michael Smallenberger post reshared by Luigi Pederzani · https://www.linkedin.com/in/luigipederzani/recent-activity/all/

Not found: an independent review of Manufact on a platform where buyers review vendors (G2, Gartner Peer Insights); a named buyer-side quote from a CTO or VP Engineering of a paying customer on any surface other than Manufact's own posts; any award read at an awarding body.

## 01-foundations/04-narrative/messaging.md

Market and problem (the market story, from the founders' own posts)
- "With MCP you get to see the tools being called, but not the conversation that led to them. ... More calls might mean more usage, or it might be an agent trying the same thing again." · said · Pietro Zullo post, launch week · https://www.linkedin.com/in/pietrozullo/recent-activity/all/
- "we heard from many teams that their users report MCP plugins failing on Claude / ChatGPT for some use cases but they fail to reproduce because the setup is different." · said · Luigi Pederzani post, launch week · https://www.linkedin.com/in/luigipederzani/recent-activity/all/
- "Your MCP server can pass every test you have and still get rejected by Claude and ChatGPT." · said · company LinkedIn post on the PredictLeads case · https://www.linkedin.com/posts/mcp-use_your-mcp-server-can-pass-every-test-you-have-activity-7490843069811019777-aInv (search snippet)
- "An MCP server is easy to stand up and hard to operate. The gap is everything a web app gets for free from a mature ecosystem and MCP has no equivalent for yet." Five layers a team takes on: hosting; analytics, logs and traces; cross-client testing ("a browser matrix where the browsers are ChatGPT, Claude, and Cursor"); publishing checks ("store review rules with no linter"); developer experience. · said · https://manufact.com/blog/build-vs-buy-mcp-server-infrastructure (2026-08-10, Luigi Pederzani)
- "Standing one up is fast. With mcp-use or the official TypeScript or Python SDK you can define a few tools and watch the inspector call them the same afternoon." · said · same URL

Target customer and the messaging per seat (read from the per-audience pages and posts)
- Consumer financial brands (iAhorro, Meilleurtaux): "If you are a financial services team, or any consumer brand, thinking about how to show up inside ChatGPT, the same approach works: Build with mcp-use, Deploy with Manufact Hosting ..., QA across clients with the hosted Inspector, De-risk submission with publishing checks, Operate with analytics." · said · https://manufact.com/blog/iahorro-mcp-app-launch. Lead handoff and conversion framing: "The ChatGPT channel ends up evaluated the same way the rest of iAhorro's funnel is evaluated: by the quality of the conversations that end with an advisor on the phone." · said · same URL. Product-manager message, by the Meilleurtaux case: non-developers test by "open the Inspector link in the PR and try it". · said · https://manufact.com/blog/meilleurtaux-mcp-app-launch
- API and data providers (AgentMail, PredictLeads, Alpha Vantage): "It is the same decision every API company hits the moment agents become their users." · said · https://manufact.com/blog/agentmail-mcp-server-case-study. "A tool call succeeding tells you nothing about whether a model can use the result once in the app store." · said · PredictLeads post.
- Enterprise: "Take MCP from a team experiment to a company capability." and the forward-deployed support offer (company file). SSO and OIDC or SAML, with DNS TXT domain verification, and two-step sign-in shipped in November 2026 · said · Pietro Zullo post, 2026-11, https://www.linkedin.com/in/pietrozullo/recent-activity/all/
- Startups: "Bring your product to AI platforms" · said · https://manufact.com/startups
- Per-store guides written as pages and posts (each is a content asset aimed at the person submitting): Muse Connector Platform submission checklist and a Muse intake write-up ("Business verification", "data processing questionnaire ... 'transfer impact assessment'", "Integration credentials"); a guide to distributing an MCP server across ChatGPT, Claude, Muse, Grok and Cursor; Google's connected apps marketplace read-through. · said · Pietro Zullo posts, https://www.linkedin.com/in/pietrozullo/recent-activity/all/ and https://manufact.com/blog/how-to-measure-mcp-server-quality (link to the guide)

Competitive alternatives (as Manufact frames them, read against the competitors file)
- Frame: "Every 'best MCP platform' article we found, including our own, is prose. Vendor pages claim 'deploy in minutes' and 'full observability' with nothing to compare against." · said · https://manufact.com/blog/mcp-deployment-platform-benchmark
- Cloudflare is the strongest rival named in the benchmark: "Best for: Teams with infra experience who want maximum control at edge scale and will build their own testing and observability." Vercel: "Best for: Web teams adding MCP to an existing Vercel app who plan to assemble testing and observability elsewhere." · said · https://manufact.com/blog/best-mcp-deployment-platforms
- Alpha Vantage as the "build on AWS, Azure or GCP" status quo: "A cloud provider gives you servers. What it doesn't tell you is whether your MCP works in Claude, ChatGPT, Meta Muse, and whichever client launches next month." · said · https://manufact.com/blog/alpha-vantage
- AgentMail on the do-it-yourself cost: "probably a quarter of eng time for a ten-person team, minimum." · said (customer quoted by Manufact) · https://manufact.com/blog/agentmail-mcp-server-case-study
- Neither Alpic nor FastMCP Gateway is named in the benchmark or the best-platforms post (checked by reading both posts in full).

Reasons to believe the founders put in front (all `said`)
- SDK pull: "10,000 stars on Github" in the founders' LinkedIn headlines; Luigi Pederzani's headline: "Co-Founder @ Manufact (YC S25) the MCP cloud to get on ChatGPT and Claude. We also maintain mcp-use framework and inspector." · said · https://www.linkedin.com/in/luigipederzani/recent-activity/all/
- "Luigi Pederzani is the expert on this, having helped hundreds of companies through this process." · said · company LinkedIn post, launch week day one · https://www.linkedin.com/in/pietrozullo/recent-activity/all/
- Compliance: SOC 2 Type 2 and ISO 27001 on Trust Center (above).
- Objection seen in public and the response given: "can't understand what this product does" (HN); the response on record is the "mcp-use is to Manufact what Next.js is to Vercel" line. "Is MCP a dead end against CLI and skills" (HN): no reply by the founders was found in the top-level comments read.
- Founders' accuracy notes on their own limits: the quality score and the audit "Neither job calls your tools. Runtime behavior still needs testing, and platform approval remains with OpenAI or Anthropic." · said · Pietro Zullo post, ~2026-10 · https://www.linkedin.com/in/pietrozullo/recent-activity/all/

Cost of inaction lines
- "each blind round trip consumes weeks" and "review can block you for weeks" (company file, PredictLeads and YC launch post). · said · https://manufact.com/blog/predictleads-mcp-marketplace-review
- "Products that treat MCP as a side integration will become quiet databases behind somebody else's agent." · said · https://manufact.com/company

Not found: a quantified cost of a rejected submission beyond "weeks"; a customer-stated price or budget figure.

## 01-foundations/03-offer/differentiators.md

Assets in front, with what backs each
- Publishing checks with a source-grounded policy agent, six categories mapped to the ChatGPT and Claude stores, autofix and a submission pack · said · https://manufact.com/platform/publishing-checks . Proof: iAhorro ("The app went into the store on the first try"), Meilleurtaux (same sentence), PredictLeads ("approved and their MCP is now live"). All three are Manufact's case posts. Not found: an approval rate, a count of apps approved, or a reviewer's statement.
- Cross-client evals run in real clients and coding-agent harnesses, LLM-judged, CI gating · said · https://manufact.com/platform/cross-client-testing . Proof: Alpha Vantage ("replacing hand-built cross-client test suites"). Pietro Zullo's demonstration of the limit: "In our example, Codex retried around two server bugs and passed. Claude hit the same bugs and assigned issues to the wrong team." · said · https://www.linkedin.com/in/pietrozullo/recent-activity/all/
- MCP-first analytics with inferred user goals ("Manufact then analyzes all the traces and tries to infer the goal each user was trying to achieve") · said · https://manufact.com/blog/build-vs-buy-mcp-server-infrastructure . Proof: AgentMail ("shaped what the team prioritized next"), iAhorro (funnel step before `request_callback`).
- The open-source SDK and Inspector as the base: 11,032 stars on 2026-11-30 (company file, observed on GitHub); registry downloads above.
- Hosting with a preview URL per branch, under 60 seconds from push to live · said · https://manufact.com/index.md . The benchmark's own limits note: "Time-to-deploy values are vendor claims, no latency or uptime was measured." · said · https://manufact.com/blog/mcp-deployment-platform-benchmark

Demo proof
- Free quality score on any public MCP URL with fix prompts to paste into a coding agent · said · https://manufact.com/blog/how-to-measure-mcp-server-quality
- Manufact's own MCP server and plugin as the demonstration: listed in the ChatGPT store and Claude directory and Cursor marketplace · said · https://manufact.com/prompt.md
- Manufact built its own MCP and onboarding on itself: "this helped us a lot with improving our own MCP and all of our customers." · said · Pietro Zullo post · https://www.linkedin.com/in/pietrozullo/recent-activity/all/
- Product Hunt's MCP was built and checked with it (see Product Hunt below).

Strategic line
- "the share of global AI tool calls that flow through Manufact" as the long-term metric (company file). The founders now publish the tool-call series monthly (see positioning). Revenue target "$2 million to $3 million in annual recurring revenue by the end of 2026" · reported · VentureBeat (company file).

Background
- Team: founders met in Zurich, former IBM Research Zurich CTO, YC S25, seed $6.3M led by Peak XV (company file). Founders' LinkedIn followers: Pietro Zullo 7,700, Luigi Pederzani 13,751, Manufact company page 5,055 (2026-11-30). · observed · their LinkedIn pages
- Hiring posts of 2026-11 say "We're hiring in eng, devrel, sales and GTM" and "growth is going vertical" · said · Luigi Pederzani and Meg Hildreth posts · https://www.linkedin.com/in/luigipederzani/recent-activity/all/

Not found: a defence of any difference against Alpic's Agentic Readiness Scanner or against FastMCP Gateway's hosting; a customer who migrated away from a named direct competitor to Manufact (Alpha Vantage migrated from a planned AWS build, not from a competitor).

## 02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md

What the company gives away, one by one (what it asks, what it hands back)

Custom wedges
- Hands-on submission and "white-glove" support: asks for the team's server and a few weeks of contact; hands back a first version of the app, weekly sync-ups, live protocol reviews (Meilleurtaux), hands-on submission (Sixtyfour). · said · https://manufact.com/blog/meilleurtaux-mcp-app-launch ; https://manufact.com/blog/sixtyfour-investigative-intelligence-mcp . Enterprise plan only for Meilleurtaux. Cost to Manufact: engineer hours per account.
- "I'm happy to test your endpoint with you before the reviewers do." and "If you're partway through a Muse submission, I'm happy to test your endpoint with you" · said · Pietro Zullo posts on Muse · https://www.linkedin.com/in/pietrozullo/recent-activity/all/ . Asks for the endpoint URL; hands back a test run.
- The YC launch post: "For the first few companies we will personally create/integrate MCP servers you need." (company file, undated) · said

Standard wedges
- mcp-use SDK (MIT, TypeScript and Python, `npx create-mcp-use-app`): asks for nothing; hands back a working typed server. The funnel step: Meilleurtaux and iAhorro "built their MCP server using mcp-use SDK" and only then connected GitHub to Manufact Cloud. · said · https://manufact.com/blog/iahorro-mcp-app-launch . Top of funnel for developers (operator ruling); never the buyer.
- MCP Inspector (open source, online at inspector.manufact.com, `npx @mcp-use/inspector`): asks for nothing to run locally; hands back tool calls and app UI rendering. · said · https://manufact.com/inspector (company file)
- MCP Quality Score and leaderboard: asks for an MCP URL; for OAuth-protected servers a signed-in profile; hands back a score out of 100, a report, fix prompts, and a public rank. The ask beyond the URL: a verified owner can claim the server, with a verified email on the domain or the Manufact workspace that deploys it ("You can do this with a free Manufact account"), and add a GitHub Actions rescan. A listing that is rescanned in CI keeps the account in the funnel. · said · https://manufact.com/blog/how-to-measure-mcp-server-quality ; Pietro Zullo post 2026-11-27 · https://www.linkedin.com/in/pietrozullo/recent-activity/all/. Reported friction: "Having to sign up to browse available MCPs stopped me dead in my tracks" · reported · https://news.ycombinator.com/item?id=48762862
- The score as a contest: "Post your scorecard and tag us Manufact (YC S25) to get a free month of any standard plan." · said · company LinkedIn post, ~2026-10, via https://www.linkedin.com/in/pietrozullo/recent-activity/all/ . A YC section of the leaderboard (216 YC servers, company file) turns peer comparison into the hook: "yes, you can check your competitors too". · said · Luigi Pederzani post
- Templates (Starter, MCP Apps, Blank; auth templates for Convex, Supabase, Better Auth, Keycloak, WorkOS, Auth0): asks for nothing visible; hands back a deploy-ready repo. · said · https://manufact.com/templates (company file)
- Code Builder and Vibe: Code Builder (a form at `/builder`) and Vibe ("Vibe your ChatGPT Apps", BETA, no-code); both ask for a sign-in to build; hand back a hosted MCP App. · observed · https://manufact.com/builder ; https://manufact.com/vibe (company file; not re-read, an app shell)
- Free plan: $0, "$5 included credits a month", 1 project, evals and policy review and E2E checks included, no card. Hands back a hosted server and the checks. The gap: 1 project, 30 days analytics, 1 team member. · said · https://manufact.com/pricing.md (company file)
- Promo codes: FIRESHIP100, $100 on Pay as you go valid 1 year; PH100, $100 valid 1 month, both shown in a banner on every page; PH100 is the Product Hunt launch offer ("Special Product Hunt launch offer"). Asks for a card on Pay as you go. · observed · every https://manufact.com page header; https://www.producthunt.com/products/mcp-use/reviews
- Startup programme: asks for an application, funding under $2M, a form with how to reach the founder; hands back 50% off Pro for 6 months ($150 a month, then $300) and an existing customer can apply. · said · https://manufact.com/startups
- Events and hackathons: demo nights, MCP Apps Night, Agents and Bagels (weekly), MCP 2nd Birthday party (2026-11-19), YC Mixer Demo Day Afterparty (2026-12-03 per the November recap and 2026-12-02 on the events page, see Conflicts), YC hackathon Make Something Agents Want (2026-10-17 and 18, 180+ builders, a Manufact track won by Thump), booth 43 at AGNTCon + MCPCon in San Jose, a comedy show at the first day party. Ask: attendance. Hands back: access to the team and, for builders, hosting and a prize. · said · https://manufact.com/events (company file); Luigi Pederzani and Meg Hildreth posts
- Launch Week (2026-05-19, one product a day), Product Hunt launches (2025-08-13 and 2026-11-19), Launch HN (2026-07-02) and Show HN posts (2025-07-31, 2026-05-12): attention events. · said and observed · https://manufact.com/launch-week ; https://news.ycombinator.com/item?id=48762862
- The onboarding prompt: "Set up with your agent": a block of text pasted into ChatGPT, Claude or Cursor. It installs the Manufact plugin or MCP server, creates or picks an organization, launches a template MCP App "without local setup or a GitHub account", checks the deployment and hands back the live MCP endpoint and dashboard links. Asks for a sign-in through the client's own authorization flow. · said · https://manufact.com/prompt.md (2026-11-30)
- Content as a wedge: guides per store (Muse, Grok, Cursor, ChatGPT, Claude), the benchmark, build-vs-buy, the quality-score explainer, a weekly "/mcp-chats" video series (MCP Events episode, 2026-11-24) · said · https://manufact.com/blog ; https://www.linkedin.com/company/mcp-use/posts/. All of it points to the free score and checks.
- The company page's LinkedIn posts of 2026-11-24 to 2026-11-30 carry no report, guide or downloadable file: a monthly recap video ("November was a wonderful (and rainy) month") and the MCP Events explainer. The Articles tab and the Documents filter return no posts. · observed · https://www.linkedin.com/company/mcp-use/posts/ and its articles view. Not found: a gated report, a whitepaper, a calculator or a webinar.

The ad libraries (searched 2026-11-30)
- Meta Ad Library, all countries, all ad types, all statuses. `manufact.com` as exact phrase: 0 ads. `mcp-use.com` exact phrase: 0. `Manufact MCP` exact phrase: 0. `Manufact` as a keyword and as an exact phrase: about 3,100 results each, all unrelated (the platform matches words such as manufacturing); the loaded results are paid by eBay.de, Bell & Ross, VNVC, Valeri Clothes, Le Labo Fragrances and others, none by Manufact. `mcp-use` as an exact phrase: about 79 results, paid by Solita (7), Funnel (4), Chaos V-Ray (3), NarrateAI, Postman, Snapshot Site and others for their own MCP servers, none by Manufact or naming it. Total ads paid by Manufact: 0. · observed · https://www.facebook.com/ads/library/ (headless Chrome for Testing, Playwright was held by another chat)
- LinkedIn Ad Library. The company page links "Vai alla libreria annunci" ("See a collection of active or past ads"). Searches: `accountOwner` with `Manufact (YC S25)`: "Nessun risultato trovato" (no result). Keyword `Manufact MCP`: 1 ad, paid by Scalers (an Italian agency; "Collega Claude Web + Desktop a 100M di Ads"), unrelated. Keyword `mcp-use`: 33,860 results, loaded ones paid by Deeploy, Impactable, WunderGraph, Coroot, AWS Workshops and others, none by Manufact. Keyword `manufact.com`: 98 results (manufacturing companies: TeamViewer, Laba Turkey, ManufactIQ and others). Keyword `Manufact software`: 7 results (Microsoft, Evo3D, Photonics Spectra and others). `accountOwner=Manufact`: 807 results, all manufacturing companies, none Manufact. Total ads paid by Manufact: 0. · observed · https://www.linkedin.com/ad-library/search (a real Chrome tab; the headless route was blocked by Cloudflare)
- Reading limit: both libraries answer by words and the first screen only; a result list of thousands was not paged. The company's own page search and the exact-phrase domain search returned nothing, which is the finding: no ad of Manufact exists in either library on 2026-11-30.

Not found: any paid ad by Manufact in either library; any lead magnet behind an email form (the free score and the checks are behind a sign-in or a free account, not a form). Cost to Manufact and what each taker gives: the free account, the MCP URL and the server's public tool metadata.

## Third-party proof

Product Hunt
- Product page: 4.8 from 6 reviews; launches: mcp-use "ranked #2 of the day for August 13th, 2025"; Manufact launched 2026-11-19. · observed · https://www.producthunt.com/products/manufact ; https://www.producthunt.com/products/manufact/reviews
- Best of Product Hunt, 2026-11-19: "7. Manufact: Ship and test your MCP to every plugin marketplace". · reported · https://www.producthunt.com/leaderboard/daily/2026/11/19
- Reviews and comments: "This is by far the best infra for MCP." (Zuri Obozuwa); Mike Ciesielka of Product Hunt: "thanks for helping to get our MCP ready"; Product Hunt MCP is listed as built with Manufact. Founders and Manufact makers answer the comments. · reported (reviewers) and said (the launch copy) · https://www.producthunt.com/products/mcp-use/reviews . At least some commenters are close to the team (Meg Hildreth and Andrew Khadder reply as makers).
- Product Hunt's own channel posted: "Today @pederzh and the team are launching it here. It tests your MCP in ChatGPT and Claude and gets it ready for all the plugin marketplaces." · reported · https://x.com/ProductHunt/status/2123510624160526688 (search snippet)

Hacker News
- Show HN: "Mcp-use - Connect any LLM to any MCP", 155 points, 74 comments, created 2025-07-31 on the HN data (the company timeline says the Show HN front-page day was 2025-08-08). Top comments: "why should I use this and not the official SDK?"; "the agent is really just a wrapper of Langchain AgentExecutor. This doesn't seem like something someone would want to put into production."; "This is basically a toy right now and can't be used for solving repeatable, valuable problems for actual businesses". · reported · https://news.ycombinator.com/item?id=44747229
- Launch HN: "Manufact (YC S25) - MCP Cloud", 111 points, 70 comments, 2026-07-02; users: "we've been using manufact for months now. couldn't build mcps another way." (sebastiancrossa), "we've used manufact right since the start. Great product, team and new release!" (elliotgarreffa); a prospect: "I'm a target customer ... One thing that's stopping me, what does credits mean on your pricing page?" (msencenb), a competitor pointer to Skybridge (harijoe, an Alpic framework). · reported · https://news.ycombinator.com/item?id=48762862
- Show HN: "How we made MCP development feel good", 6 points, 1 comment, 2026-05-12. · reported · https://news.ycombinator.com/item?id=48110929
- Not read: the Show HN "Code Mode for MCP in MCP-use's client" (2025-11). · https://news.ycombinator.com/item?id=45994560

Press and reviews
- Product and press labels are in the company file (VentureBeat 2026-03-11, SiliconANGLE and FinSMEs 2026-02-12, Forbes). Reviews on the competitors file: eseospace, wavect, sandbox0, Ultrametric. Not repeated.
- Review platforms: no G2, Capterra or Gartner Peer Insights listing of Manufact found in one search. A Slashdot comparison page "Manufact vs Metorial" exists; its contents were not read. · observed · https://slashdot.org/software/comparison/Manufact-vs-Metorial/ (search snippet). Manufact serves its own page at `/leaderboard/g2` which is a leaderboard entry for G2's MCP server, not a review. · observed · https://manufact.com/leaderboard/g2

## Conflicts
- "#1 recommended deployment option in OpenAI's docs" ("#1 recommended", YC page) against OpenAI's archived page that lists Manufact first of four under "Deployment options" with no ranking word (snapshots 2026-05-24 and 2026-06-16), and a live page of 2026-11-30 that names no vendor. · https://www.ycombinator.com/companies/manufact against http://web.archive.org/web/20260524042442/https://developers.openai.com/apps-sdk/deploy and https://developers.openai.com/plugins/build/mcp-server
- Meilleurtaux timeline: "End-to-end, the development and deployment of the MCP App went live in less than 6 weeks" (Manufact, https://manufact.com/blog/meilleurtaux-mcp-app-launch) against "connect ChatGPT to our real-time data in just under two months" (Meilleurtaux CDO, Business Wire 2026-05-29). Different start and end points are possible; neither source says which.
- iAhorro "in 4 days" (post title) against "The first deployable build was running in four working days of focused effort" with the rest of the timeline "about getting right some UI elements and passing ChatGPT app store review" (same post). · https://manufact.com/blog/iahorro-mcp-app-launch
- PredictLeads "weeks avoided": printed on the home page inside quotation marks as a customer line; the sentence is the Manufact GTM Lead's. · https://manufact.com/index.md against https://manufact.com/blog/predictleads-mcp-marketplace-review
- AgentMail "100,000+ MCP tool calls a week" (title) against "six figures of tool calls a week" at week 3 (body); the figure is not on AgentMail's own pages. · https://manufact.com/blog/agentmail-mcp-server-case-study
- "10M+ downloads" (llms.txt) against about 5.6M read from three npm packages and 180 days of PyPI. Not a proven conflict: the company's method is not stated. · https://manufact.com/llms.txt against the registry APIs
- Show HN date: "2025-08-08 Show HN front page" (company timeline) against item created 2025-07-31 (HN API). · https://manufact.com/blog/10000-github-stars against https://news.ycombinator.com/item?id=44747229
- YC Mixer Demo Day Afterparty: 2026-12-02 on the events page (company file) against "our yc party is on thursday (dec 3)" in the company page post of 2026-11-30. · https://manufact.com/events against https://www.linkedin.com/company/mcp-use/posts/. 2026-12-03 is a Thursday.
- Benchmark rank: "Manufact 95/100, 45 points above second" (Manufact, https://manufact.com/blog/mcp-deployment-platform-benchmark) against the same post's disclosure that Manufact maintains and is ranked in the benchmark, that the rubric is Manufact's, and that no latency or uptime was measured.

## Outside the checklist
- Company LinkedIn page 2026-11-30: 5,055 followers, "2-10 employees", description "the MCP cloud to get your product on Claude & ChatGPT marketplaces. Creators of mcp-use framework" · observed · https://www.linkedin.com/company/mcp-use/ · company
- November 2026 recap, company page: "100 million tool calls", a new San Francisco office, leaderboard verification (claim your server, auto-rescore on every deploy), evals on different users and reusable test accounts, SSO and two-step sign-in, parties · said · https://www.linkedin.com/company/mcp-use/posts/ · company, product
- Weekly video series "/mcp-chats" (episode on MCP Events, a final extension still in beta: "Client support is early. The MCP client matrix lists ChatGPT support of webhook delivery only") · said · same page · voice, content plan
- "Teams like AgentMail, Alpha Vantage and Context.dev use Manufact." · said · Pietro Zullo Product Hunt launch post · https://www.linkedin.com/in/pietrozullo/recent-activity/all/ · audience. Context.dev is a name not in the customer stories index.
- Discoverability scorecard across 2,691 servers: "69% are published in Claude, ChatGPT 33%, Grok 4.3%, Muse 0.7%" · said · Pietro Zullo post ~2026-10 · https://www.linkedin.com/in/pietrozullo/recent-activity/all/ · audience (market data for the problem page), narrative
- Leaderboard verification and CI rescan (GitHub Actions) · said · Pietro Zullo post 2026-11-27 · product, entry wedges
- A free Chrome extension, "WebMCP Inspector", for testing WebMCP tools on any page, launched September 2026 · said · company "September Shipped" post · product, entry wedges (a standard wedge not listed on the site pages read)
- "40 mcp-use releases across six packages" in September 2026; "mixed authentication, so one server can offer public tools and sign-in tools side by side" · said · same post · product
- "send_feedback" tool: an agent reports a failed tool call to the server's owner, enabled in Settings, Analytics · said · company page post, written by Andrew Khadder · product
- Customer-posted proof of the product as a base for a client's own surface: Wave by Vento's conference MCP ("plan your days at Wave ... just ask ChatGPT") · said · Wave by Vento LinkedIn post · audience, narrative
- Michael Smallenberger, a hackathon winner, hosts and inspects on Manufact: "Huge thanks to Luigi Pederzani and the Manufact team for mcp-use and the prize" · said · LinkedIn · audience (developer funnel)
- Hiring: "We're hiring in eng, devrel, sales and GTM" (2026-11) · said · Luigi Pederzani and Meg Hildreth posts · company, audience
- Meg Hildreth first 90 days: "10M tool calls ... surpassed 75M"; events, content motion, "over 140 contributions" · said · her post reshared by Luigi Pederzani · company, voice
- AJ Green (AI Collective) list: "top AI DevRels / builders" including Pietro Zullo, "Building Manufact", reshared by Pietro Zullo · reported · https://www.linkedin.com/in/pietrozullo/recent-activity/all/ · none
- The Trust Center names `status.manufact.com` as a status page and a security contact address on the company domain (not recorded here) · observed · https://trust.manufact.com · product
- Meilleurtaux context: "AI First" strategy to double the group in three years, Salesforce Agentforce at Meilleurtaux Placement, CEO Thomas Vandeville quoted; backed by Silver Lake, acquiring Peasy in Belgium (December 2025) · reported · Business Wire release (2026-05-29) and its "More news" list · audience (consumer financial services vertical)
- OpenAI's live docs on 2026-11-30 spell out hosting criteria a buyer reads: runtime, streaming, cold start, data residency, secrets, logging and tracing, rollback and versioning, and say the public endpoint must "Produce logs and metrics for failed initialization and tool calls"; Secure MCP Tunnel does not satisfy public submission. · observed · https://developers.openai.com/plugins/build/mcp-server · messaging, problem
- OpenAI's docs rename: Apps SDK to "plugins" (live paths `/plugins/...`, ChatGPT and Codex plugins); the home page and llms.txt of Manufact use "MCP plugins" for the same reason · observed · https://developers.openai.com/plugins/quickstart · category
- OpenAI's May-June 2026 page also named MCPcat (open-source analytics SDKs, "infers the user's goal for each session") as an option "regardless of how it's hosted": a neighbour on the analytics function Manufact sells. · observed · http://web.archive.org/web/20260524042442/https://developers.openai.com/apps-sdk/deploy · competitors
- OpenAI's February 2026 page named Alpic first with a starter template and "one-click deploy button" and did not name Manufact; Vercel in both. · observed · http://web.archive.org/web/20260211152306/https://developers.openai.com/apps-sdk/deploy · competitors
- The "Show HN" and "Launch HN" threads are the most direct public record of the objections buyers raise: MCP versus CLI and skills, auth and scopes, pricing credits, sign-up friction on the catalog. · reported · https://news.ycombinator.com/item?id=48762862 · messaging (objections table)

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://developers.openai.com/plugins/build/mcp-server | curl, Accept markdown | 43,599 | yes |
| https://developers.openai.com/apps-sdk/deploy | curl, Accept markdown | 43,599 (redirected to the plugins page) | yes |
| https://developers.openai.com/llms-full.txt | curl | 10,968,590 | yes, grepped for Manufact and mcp-use |
| https://developers.openai.com/llms.txt | curl | 6,345 | yes |
| http://web.archive.org/web/20260211152306/https://developers.openai.com/apps-sdk/deploy | curl | 9,381 text | yes |
| http://web.archive.org/web/20260524042442/https://developers.openai.com/apps-sdk/deploy | curl | 12,584 text | yes |
| http://web.archive.org/web/20260616212633/https://developers.openai.com/apps-sdk/deploy | curl | 13,136 text | yes |
| https://trust.manufact.com | headless Chrome for Testing, 8 s wait | 5,452 text plus screenshot | yes |
| https://www.facebook.com/ads/library/ (6 searches) | headless Chrome for Testing | 563 to 20,470 | yes |
| https://www.linkedin.com/ad-library/search (headless route) | headless Chrome for Testing | 693 | no, Cloudflare block page |
| https://www.linkedin.com/ad-library/search (6 searches) | Chrome tab of my own | read in full | yes |
| https://www.linkedin.com/company/mcp-use/posts/ (and articles view) | Chrome tab of my own | about 5,000 | yes |
| https://www.linkedin.com/in/pietrozullo/recent-activity/all/ | Chrome tab of my own | about 17,000 | yes |
| https://www.linkedin.com/in/luigipederzani/recent-activity/all/ | Chrome tab of my own | about 14,000 | yes |
| https://fr.linkedin.com/posts/meilleurtaux.com_meilleurtaux-chatgpt-... | Chrome tab of my own | about 3,500 | yes |
| https://manufact.com/blog/mcp-deployment-platform-benchmark | curl | 18,975 text | yes |
| https://manufact.com/blog/best-mcp-deployment-platforms | curl | 22,759 text | yes |
| https://manufact.com/blog/build-vs-buy-mcp-server-infrastructure | curl | 16,372 text | yes |
| https://manufact.com/blog/how-to-measure-mcp-server-quality | curl | read in part | yes |
| https://manufact.com/blog/iahorro-mcp-app-launch | curl | 10,045 text | yes |
| https://manufact.com/blog/meilleurtaux-mcp-app-launch | curl | 11,761 text | yes |
| https://manufact.com/blog/agentmail-mcp-server-case-study | curl | 8,785 text | yes |
| https://manufact.com/blog/predictleads-mcp-marketplace-review | curl | 7,219 text | yes |
| https://manufact.com/blog/alpha-vantage | curl (prefetched copy) | read in part | yes |
| https://manufact.com/blog/item-customer-case-study, /wave-by-vento-conference-mcp-server | curl | 9,229 and 11,831 text | fetched, headline facts only |
| https://manufact.com/prompt.md, /startups, /index.md | curl (prefetched copies) | 2,500 read | yes |
| https://news.ycombinator.com/item?id=44747229, 48762862, 48110929 | HN API through curl | full thread trees | yes |
| https://api.npmjs.org/downloads/point/2025-05-30:2026-11-30/{mcp-use, @mcp-use/cli, @mcp-use/inspector} | curl | JSON | yes |
| https://pypistats.org/api/packages/mcp-use/{overall,recent} | curl | JSON | yes |
| https://www.businesswire.com/news/home/20260529451810/en/Meilleurtaux-Accelerates-AI-Strategy-... | scraper (Firecrawl scrape) | about 5,500 | yes |
| https://github.com/agentmail-to/agentmail-manufact-mcp | curl | read in part | yes |
| search: Manufact Product Hunt launch | search (Firecrawl) | n/a | snippets (Product Hunt, X) |
| search: mcp-use Show HN | search (Firecrawl) | n/a | snippets (HN) |
| search: AgentMail Manufact | search (Firecrawl) | n/a | snippets (AgentMail docs, GitHub) |
| search: Meilleurtaux ChatGPT | search (Firecrawl) | n/a | snippets (Business Wire, LinkedIn, ia-lab-immo) |
| search: iAhorro ChatGPT | search (Firecrawl) | n/a | snippets, no iAhorro statement |
| search: Manufact reviews | search (Firecrawl) | n/a | snippets (Product Hunt reviews, Slashdot) |
| search: PredictLeads MCP | search (Firecrawl) | n/a | snippets (PredictLeads pages, LinkedIn) |
