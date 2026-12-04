---
status: emergent
scope: company
description: "Manufact voice evidence from 40 public sources"
last-reviewed: 2026-11-30
tags: [research, onboarding]
related: []
---

# Manufact, voice from public sources

Fetched 2026-11-30, 40 sources. Prefetched site copies of 2026-11-30 were read in place of a fetch; the company file was read for what it already quoted. The ad libraries were not read: no `narrative` evidence file with ad copy exists in `01-research/` yet, and another chat held the LinkedIn ad library tab.

## 02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md

Logo and press kit
- Brand directory facts: name "Manufact"; "Short tagline: The platform to ship and test MCP plugins: deploy, publish to plugin marketplaces, monitor, and run evals." · said · https://manufact.com/developers.md (2026-11-30)
- Logo file `https://manufact.com/branding/logo.svg`: a wordmark, 2808 x 500 viewBox, one path filled `black` (#000000) on a transparent ground, plus a `white` rect used as the clip. No other colour in the file. · observed · https://manufact.com/branding/logo.svg
- Press kit archive `https://manufact.com/branding/mcpuse-branding.zip` (13,419 bytes, downloaded, listed, nothing run): folder `mcpuse-branding/` holding `logo.svg`, `logo-light.svg`, `symbol.svg`, `symbol-light.svg`, `symbol-circle.svg`, `symbol-circle-light.svg`, `app-icon-dark.svg`, `app-icon-light.svg`. Files dated 2026-02-05 except the two app icons (2026-11-10). The archive and folder still carry the old name "mcpuse". · observed · https://manufact.com/branding/mcpuse-branding.zip
- Colours printed in the kit: every SVG uses only black (#000000) and white (#FFFFFF). `logo.svg` and `symbol*.svg` are black; the `-light` variants are white (for dark grounds); `app-icon-dark.svg` is a black rounded square (rx 64 of 256) with a white symbol; `app-icon-light.svg` is the inverse. `logo.svg` in the zip is byte-identical in size (5,931) to the site's `logo.svg`. No palette sheet, no colour names, no Pantone, no guidelines PDF in the kit. · observed · same archive
- The symbol is three rounded blobs (a large curved shape with two circles) in white on the black icon. · observed · `app-icon-dark.svg` in the archive
- Also served: `/favicon.svg`, `/favicon-96x96.png`, `/apple-touch-icon.png`, `/site.webmanifest`. · observed · https://manufact.com/company (HTML head)

Colours read from the stylesheets
- Compiled stylesheets read: `https://manufact.com/_next/static/immutable/chunks/3g_40g_mrubnd.css` (527,450 bytes) and `.../3mnj11r83vsdt.css` (14,098 bytes). Hex counts in the main file: #000 55, #fff 25, #fafafa 19, **#6b97ff 17**, #18181b 10, #ccc 9, #27272a 9, #a1a1aa 8, #71717a 8, #09090b 8, #0a66c2 7 (the LinkedIn share colour), #fdfcfc 6, #ec003f 6, #333 6, #1e293b 6. · observed · same files
- The only non-grey colour that repeats as a token is **#6b97ff** (a light blue): `--focus-ring:#6b97ff`, the text selection background (`--fluid-accent` fallback) and one hover state. It is a focus and selection colour, not a surface colour. · observed · 3g_40g_mrubnd.css
- Token block: `--foreground`, `--card`, `--popover`, `--primary`, `--secondary`, `--muted`, `--accent`, `--destructive`, `--border`, `--input`, `--ring`, `--chart-1..5`, `--sidebar-*`, written in `lab()`. `--primary` is lab(8.3%) = #18181b (zinc 900), `--foreground` lab(2.5%) = #09090b (zinc 950), `--muted-foreground` lab(47.9%) = #71717a, `--ring` lab(65.6%) = #a1a1aa; a `.dark` block inverts them. These are the shadcn/ui default "zinc" values: the company adopted that UI kit and never themed it. The brand colour is not a token: it is black and white. · observed · 3g_40g_mrubnd.css
- Other hardcoded colours: #ec003f (red, 6 uses, as arbitrary utilities `text-[#ec003f]`, `border-[#ec003f]`, error ring), #f99c00 (Tailwind amber-500, used at 20 and 25 percent opacity as borders), #c3a342, #e0e0e0, #ccc. Tailwind v4 palette tokens (`--color-red-500` ... `--color-orange-800`) ship unused. · observed · 3g_40g_mrubnd.css
- Second stylesheet: #0d0d0d, #ededed, #fcfcfc, a green scale (#f6fff9 to #264c37) and a blue (#5382cd, #2655a0), 1 to 4 uses each, all from an embedded third-party component. · observed · 3mnj11r83vsdt.css
- Conflict between the logo and the stylesheet is recorded under Conflicts.
- Cross-check with the scraper's `branding` format: not run (the files above are complete; one scraper call was kept for the X and YC reads).

Typefaces
- Loaded by `@font-face` in `3mnj11r83vsdt.css`, all `font-display:swap`, self-hosted woff2/ttf: **Inter** (weights 100 to 900, variable), **Outfit** (400 to 700), **EB Garamond** (400 to 700), **Source Serif 4** (400 to 700), **Caveat** (400 to 700, TTF). · observed · https://manufact.com/_next/static/immutable/chunks/3mnj11r83vsdt.css
- Applied: `--font-sans:var(--font-interface)` with `--font-interface:"inter","inter Fallback"`, and `<body class="font-sans">`, so body text is Inter. Every `<h1>` and `<h2>` on /company, /enterprise, /startups, /events, /customer-stories, the blog index and four blog posts carries class `OZPuCq_className` = `font-family:outfit`, so headlines are Outfit. `Kp3U_a_className` = Caveat appears twice, on /company only (handwritten accent). EB Garamond and Source Serif 4 are loaded but no element on the pages read uses them. Mono is the system stack (`ui-monospace, SFMono-Regular, Menlo...`), used for labels (`font-mono text-[10px] uppercase tracking-wider`). · observed · 3mnj11r83vsdt.css and the HTML of the pages above
- Headline style: `font-medium` (500), `tracking-tight`, `leading-[0.95]`, `text-balance`, sizes 4xl to 7xl on the hero. · observed · https://manufact.com/company (HTML)
- The page carries a light and a dark theme (`.dark` block, a "Toggle theme" control). · observed · same

Brand name and tone markers
- Naming: the company is "Manufact"; the framework keeps "mcp-use" (lowercase, hyphen); the LinkedIn page title reads "Manufact (YC S25)" and posts write "Manufact (YC S25)" in nearly every mention. · observed · https://www.linkedin.com/company/mcp-use/
- The archive, the LinkedIn slug, `mcp-use.com`, the Product Hunt slug and the GitHub org still use the old name. · observed · https://manufact.com/developers.md ; the zip

## 02-wiki/01-product-marketing/01-context/01-messaging/taglines.md

Home page (copy from `/index.md` and the rendered home HTML)
- Title: "Ship and test your MCP plugin on ChatGPT, Claude, Cursor, Grok and Muse". · said · https://manufact.com/index.md
- Animated hero: the H1 "Ship and test your MCP plugin on" is followed by a rotating word, in this order: **ChatGPT, Claude, Cursor, Grok, Muse** (then ChatGPT again, a loop of five). The static title lists the same five. · observed · https://manufact.com/ (rendered HTML, 2026-11-30)
- Subhead: "The MCP Cloud to get ready for every marketplace, monitor with MCP-first analytics, and run evals against every harness and client." · said · https://manufact.com/index.md
- A live counter above the hero: "Global MCP tool calls on Manufact" with a percentage that ticks (0.5199...%). · observed · https://manufact.com/ (rendered HTML)
- Buttons: "Start for free", "Set up with your agent", "See pricing", "Book a call". · said · https://manufact.com/index.md
- Four tabs in the product demo: Deploy, Test, Publish, Monitor. · observed · https://manufact.com/ (rendered HTML)
- Section headline: "From first listing to every release after." Two sentences sit under it, and they differ by surface: "Get into every plugin marketplace, see who uses your MCP, and test every release before it ships." (Markdown copy) against "Publish your MCP plugin to marketplaces and see how people use it once it's live." (rendered HTML). · said · https://manufact.com/index.md ; https://manufact.com/ 
- Three pillars: "Publish: Get into every plugin marketplace." / "Monitor: Know who uses your MCP, and what they need." / "Test: Evals for your MCP." · said · https://manufact.com/index.md
- Whole sentences under them: "Deploy in one click, catch rejection reasons before you submit, and manage every marketplace from one place." / "MCP-first analytics: the real users behind every trace, what they are trying to do, and what they tell you when something breaks." / "Plugs into your development process, wherever you host. Every release is tested before it ships." · said · same
- "Millions of tool calls. Powered by Manufact." / "Your MCP stack, on autopilot." / "Your fastest path to every AI surface" / "One MCP plugin, ready for every AI chat and coding agent your customers already use." / closing "If it's MCP, it's on Manufact." and "Ship and test your MCP plugin on every marketplace, harness and client." · said · same
- Customer one-liners on the home page: "Weeks of blind resubmission and waiting time avoided." (PredictLeads); "End-to-end, the MCP App went from development to live in less than six weeks." (Meilleurtaux). · said · same
- Marketing tone line for AI summaries: "concise 2 to 4 sentences", "the platform to ship and test MCP plugins" first. · said · https://manufact.com/llms.txt

About page (copy from `/company`)
- "Made by humans, used by agents." / "Our mission is to enable anyone to create software used by agents." / "The new product surface: MCP is becoming the most important product surface for every software company." / "The web gave every company a homepage. Mobile gave every company an app. AI agents give every company a programmable interface, and MCP is the standard those agents are converging on." · said · https://manufact.com/company
- "Close to the protocol: We build with the people defining how agents use software." / "Small team. Protocol-sized ambition." / "We are a small, stellar team of engineers and builders working where the specification, developer experience, infrastructure, and distribution all meet. We move quickly because the protocol does too." · said · same
- "Backed by people who know how developer platforms compound." / "Our story: Open source first. The company followed." The story is laid out as a GitHub pull request: "Merged manufact merged the story into main from genesis", commits "Initial commit", "Launch mcp-use Cloud", "10,000 stars", "Reviewers PZ LP ET AK", "Labels open-source mcp community". · said · same
- Quote card: "AI apps are the new browsers." Paul Graham · June 2026. · said (a quoted third party) · same
- Careers: "Do the most important work of your career." / "High trust, high standards, direct contact with users. You will own real problems end to end and help define how the next generation of software gets built." / "None of these quite fit? Strong builders rarely fit a list." Five roles, all San Francisco: Founding Software Engineer, Founding Forward Deployed Engineer, Senior Infrastructure Engineer, Developer Advocate & Partnerships, Sales Development Representative. · said · same
- No separate "Meet the founders" section: the team appears as four reviewer initials (PZ LP ET AK). · observed · same

Other pages
- Enterprise: "Manufact for enterprise: Take MCP from a team experiment to a company capability." / "Give your teams one path to build, ship, and operate MCP apps and servers. Open-source foundations, managed infrastructure, and the people who built the stack on your side." / "Bring your architecture, security requirements, and rollout plans." · said · https://manufact.com/enterprise
- Startups: "For founders building what's next" / "Bring your product to AI platforms. Build, deploy, and scale MCP Apps and Servers with the infrastructure and support your startup needs." · said · https://manufact.com/startups
- Launch Week (May 2026) day lines: "Deploy your first MCP app", "Inspector + Cross-client testing", "Vibe: Vibe code your MCP app without touching a line of code", "Publishing checks", "Public chat + Analytics"; closing "Begin your MCP journey in the fastest way". · said · https://manufact.com/launch-week
- Site promo banners: "How good is your MCP? Get a free quality score." and "So glad you're here! Use PH100 ... for $100 in credits on Pay as you go" (also FIRESHIP100). · said · https://manufact.com/company (HTML)
- X bio: "Helping dev teams build and deploy MCP servers / ChatGPT Apps / Claude connectors. mcp-use is building open-source dev tools and infra for MCP". · said · https://x.com/manufact
- LinkedIn company description: "the MCP cloud to get your product on Claude & ChatGPT marketplaces. Creators of mcp-use framework." · said · https://www.linkedin.com/company/mcp-use
- Luigi's LinkedIn headline: "Co-Founder @ Manufact (YC S25) the MCP cloud to get on ChatGPT and Claude." · said · https://www.linkedin.com/in/luigipederzani (search snippet)
- YC launch post title: "Manufact (mcp-use) - Build and deploy MCP Servers for AI Agents & MCP Apps for ChatGPT / Claude users". TL;DR: "Manufact is the MCP cloud for dev teams to ship MCP Apps and Servers in production." and "(mcp-use SDK is to the Model Context Protocol SDKs what Next.js is to React!)". Section heads: Our story, Make something agents want, Problem, What Manufact does, Ask. · said · https://www.ycombinator.com/launches/O2c-manufact-mcp-use-build-and-deploy-mcp-servers-for-ai-agents-mcp-apps-for-chatgpt-claude-users
- The YC post's lines: "When MCP came out, we couldn't believe such a powerful protocol was locked into IDEs and Claude Desktop." / "800M+ users already spend their day in those chats." / "The user just asks, and your product does the work." · said · same
- Earlier tagline of the framework: "Connect any MCP to any LLM in six lines of code." · said · https://manufact.com/blog/seed-announcement

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md

What they write about, from 75 blog entries (sitemap titles and dates), the posts read, and 50 posts per founder
- Group 1, getting listed and passing review (the problem the offer solves): submission guides for ChatGPT, Claude, Muse, Grok and Cursor; the ChatGPT submission pack; "Skills over MCP" publishing check; Muse portal walk-through; Google's MCP marketplace news; PredictLeads "Avoided Weeks of MCP Marketplace Review". About 11 of the 75 blog entries and about 9 of Pietro's last 35 own LinkedIn posts. · observed · https://manufact.com/sitemap.xml ; Pietro's LinkedIn feed
- Group 2, quality of an MCP server once live (test, evals, analytics, leaderboard): MCP evals, evals for coding agents, "How do you monitor your MCP server?", feedback tool, "How to measure MCP server quality", the public leaderboard (3,303 servers listed on 2026-11-27) and its Verified and Discoverability scores, "MCP Inspector works, ChatGPT and Claude fail". About 14 of the 75 blog entries; the leaderboard is the most repeated subject on X and on both founders' LinkedIn from 2026-10-14 to 2026-11-27. · observed · same sources
- Group 3, how to build MCP well (the protocol, craft): tool design, file uploads, auth (OAuth, mixed authentication, scoped permissions, Claude managed auth), MCP Apps (what is one, seven framework tutorials, cookbooks, CopilotKit, view tools), MCP events, OpenAPI to MCP, security, build vs buy, hosting guides and benchmarks. About 38 of the 75 blog entries. · observed · same
- Group 4, customers: nine stories on the customer-stories page (Wave by Vento, Sixtyfour, Alpha Vantage, PredictLeads, AgentMail, iAhorro, Meilleurtaux, item, Simera) plus the company page's "scored X/100 on our leaderboard" series (AgentMail 92, AgentPhone 98, item top 1% of 1,063, Context.dev an A, Speko 99, Tolt 98, Neon #1 in Data and analytics). · observed · https://manufact.com/customer-stories ; the company page feed
- Group 5, the company itself: funding and rename (2026-02-04 "IT'S OFFICIAL mcp-use is now Manufact", 2026-02-12 seed), tool-call milestones, the new SF office, events, hiring. · observed · https://www.linkedin.com/posts/luigipederzani_its-official-mcp-use-is-now-manufact-activity-7424845191942950912-I3XV (date derived from the post id)
- The tool-call count is the company's own running number: 10M (2026-09-01), 28M (September), 39,134,980 for October with the series "Jun: 368,451, Jul: 2,372,368, Aug: 8,900,017, Sept: 18,811,974", 50M (2026-10-17), 60M (2026-10-30), 100M (November), and "Next stop, 1 Billion". · said · Luigi's and the company's LinkedIn posts of 2026-09-01, 2026-11-03, 2026-10-17, 2026-10-30, 2026-11-24, 2026-11-30
- Stance lines that read as a point of view: "It's clear that your product will be available as MCP or it won't exist anymore, build it on Manufact (YC S25)" (Pietro, 2026-11-16); "MCP is becoming the most important product surface for every software company." (About); "Working tools are not a readiness signal." (PredictLeads post); "Software products are already being accessed by, and will be accessed mainly by, AI agents ... That's our bet." (Luigi, seed post). · said · as cited

Founder viewpoints, who publishes and as what
- Pietro Zullo (Co-founder, byline). On the blog he writes the technical and protocol pieces ("How to Handle File Uploads in an MCP Server", the distribution guide across ChatGPT, Claude, Muse, Grok and Cursor, ChatGPT and Claude connector launches, the 10,000 stars history) in first person plural, with sources linked. On LinkedIn he posts product mechanics in numbered steps ("How to test your MCP server across coding agents: 1. Create a test suite..."), registry and portal how-tos (Muse submission, Skills-over-MCP), leaderboard data (2,691 servers checked, "69% are published in Claude, ChatGPT 33%, Grok 4.3%, Muse 0.7%"), and a few personal lines (merch photo, a question about Reddit marketing). He speaks for the company: "Manufact (YC S25)" appears in nearly every post. On X he writes lowercase long threads ("MCP turns 2!"). · observed · https://www.linkedin.com/in/pietrozullo (50 posts read) ; https://x.com/manufact
- Luigi Pederzani (Co-founder, "co-CEO"). LinkedIn only (no blog post since the seed and Meilleurtaux posts): launch announcements, metrics ("39 million MCP tool calls on Manufact (YC S25) last month"), events and hackathon results, hiring, customer thank-yous, the new-office post (163 reactions, the most engaged of the 50), humour ("Manufact PH launch > Anthropic IPO > GTA VI out"). Described by the company page as "the expert on this, having helped hundreds of companies through this process" (publishing). · observed · https://www.linkedin.com/in/luigipederzani (50 posts read) ; https://www.linkedin.com/company/mcp-use
- Andrew Khadder (Founding Engineer): one blog post (Manufact MCP v2.0, 2026-10-26) about what broke and what he rebuilt, with an error-message table and a QA loop; "Day three of launch week" video on evals. · said · https://manufact.com/blog/manufact-mcp-v2
- Meg Hildreth (Founding Marketing, joined about 90 days before 2026-11-06): bylines on the case studies and explainers (Alpha Vantage, Sixtyfour, Wave, MCP events, tool design, monitoring); on LinkedIn and X she runs events (demo nights, "Agents & Bagels", the MCP 2nd birthday, the YC afterparty on 2026-12-03) and the "/mcp-chats" video series; she is the voice of the X account in quote posts. · observed · https://manufact.com/blog ; https://www.linkedin.com/in/meghildreth (company feed)
- Pranav Gunnam (GTM Lead): one byline, the PredictLeads case study (2026-07-31), plain "Background / What the checks found / The Result / The Takeaway?" structure. · said · https://manufact.com/blog/predictleads-mcp-marketplace-review
- Enrico Toniato (CTO): one LinkedIn post reshared by Pietro; no blog byline in the index. · observed · Pietro's feed
- Company page: writes and does not only reshare. Of its 50 latest items, about 30 are the company's own posts (video series, leaderboard scores, customer notes, event notices) and the rest are reshares of founders' and Meg's posts or partner posts (Wave by Vento, Speko, Tolt). · observed · https://www.linkedin.com/company/mcp-use/ (50 of 143 items read)

## 02-wiki/02-demand-generation/01-context/04-content/subtopics.md

Recurring angles inside the groups, with examples
- Marketplace rules as a checklist: Muse submission has "three steps: Overview, Technical specs, and Review" and a "preflight checklist"; "Technical specs starts on 'Raw API.'"; a tool hint set to "true" is a string where a boolean is expected. · said · Pietro's LinkedIn 2026-09-23, 2026-10-15
- "Works in one client, fails in another": Codex retried around two server bugs; "Test in more than one agent." · said · Pietro, 2026-10-02 ; https://manufact.com/blog/mcp-inspector-works-chatgpt-claude-fails (title)
- What agents do, not just what is called: "With MCP you get to see the tools being called, but not the conversation that led to them." · said · Pietro, 2026-11-12
- A ranking as a hook: leaderboard scores of named companies, a YC section ("friendly competition"), "you can check your competitors too". · said · Luigi, 2026-11-11
- Number threads: monthly tool calls, share of servers listed per client, share of servers with MCP Apps (31 percent, then 30 percent). · said · company page and X, 2026-10-22
- Build story as a pull request or commit log (About page, "The road to 10,000 stars": "Commits are what we shipped; comments are what happened.") · said · https://manufact.com/blog/10000-github-stars (index line)
- Events as content: AGNTCon + MCPCon (San Jose, Amsterdam), a comedy show in a bar, "Agents & Bagels", "MCP's Official 2nd Birthday Party" (2026-11-19), hackathon at YC with 80 percent of 180+ builders choosing Manufact's track. · said · https://manufact.com/events ; Luigi, 2026-10-19

## 02-wiki/02-demand-generation/01-context/04-content/funnel.md

What each thing asks of the reader
- Home: "Start for free" (signup), "Set up with your agent" (a prompt to paste into an AI client), "See pricing", "Book a call"; Test section: "Book a call"; Monitor: "Explore analytics"; Publish: "Deploy now"; final: "Get started free". The same signup action is asked in four phrasings (Start for free, Deploy now, Get started now, Get started free). · said · https://manufact.com/index.md
- Blog posts end on a product line and a double ask. Case studies: "Thinking of shipping your own MCP server? Deploy your first server in under 60 seconds at manufact.com, or book a demo and we'll help you map the fastest path to production agent traffic!" Tutorials end on a command ("npx create-mcp-use-app my-server", "Push it to GitHub and deploy it on Manufact"). The seed post ends "Start building on Manufact →". Template footer on every post: "Ready to host your MCP on Manufact Cloud? ... Deploy your first server" and "Book a demo". · said · https://manufact.com/blog/predictleads-mcp-marketplace-review ; https://manufact.com/blog/manufact-mcp-v2 ; https://manufact.com/blog/seed-announcement
- LinkedIn: Pietro's posts end on a how-to or a link in the comments; Luigi's end on "Let me know what you score down in the comments" style questions and event invitations ("What should we throw next? Poker night? Karaoke? GTA 6 party? Let me know"); the company page ends launch-week videos on "Go forth and improve your MCP!" · said · LinkedIn posts of 2026-11-20, 2026-10-14, Meg's 2026-11-20
- X: short lowercase notes, a link card to manufact.com/leaderboard, quote posts of customers and of Meg. A joke format ("how to explain MCP at thanksgiving: uncle: so you work with M-C-P ... what is that"). · said · https://x.com/manufact (2026-11-25)
- Docs: a quickstart that begins "This guide walks you through deploying an MCP server from a GitHub repository and connecting it to an AI client", an onboarding prompt at manufact.com/prompt.md, and a changelog with one line per entry ("Nov 2026, Verify leaderboard servers you operate"). Neutral, second person, no jokes. · said · https://docs.manufact.com/dashboard/quickstart ; https://docs.manufact.com/dashboard/changelog
- Gives away: a free quality score for any MCP URL (the leaderboard), $100 credits on Pay as you go with codes PH100 and FIRESHIP100 (Product Hunt, Fireship), Free plan with $5 usage, a startup program (50 percent off Pro for 6 months under $2M funding), the open-source SDK, the Inspector, templates, blog tutorials and cookbooks, the YC launch offer "For the first few companies we will personally create/integrate MCP servers you need". · said · https://manufact.com/startups ; the YC launch post ; https://manufact.com/company
- Asks used by the YC launch post: "Book a call", a phone number and a founders mailbox are printed there (not recorded here). · observed · the YC launch post

The rhythm
- Blog: 75 entries in the sitemap; 14 dated in November 2026 (2, 4, 4, 5, 6, 6, 6, 10, 12, 18, 20, 20, 21, 24), 8 in October, none earlier in a regular series; cookbook posts land together (7 on 2026-10-29); case studies cluster (2026-05-28 and 2026-05-29, then 2026-07-13, 2026-07-31, 2026-10-06, 2026-11-18 to 2026-11-21). Author mix in the index of 2026-11: Pietro 3, Meg 4+. · observed · https://manufact.com/sitemap.xml ; https://manufact.com/blog
- Pietro on LinkedIn: 50 items 2026-05-11 to 2026-11-27, 35 his own (the rest are company-page reshares and others), 5 to 9 per month, about one a week. Luigi: 50 items 2026-09-01 to 2026-11-24, 32 his own, 14 to 18 items a month, about 2.5 own a week. About 40 percent of each feed carries a video. · observed · provider read, 2026-11-30
- Company LinkedIn: 143 items in total; the 50 read span 2026-10-15 to 2026-11-30, about one a day on weekdays. Series: "Launch Week" (2026-11-16 to 2026-11-20, one product a day with a face to camera: Day one publishing with Luigi, two analytics with Pietro, three evals with Andrew, four Product Hunt, five alerts with Meg), the "scored X/100 on our MCP leaderboard" notes, the monthly "what we shipped" round-up, "/mcp-chats". · observed · https://www.linkedin.com/company/mcp-use/ (50 of 143)
- X: 537 posts, 1,501 followers, joined June 2025, 73 following; about 65 items from 2026-10-13 to 2026-11-30 (about 1.4 a day), most of them link cards or quote posts; Launch Week mirrored day by day. · observed · https://x.com/manufact
- Launch cadence on the site: Launch Week in May 2026 (five days) and again 2026-11-16 to 2026-11-20 (the X and LinkedIn posts call it launch week; the Product Hunt relaunch was 2026-11-19). Monthly "What we shipped" blog post (2026-11-05 for October; the 2026-11-30 round-up is on LinkedIn). · observed · https://manufact.com/launch-week ; the company feed
- Event rhythm (events page): 2026-07-28, 2026-09-15 (weekly "Agents & Bagels"), 2026-09-17, 2026-09-22, 2026-10-08 (two), 2026-10-17 to 2026-10-18, 2026-10-22 to 2026-10-23, 2026-11-19, next 2026-12-03. · observed · https://manufact.com/events

Voice sentences, kept whole
- Site (About): "We move quickly because the protocol does too." · said · https://manufact.com/company
- Blog, Pietro: "'How do I upload a file through my MCP server?' is one of the questions we get most often. MCP does not define a way for a client to send a file to a tool yet, so every server picks its own approach." · said · https://manufact.com/blog/mcp-file-uploads
- Blog, Andrew: "Our original MCP server had a deploy tool that filled in the blanks on its own." / "Small tools still fail, so each error needs to tell the agent what to do next." · said · https://manufact.com/blog/manufact-mcp-v2
- Blog, Meg: "MCP design affects whether an agent can complete a user's task correctly." / "Instead of asking 'Is the preview ready?' every few minutes, you could ask 'Tell me when my teammate's preview is ready.'" · said · https://manufact.com/blog/design-reliable-mcp-tools ; https://manufact.com/blog/what-are-mcp-events
- Blog, Pranav: "Weeks of blind resubmission and waiting time avoided." · said · https://manufact.com/blog/predictleads-mcp-marketplace-review
- Blog, Luigi (seed): "I'm not going to do my groceries from Cursor." (quoted Pietro) and "Like Stripe is doing for global GDP, we're going to win if we can get a great number for it." · said · https://manufact.com/blog/seed-announcement
- LinkedIn, Luigi: "Last weekend I wanted to try Hermes agent. Then I remembered I'd have to reconnect all 20+ of my MCPs, one by one 😩" (the MoChiPi post, 76 reactions). · said · https://www.linkedin.com/posts/luigipederzani_last-weekend-i-wanted-to-try-hermes-agent-activity-749
- LinkedIn, Pietro: "Stop what you are doing and get your product on Claude and ChatGPT via MCP!" (377 reactions, his most engaged, 2026-07-28). · said · Pietro's feed
- LinkedIn company: "The problem with MCP is not the building. That's a prompt to Codex. It's the maintenance." (2026-10-16). · said · company feed
- Formats seen: a pull-request About page; "Background / The original plan / Why Manufact / The Result / The Takeaway?" case studies with a build-in-house against Manufact comparison graphic; numbered how-tos; short video series with a named team member; leaderboard score cards; metric lists by month; event photo posts; X quote posts and a joke format. Emoji appear on LinkedIn and X (🚀 🤝 🎂 🥳), none on the site or docs. · observed · as cited

Not found: a brand guidelines page or PDF (the press kit holds logo files only, no palette, no type spec); the LinkedIn ad library and Meta ad copy (not read this run); the X account's posts older than 2026-10-13 (the page loads about 65 items); the text of the Dasha interview; Enrico Toniato's and Meg Hildreth's personal feeds beyond what the company page and founders' feeds carry.

## Conflicts
- Logo against stylesheet: the logo and the press kit are black (#000000) and white only, and the stylesheet's repeated colours are also black, white and zinc greys, but the stylesheet adds a blue #6b97ff (17 uses, focus ring and text selection) and a red #ec003f (6 uses) that appear in no kit file. The kit names no brand colour. · https://manufact.com/branding/logo.svg against https://manufact.com/_next/static/immutable/chunks/3g_40g_mrubnd.css
- Hero sentence under "From first listing to every release after": "Get into every plugin marketplace, see who uses your MCP, and test every release before it ships." (https://manufact.com/index.md) against "Publish your MCP plugin to marketplaces and see how people use it once it's live." (rendered home page).
- Typefaces loaded against typefaces used: five families are loaded; Inter and Outfit are applied on the pages read, Caveat twice, EB Garamond and Source Serif 4 on none. The preload list alone (Caveat, EB Garamond, Inter, Outfit, Source Serif 4) overstates the type in use.
- Founder titles: YC "Founder/CEO" for both, blog bylines "Co-founder", the seed post "co-founder & co-CEO" for Luigi; Enrico's LinkedIn "Cofounder & CTO". · see the company file
- Launch date: Product Hunt "relaunching" on 2026-11-19 (Luigi, 2026-11-10) against Product Hunt as already live in the site's promo code PH100. Not resolved.

## Outside the checklist

- The leaderboard as a content and lead engine: 3,303 servers listed on 2026-11-27 (1,063 at 2026-11-13, 3,327 community on the page), Verified status by domain email or a file on the server host, Discoverability score of six checks, a YC section, a CI rescan step. · said · https://www.linkedin.com/in/pietrozullo (2026-11-27) ; https://manufact.com/leaderboard · audience, funnel
- Pricing hooks on promo banners: PH100 ($100 credit, valid 1 month) and FIRESHIP100 (valid 1 year), Pay as you go. · said · https://manufact.com/company (HTML) · offer
- Docs: quickstart paths "Deploy from GitHub", "Connect an existing server", "Launch a starter with an AI client"; changelog entries for Nov 2026 (SSO and two-step verification, profiles, CI preview checks, Verified leaderboard). · said · https://docs.manufact.com/dashboard/quickstart ; https://docs.manufact.com/dashboard/changelog · offer
- Customer proof in the company page feed: AgentMail "over a million tool calls a day", AgentPhone 98/100, Product Hunt's own MCP built with Manufact, OpenRouter, Neon, Context.dev (YC S26), Speko (YC S26), Tolt, item. · said · company feed · audience
- A partner and event ecosystem: Wave by Vento (Turin), Agentic AI Foundation, PlanetScale, Databricks/Neon, Elastic, Apollo GraphQL, Scalekit, primitive.dev, Lane, WorkOS, Parallel, LaughGPT, Clay (X). · observed · https://manufact.com/events ; the feeds · narrative, audience
- Other Manufact-made products with their own posts: MoChiPi (a personal MCP wallet, 2026-08-26), the MCP quality score catalog (2026-10-14), a screenshot CLI (blog 2026-05-18), Vibe (no-code MCP apps), the Inspector, `tunnel`. · said · Luigi's and Pietro's feeds ; sitemap · offer
- Third parties wrote about the company in a recurring voice: "Dasha" interview, Forbes, VentureBeat, SiliconANGLE, an Italian long read. · reported · see the company file · narrative
- Hiring pitch on LinkedIn: "We're hiring in eng, devrel, sales and GTM." (Luigi, 2026-11-06). · said · Luigi's feed · company
- Office: moved into a new SF office on 2026-11-16 (the Monday before the post of 2026-11-23). · said · Luigi, 2026-11-23 · company
- X handle `@manufact` verified affiliates: 5 affiliated accounts. · observed · https://x.com/manufact · company
- The YC launch page prints a phone number and a founders mailbox; not recorded here by rule. · observed · YC launch post · none

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://manufact.com/branding/logo.svg | curl (download) | 5,931 | yes, SVG read |
| https://manufact.com/branding/mcpuse-branding.zip | curl (download) | 13,419 bytes, 8 files listed, svgs read | yes |
| https://manufact.com/_next/static/immutable/chunks/3g_40g_mrubnd.css | curl | 527,450 | yes |
| https://manufact.com/_next/static/immutable/chunks/3mnj11r83vsdt.css | curl | 14,098 | yes |
| https://manufact.com/ , /index.md , /company , /enterprise , /startups , /events , /customer-stories , /launch-week , /blog , sitemap , llms.txt | curl (prefetched copies) | see company file | yes |
| https://manufact.com/blog/seed-announcement , /manufact-mcp-v2 , /alpha-vantage , /predictleads-mcp-marketplace-review , /agentmail-mcp-server-case-study , /meilleurtaux-mcp-app-launch | curl (prefetched copies) | 5,400 to 10,250 text each | yes |
| https://manufact.com/blog/mcp-file-uploads , /design-reliable-mcp-tools , /what-are-mcp-events | curl | 5,825 / 30,042 / 5,967 text | yes |
| https://docs.manufact.com/dashboard/quickstart , /changelog | curl, Accept: text/markdown | 4,930 / 42,304 | yes |
| https://www.ycombinator.com/launches/O2c-manufact-mcp-use-build-and-deploy-mcp-servers-for-ai-agents-mcp-apps-for-chatgpt-claude-users | scraper | about 4,500 | yes |
| https://x.com/manufact | Chrome tab (the scraper returned "Exchange record not found"; a stealth-proxy retry was refused by the permission check and not retried) | profile plus about 65 items | yes, after scrolling |
| search: Manufact LinkedIn company posts, Pietro Zullo posts, Luigi Pederzani posts | search (3 calls) | snippets, 30 URLs | n/a |
| LinkedIn company page posts, 50 of 143 | Alexandria harvestapi company-posts, plus one jq slice | about 195,000 | yes |
| LinkedIn Pietro Zullo posts, 50 | Alexandria harvestapi profile-posts | about 195,000 | yes |
| LinkedIn Luigi Pederzani posts, 50 | Alexandria harvestapi profile-posts | about 195,000 | yes |
