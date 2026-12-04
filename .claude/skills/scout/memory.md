---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-30 | company | llms.txt, home, pricing, compare and developers as Markdown, platform pages, blog, customer stories | curl -sL, the site serving Markdown and `Accept: text/markdown`, about 25 reads | trust.manufact.com an empty client-side shell |
| 2026-11-30 | company | Y Combinator profile and launch, GitHub org, VentureBeat, LinkedIn records | Firecrawl scrape and search | the LinkedIn company page as a data-provider record only |
| 2026-11-30 | competitors | Alpic and Prefect pages as Markdown or HTML, llms.txt of each, two roundups | curl -sL, 29 reads | none |
| 2026-11-30 | competitors | Vercel docs, pricing and templates, comparison pages, searches | Firecrawl scrape and search | a Reddit thread unsupported; one guessed Vercel template URL a 404 |
| 2026-11-30 | audience | nine customer stories, the FAQ | curl -sL with `Accept: text/markdown`, answered in HTML and stripped locally | none |
| 2026-11-30 | audience | job ads, directory counts | Firecrawl search snippets; Firecrawl jobs_search returned 0 rows on three queries | LinkedIn job pages not opened |
| 2026-11-30 | audience deep | store review rules, builders' blogs, a job ad, regulator pages | Firecrawl scrape and search, developer search for GitHub issues and the OpenAI forum | Reddit threads unsupported by the scraper, excerpts used |
| 2026-11-30 | narrative | OpenAI docs and their web archive snapshots, Manufact's blog, npm and PyPI counts, HN threads | curl -sL, about 45 reads, the HN and registry APIs | none |
| 2026-11-30 | narrative | Meta Ad Library, trust centre | headless playwright-core, Playwright MCP held by another chat | none |
| 2026-11-30 | narrative | LinkedIn Ad Library, the founders' and company's LinkedIn activity | a Chrome tab of the subagent's own | the LinkedIn Ad Library in headless Chrome, a Cloudflare block page |
| 2026-11-30 | voice | logo, press kit zip, stylesheets, blog posts, docs | curl -sL, the kit downloaded once | none |
| 2026-11-30 | voice | the founders' and the company's LinkedIn posts | Alexandria harvestapi, 50 posts each | none |
| 2026-11-30 | voice | X | a Chrome tab | the scraper on X, a stealth retry refused by the permission check |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
