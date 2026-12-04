---
status: emergent
scope: company
description: "Manufact audience-deep evidence from 40 public sources"
last-reviewed: 2026-11-30
tags: [research, onboarding]
related: []
---

# Manufact, audience-deep from public sources

Fetched 2026-11-30, 40 sources: 9 rendered in full, 30 read as search excerpts only, 1 failed to render (a Reddit thread, excerpt kept). The pass is cut by vertical, as the operator ruled: API and data providers, consumer financial services, B2B SaaS. Read against [[05-projects/complete-your-brain/01-research/2026-11-30-manufact-audience.md]], which holds what Manufact says about its buyers.

Reading rules held. Content is quoted, never the author. Community sources carry the community and a date, no handle, no permalink. Every population is small and self-selected: people post when something went wrong, so what follows is the complaint distribution and never the market. Where the surface only gave an excerpt, the line says so. Three buyer-authored accounts are blogs by the companies themselves (3Min API twice, Docket) and are business content, not community posts.

A caution on authorship. Three sources are not buyers: the OpenAI and Anthropic pages are the store owners' rules, the Alpic post is a direct competitor of Manufact, and the MCPBundles post is a tooling vendor. They are kept because they state the rejection criteria, and are labelled.

## Vertical 1, API and data providers

Buyer accounts read: 3Min API (an API builder service, two posts), Apollo (a data platform, a job ad), and the store rules that bind every provider. Manufact's own customers in this vertical (PredictLeads, Alpha Vantage, Sixtyfour, AgentMail) are not re-read here.

What they complain about, in their own words
- "Once rejected, you wait roughly two more weeks for the next review." · reported · 3Min API blog, 2026-04-29
- "From submission to result took about two weeks or more." · reported · 3Min API blog, 2026-04-29
- "Three months went by with no word at all. The form sent no confirmation email, and there was no page to check status on." (the Claude directory, before the portal existed; approved four days after resubmitting in the portal, 2026-08-11) · reported · 3Min API blog, 2026-08-11
- "No answer doesn't mean no. We had zero signal for three months and still ended up listed." · reported · same
- "We got rejected on our first submission because we left openWorldHint as false on the tools that talk to the outside." · reported · 3Min API blog, 2026-04-29
- "Capturing on your own and uploading it gets rejected, no exceptions." (the ChatGPT screenshot field wants a template from OpenAI's Figma file, not a capture) · reported · same
- "Approval doesn't mean it's live. You also have to hit the Publish button." and "ChatGPT doesn't automatically reach for your tools in every conversation": users must `@` mention the app · reported · same

What they built in house and which stack
- A single dependency, the standard MCP SDK, so the same codebase goes to ChatGPT and Claude: "get one MCP server right and you've covered both ecosystems." · reported · 3Min API blog, 2026-04-29
- OAuth 2.1 with dynamic client registration, metadata discovery and PKCE as the default, an API key path on the same server for Cursor, Claude Code and Gemini CLI. Auth is built in house. · reported · same
- Tools deliberately not exposed: deleting the account, changing payment methods, issuing or revoking MCP auth keys · reported · same
- The post says it "intentionally left out anything tied to a specific cloud or deployment stack": hosting is not where the effort went · reported · same
- Apollo says it is "reachable today through Claude, ChatGPT, Perplexity, and a growing list of agent and headless surfaces" · said · Apollo job ad, Greenhouse, retrieved 2026-11-30

What the budget owner and the role look like (job ad read in full)
- Apollo, Partner Manager, AI Ecosystems, remote United States, $180,000 to $245,000 total cash by location tier. The role "owns" relationships with foundation model companies, agent harnesses and AI-native platforms, and must "lead on partner review, certification, and compliance processes (e.g., app store/plugin submissions) and drive resolution when a partner's feedback loop stalls or lacks specifics." Also "drive monetization strategies within each partner surface" and treat "every new surface (an MCP server, a skill, a plugin, an agent tool) as its own product decision." Minimum 5+ years in technology or API partnerships or developer relations. · observed · Apollo job ad
- Who it reports to: not stated in the ad. The ad pairs the hire with "Apollo's own R&D team" for the build · observed · same
- Seniority and function differ from the first pass: the first pass found engineers (Sanity, Numeral, Sift) and PMs (Figma, Intuit). This one is a partnerships role that owns the store review, with a salary above the engineer ads read earlier · observed · Apollo job ad against the first-pass file

Reviews of adjacent tools: not run in this pass.

## Vertical 2, Consumer financial services

Buyer accounts read: none from a broker or bank in their own words. Banks' own launch notices were reached only as a third-party database's excerpts. The vertical is read mostly through the rules that bind it, which is itself a finding.

Who is visible launching inside an AI client
- NatWest: "first UK bank to launch" a home-buying advice app in ChatGPT, 2026-04-30, with guidance on home buying and re-mortgage "using public NatWest APIs for borrowing and rate calculations, with conversations branded as NatWest" · reported · bankingnewsai.com record citing a NatWest Group press release (excerpt)
- Mizuho: a Mizuho Bank app inside ChatGPT "since July 2026" · reported · bankingnewsai.com record (excerpt)
- Experian: a credit cards app on ChatGPT, announced by Experian · reported · Experian News social post (excerpt)
- All three are large incumbents. The first-pass customers, iAhorro and Meilleurtaux, are brokers. No broker or comparison site other than those two was found in this pass.

What the stores forbid or restrict (the store owners' own text)
- OpenAI, plugin guidelines section 5.2: plugins may not "sell, promote, facilitate, or meaningfully enable" among others "unregulated, deceptive, or abusive financial services", "lending, advance-fee, or credit-building schemes designed to exploit users", "execution of money transfers, crypto transfers, or investment trades", "debt relief, credit repair, or credit-score manipulation schemes" · said (the store) · OpenAI plugin guidelines
- OpenAI section 4.2(b): never collect "government identifiers (such as social security numbers)", PCI DSS data, "access credentials and authentication secrets (such as ... MFA/OTP codes)" · said (the store) · same
- OpenAI section 5.1: digital goods and services, subscriptions included, cannot be sold; no checkout links · said (the store) · same
- Anthropic, review criteria: connectors that "transfer money, cryptocurrency, or other financial assets" are "aren't accepted" · said (the store) · Claude connector pre-submission checklist
- OpenAI, remote MCP review requirements: "For now, projects with EU data residency cannot submit plugins with MCP servers for review. Use a project with global data residency." · said (the store) · OpenAI MCP server review requirements. This sits directly on the European half of the market.
- A mortgage or insurance lead-gen app (a simulation, then a handoff to an advisor) is inside these rules as written. Anything that closes a loan, moves money or collects an identity number inside the chat is outside them · observed reading of the quoted rules, not a source statement

Regulator rules on a financial app offered inside a third-party AI client
- None found that addresses the situation directly, in the European Union, France, Spain or the United States. What exists is adjacent:
- France: ACPR recommendation 2024-R-02 of 2024-11-21, in force from 2025-12-31, on collecting client information for the duty of advice in insurance. It does not mention AI. It requires advice reasons "exposed clearly in writing ... in a specific way" and records kept "for the whole duration of the contract and beyond"; a commentator concludes a generated text interchangeable between files does not meet it · reported · Club Patrimoine, 2026-11-16 (insurance, not credit; no source found for credit brokers)
- European Union: AI Act Annex III point 5(b) lists AI used to assess "the creditworthiness of natural persons" as high-risk; one source reports Regulation (EU) 2026/1744, in force 2026-07-27, moved those obligations to December 2027. Mortgage simulation by a broker is not shown to be inside Annex III · reported · regulation-ai.eu (excerpt), Club Patrimoine, 2026-11-16, banking.vision (excerpt)
- Spain: nothing found. Two searches on CNMV, Banco de España and mortgage intermediaries returned no regulator text · not found
- United States: the CFPB's 2023 issue spotlight on chatbots in consumer finance says an institution's obligations are unchanged by the chatbot: accurate answers, a route to a human, no loops · reported · consumerfinance.gov and a bank-regulation summary site (excerpts). A trade-press piece says banks "may be breaking consumer-protection laws if the technology makes decisions impacting a customer's" account, and a LinkedIn post says banks are rewriting agreements so an AI agent's actions count as the customer's · reported · American Banker, a LinkedIn post (excerpts, titles and leads only)
- OpenAI's own help page on finances in ChatGPT treats third-party plugins that execute trades as a separate category · reported · help.openai.com (excerpt)

What they use instead and who decides: not found in the buyers' own words. No post, forum thread or job ad from a credit or mortgage broker was reached.

## Vertical 3, B2B SaaS

Buyer accounts read: Docket (conversion and marketing software, one engineering post), the host-compatibility GitHub issues, and a tooling vendor's post on shipping to two hosts.

What they complain about, in their own words
- "Every change goes back through the review cycle. That gets expensive fast if you're sharing an MCP server with other surfaces you're actively iterating on." Their answer is to run "one MCP for your ChatGPT app, another for Claude or wherever else" because "tool descriptions often need to differ per surface anyway." · reported · Docket engineering blog, 2026-02-25
- The review "takes time. What accelerated ours was reaching out through our" investor's contact, "who connected us to our OpenAI account manager. They were able to fast-track review significantly." · reported · same
- "Tool naming and descriptions are everything. ... MCP server-level instructions? We found them largely useless." · reported · same
- "Think product surface, not API dump." and "every time we thought about what we were building as an API, we made the wrong call." · reported · same
- Enterprise file URLs "can be extremely long": "smaller models corrupt long strings constantly. We saw broken links in nearly every session." They built an internal URL shortener · reported · same
- Auth first: a token in the base URL "created security exposure"; they chose a hosted identity vendor (WorkOS) · reported · same
- "We didn't build a visual UI element into our ChatGPT app, and we expected that to hurt us in review. It didn't." · reported · same

What breaks between ChatGPT and Claude (host differences)
- A widget that works in ChatGPT but not Claude because it relies on `window.openai`, localhost assets and OpenAI-specific metadata keys; "the UI iframe renders blank ... no explicit error is surfaced" · reported · GitHub, modelcontextprotocol/ext-apps issue 413
- A widget that never mounts in Claude Desktop while "tool calls kept working", traced in one report to a hand-rolled server not answering `ping`: "A liveness method broke rendering, while tool calls kept working", and the host text injected into the result told the model not to describe it, so the failure was "no card and a suppressed text answer" · reported · same repository, issue 671 (the author states most reports are not this cause)
- A third host (Grok) with an unstable iframe lifecycle for a payments connector, the same resource rendering on ChatGPT and Claude · reported · same repository, issue 750
- Tool results fill `structuredContent` in ChatGPT and a text `content` array in Claude; relative asset paths resolve against the host's sandbox origin; the init handshake is order dependent; undeclared size changes clip the app · reported · MCPBundles blog, 2026-03-31 (a tooling vendor)
- One host-compatibility guide says "if it works in ChatGPT, it works in Claude" is a misconception; Claude needs its own `ui.domain` value and "plan and admin settings differ between hosts" · reported · MCPBundles guide (excerpt)

Rules that bind a SaaS listing (store text)
- Anthropic: a tool that takes both safe and unsafe HTTP methods "is rejected"; split read and write tools; descriptions that "tell Claude how to behave" or promote products are rejected; "generic errors such as Internal Server Error or Bad Request with no detail fail review"; responses must be "reasonably sized" · said (the store) · Claude connector pre-submission checklist
- Anthropic: every submission is scanned automatically and "by default, lists it in the directory as a Community connector"; a Verified review is an escalation Anthropic decides · said (the store) · same, and the directory publishing page (excerpt)
- OpenAI: after publication, "continuous review" compares the live tool list to the published one; a server-only fix "preserves the published contract" needs no new review; a tool definition change is held until it passes checks while the old one stays live · said (the store) · OpenAI MCP server review requirements

Job ads in this vertical: the first pass already holds the Sanity, Figma, Intuit, Numeral, Sift, Plain and OpusClip ads; this pass added none beyond Apollo (data platform, above). Four personal profile snippets that described someone's own MCP build were dropped.

## Where the buyer and the company disagree

- What the first listing is blocked by: Manufact says the work is "publishing checks, submitting to ChatGPT and Claude, client compatibility, hosting, and deployment" (https://manufact.com/blog/sixtyfour-investigative-intelligence-mcp) · the buyers name submission hygiene (reviewer cannot log in, tests fail, annotations wrong, screenshot template, privacy policy) and the review wait, and say nothing about hosting: "left out anything tied to a specific cloud" (3Min API, 2026-04-29). Hosting is named as pain in 0 of the 3 buyer-authored engineering blogs read; it is named as a cost in Manufact's own stories (Alpha Vantage, AgentMail) · 3 blogs, 2026-02 to 2026-08
- What a rejection feels like: Manufact says "each blind round trip consumes weeks" and sells the pre-check as the cure (https://manufact.com/blog/predictleads-mcp-marketplace-review) · the buyers' complaint is the missing feedback, not the missing check: a rejection "only states that one or more test cases failed. It does not identify the failing test" (community.openai.com, ChatGPT Apps SDK, 2026-10), and the same reject text reported by a second developer after three rejections (2026-05). A pre-check that predicts reviewer test failures is not shown to exist; one that catches annotations and metadata is · 3 forum threads, 2026-03 to 2026-10
- What every release after costs: Manufact's segment B says each new client "adds another surface to test" and each release needs re-testing and store compliance (https://manufact.com/blog/alpha-vantage) · Docket says every change goes back through review and the fix is a separate MCP server per surface; OpenAI's own rules say server-only changes that keep the contract need no review and tool changes are scanned continuously. The buyer's answer is architecture, the store's rule is lighter than the buyer believes. The two buyer and store accounts conflict with each other · 1 blog, the store page, 2026-02 and 2026-11
- Who the buyer is: Manufact's stories name engineers, cofounders and a product and tech lead (first-pass file) · the one job ad that owns the store review is a Partner Manager, AI Ecosystems with 5+ years in API partnerships and developer relations at $180,000 to $245,000, charged with resolving "when a partner's feedback loop stalls". That is a persona the three ruled personas do not hold · 1 ad, 2026-11
- What gets a listing through: Manufact says the app "went into the store on the first try" with checks (https://manufact.com/blog/iahorro-mcp-app-launch) · a buyer got a "significant" fast-track from an investor's contact at the store (Docket, 2026-02) and recommends using any relationship "early, not after you've been waiting two weeks". A relationship is a substitute for the tool · 1 blog
- Approval on the Claude side: Manufact frames the job as getting approved in both stores · Anthropic lists every passing submission as a Community connector by default and a custom connector needs no review at all, which the buyer used while waiting: "Directory listing is about discoverability ... the actual tool calls already work end-to-end through the custom connector route" (3Min API, 2026-04-29). The Claude half of segment A is optional distribution, the ChatGPT half is the gate · 1 blog, 2 store pages
- Consumer finance as a segment A buyer: Manufact shows two brokers on the first listing (iAhorro, Meilleurtaux) · the visible bank launches in this pass are incumbents (NatWest, Mizuho, Experian), the store rules exclude moving money or collecting identity numbers, OpenAI cannot take MCP submissions from EU data-residency projects, and no regulator text on this case was found in the EU, France, Spain or the United States. A European buyer's blocker may be this residency rule, not publishing checks. The residency rule is not in any Manufact page read · 1 store page, 3 bank records

## Patterns, with their population

- Review wait is the loudest complaint, at 2 to 5 weeks for OpenAI and 5 weeks to 3 months for Claude · seen in 3 Reddit threads (r/mcp, dates not shown in the excerpts), 2 blog accounts (3Min API, Docket), 1 OpenAI forum thread, 2026-02 to 2026-10 · reported
- A test-case rejection with no failing case named · seen in 3 OpenAI forum threads, 2026-03, 2026-05, 2026-10, plus the store's own FAQ listing it as the common reason · reported
- Annotation hints (`readOnlyHint`, `destructiveHint`, `openWorldHint`) wrong or mismatched · seen in 1 blog (3Min API), 1 Reddit thread (r/OpenAI), 2 OpenAI forum threads (titles only), the store FAQ, 2026-04 to 2026-11 · reported
- Cross-host rendering and result-field differences between ChatGPT and Claude · seen in 3 GitHub issues (ext-apps) and 2 tooling-vendor pages, 2026-03 to 2026-08 · reported
- Submission assets that fail on form: screenshot template, demo account with no MFA, privacy policy fields · seen in 1 blog, the store FAQ, 3 explainer pages (a competitor's, a consultancy's, a how-to), 2026-04 to 2026-11 · reported
- A digital-commerce rejection after review: one open-source MCP server states OpenAI's review of 2026-11-13 "still rejected the app for facilitating commerce in digital services" and removed the plan-page link and upgrade tool for ChatGPT only · seen once, an anecdote, 2026-11 · reported
- The builders choose a build in house over a platform for the server: 3Min API (standard SDK, own OAuth), Docket (FastMCP, a hosted identity vendor, own URL shortener) · seen in 2 blogs, 2026-02 and 2026-04. Two companies are not a pattern, and both are small SaaS or API firms · reported

## Not found

- A buyer-authored account from a credit or mortgage broker, insurer or comparison site about building or submitting a ChatGPT app
- Any regulator rule that names a financial app offered inside a third-party AI client, in the EU, France, Spain or the United States; Spanish regulator text on any AI question
- Who signs the budget, in the buyer's words, for any vertical; who a job ad's holder reports to
- Reviews of adjacent tools (middling reviews on a review site): the surface was not run
- Twenty ads at ICP accounts: one ad was read in full, others are snippets already in the first-pass file
- Hosting or evals named as a pain by a buyer without Manufact's framing
- Threads for r/mcp and r/OpenAI beyond title and lead lines

## Outside the checklist

- OpenAI separates "plugins" from "apps" and now reviews "skills" inside a plugin; the directory is shared by ChatGPT and Codex, and Codex surfaces must pass the test cases too · observed · OpenAI MCP server review requirements · product, competitors
- OpenAI organisations must complete individual or business verification before submitting, and an unverified name "will result in rejection": a prerequisite Manufact's publishing checks may or may not cover · observed · same · product
- Template MCP server URLs, for per-customer tenants, are "only supported for trusted developers with whom we have an established relationship": a gate on a multi-tenant SaaS buyer · observed · same · segment C, product
- Anthropic's submission requires a paid Claude plan; 3Min API reports needing a Team plan in 2026-08 · reported · 3Min API blog, 2026-08-11; claude.com directory page (excerpt) · pricing, segment A
- OpenAI says "few plugins will receive enhanced distribution at publication" and developers "cannot request" it: a directory-placement limit on what a listing delivers · observed · OpenAI MCP server review requirements · narrative
- A direct competitor, Alpic, publishes a rejection-reasons article dated 2026-05-12 based on "dozens of submissions", and a Beacon check against protocol, tool quality, widgets, security and input handling; "technically solid and approved by the various directories are not the same thing" · said · Alpic blog (excerpt) · competitors, narrative
- A tooling vendor (MCPBundles) sells a UI library for ChatGPT and Claude, and MCPJam publishes how to build and test locally with no paid seat: both are alternatives to hosted testing · reported · MCPBundles blog; MCPJam blog (excerpt) · competitors
- An OpenAI plugins repository item adds a curated plugin to build apps and generate MCP tool-hint justifications; the store's guidelines now say "annotation justifications are no longer required" · observed · github.com/openai/plugins issue 188 (excerpt); OpenAI plugin guidelines · product
- Anthropic's directory has a developer portal with statuses (Draft, In review, Changes requested, Not approved, Approved, Published), per a November 2026 guide · reported · sunpeak.ai (excerpt) · product

## Quotes dropped for identifying someone

4 personal-profile snippets (their own MCP builds and titles) and the authors and handles on forum, Reddit and GitHub threads. One OpenAI support reply carried a case-routing instruction and is paraphrased only: the reply to the rejection email reaches the review team.

## Sources

Permalinks to community threads are not carried; the community and date stand in.

| URL or community | Tool | Characters | Rendered |
|---|---|---|---|
| https://developers.openai.com/plugins/deploy/app-review | Firecrawl scrape | about 12000 | yes |
| https://developers.openai.com/plugins/plugin-guidelines | Firecrawl scrape | about 14000 | yes |
| https://claude.com/docs/connectors/building/review-criteria | Firecrawl scrape (read via saved file) | 49586 incl. page config | yes |
| https://www.docket.io/blog/inside-the-build-creating-dockets-chatgpt-app-on-mcp | Firecrawl scrape | about 5000 | yes |
| https://3minapi.com/blog/building-chatgpt-app-with-apps-sdk | Firecrawl scrape | about 11000 | yes |
| https://3minapi.com/blog/getting-listed-claude-connectors | Firecrawl scrape | about 4500 | yes |
| https://www.mcpbundles.com/blog/mcp-apps-what-breaks-between-chatgpt-and-claude | Firecrawl scrape | about 17000 | yes |
| https://job-boards.greenhouse.io/apolloio/jobs/6178932004 | Firecrawl scrape | about 5000 | yes |
| https://www.clubpatrimoine.com/contenus/devoir-conseil-ia-generative-assureurs | Firecrawl scrape | about 9000 | yes |
| reddit:r/mcp, ChatGPT app submission experience | Firecrawl scrape | 0 | no, site not supported by the scraper; title and lead from search |
| reddit:r/mcp, 3 threads on OpenAI and Claude review time (dates not shown) | Firecrawl search | excerpts | excerpts |
| reddit:r/OpenAI, MCP scan failing on annotations | Firecrawl search | excerpt | excerpt |
| community.openai.com, ChatGPT Apps SDK, 3 threads on repeated rejections, 2026-03, 2026-05, 2026-10 | Firecrawl developer search | excerpts | excerpts |
| community.openai.com, 2 threads on annotation and gap rejections, titles only | Firecrawl search | titles | titles |
| github.com/modelcontextprotocol/ext-apps issues 413, 671, 750 | Firecrawl developer search | excerpts | excerpts |
| github.com/koala73/worldmonitor api/mcp/host-policy.ts | Firecrawl developer search | excerpt | excerpt |
| github.com/openai/plugins issue 188 | Firecrawl developer search | excerpt | excerpt |
| https://alpic.ai/blog/why-your-chatgpt-app-is-getting-rejected-and-what-you-can-do-about-it (competitor) | Firecrawl search | excerpt | excerpt |
| https://sunpeak.ai/blogs/chatgpt-apps-what-i-wish-i-knew/ and the sunpeak Claude directory guide | Firecrawl search | excerpts | excerpts |
| https://www.agno.com/kb/guide/when-a-directory-rejects-your-submission | Firecrawl developer search | excerpt | excerpt |
| https://www.codersarts.com/problems/chatgpt-app-rejected | Firecrawl developer search | excerpt | excerpt |
| https://www.mcpbundles.com/guides/mcp-apps-host-compatibility | Firecrawl developer search | excerpt | excerpt |
| https://www.mcpjam.com/blog/build-test-debug-chatgpt-apps-locally-mcpjam | Firecrawl search | excerpt | excerpt |
| https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy | Firecrawl search | excerpt | excerpt |
| https://claude.com/docs/directory/publish and /connectors/building/submission | Firecrawl search | excerpts | excerpts |
| https://www.consumerfinance.gov/data-research/research-reports/chatbots-in-consumer-finance/chatbots-in-consumer-finance/ | Firecrawl search | excerpt | excerpt |
| https://www.bankingnewsai.com/ai-in-retail-banking and /conversational-ai-in-banking | Firecrawl search | excerpts | excerpts |
| https://www.americanbanker.com/news/banks-face-liability-over-use-of-ai-chatbots-report-finds | Firecrawl search | excerpt | excerpt |
| https://era.app/articles/cfpb-1033-ai-agents/ | Firecrawl search | excerpt | excerpt |
| https://help.openai.com/en/articles/20001222-finances-in-chatgpt | Firecrawl search | excerpt | excerpt |
| https://www.regulation-ai.eu/en/financial-sector/ | Firecrawl search | excerpt | excerpt |
| https://www.eba.europa.eu/sites/default/files/2025-11/d8b999ce-a1d9-4964-9606-971bbc2aaf89/AI%20Act%20implications%20for%20the%20EU%20banking%20sector.pdf | Firecrawl search | excerpt | excerpt |
| https://banking.vision/en/high-risk-ai-in-banking | Firecrawl search | excerpt | excerpt |
| https://www.facebook.com/experiannews/ (Experian credit cards app post) | Firecrawl search | excerpt | excerpt |
| LinkedIn post on banks changing agreements for AI agents | Firecrawl search | excerpt | excerpt |
| LinkedIn job and profile search, 10 results | Firecrawl search | excerpts | excerpts, personal profiles dropped |
| Spanish regulator query, 8 results | Firecrawl search | excerpts | no relevant result |
| French credit-broker AI query, 8 results | Firecrawl search | excerpts | excerpts; one page read |
| Ownership and build-versus-buy query on Reddit, HN and OpenAI forum | Firecrawl search | 146009 saved | no relevant result |
