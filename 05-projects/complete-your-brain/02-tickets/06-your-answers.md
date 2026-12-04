---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/01-identity/identity.md]]

- [ ] Is the team five people today, as Y Combinator lists, with five roles open?
- [ ] Did mcp-use become Manufact on 2026-02-04, the date of Luigi Pederzani's post?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Is Enrico Toniato a co-founder, as his own profile says, beside Pietro and Luigi?
- [ ] Did the $6.3M seed close on 2025-09-01 and get announced on 2026-02-12?

### [[01-foundations/03-offer/packaging.md]]

- [ ] Are the legacy plans sold to existing customers only, never to new ones?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is Enterprise onboarding included in the contract price, with no separate fee?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Do API and data companies bring most of your paying customers today?
- [ ] Is the United States your first market, ahead of Europe?

### [[01-foundations/02-audience/02-segments/03-mcp-across-the-company.md]]

- [ ] Has any enterprise bought Manufact for MCP servers its employees use, beyond apps for customers?

### [[01-foundations/02-audience/01-icp/exclusion-rules.md]]

- [ ] Do you decline teams that build agents and ship no MCP server of their own?

### [[02-wiki/04-revenue-operations/01-context/02-scoring/account-scoring.md]]

- [ ] Is a public MCP server with no store listing your strongest sign of fit?

### [[02-wiki/01-product-marketing/01-context/02-personas/cto-or-vp-engineering/profile.md]]

- [ ] The CTO or VP Engineering is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/ai-platform-engineer/profile.md]]

- [ ] The AI or platform engineer is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/ai-channel-product-manager/profile.md]]

- [ ] The product manager of the AI channel is our reading of who buys: is it right, and what would you change?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Is a release tested in every client the asset you lead with on a sales call?
- [ ] Is "10M+ downloads" the sum of every mcp-use package since launch?
- [ ] Is "20% of US500" a count of developers using mcp-use, with a method you can share?

### [[01-foundations/04-narrative/positioning.md]]

- [ ] Do buyers compare you with Alpic more often than with hosting on Vercel?
- [ ] Does "#1 recommended in OpenAI's docs" refer to its deploy page of May and June 2026?

### [[01-foundations/04-narrative/messaging.md]]

- [ ] Are Meilleurtaux's six weeks counted from the first build, beside its own "just under two months"?
- [ ] Is "MCP is a dead end, CLI and skills win" the objection you hear most?

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [ ] Would you run the publishing checks free on a prospect's public server as a first offer?

### [[02-wiki/02-demand-generation/01-context/01-motion/account-prioritization.md]]

- [ ] Does a founder own every Tier 1 account while the sales hire ramps?

### [[02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md]]

- [ ] Is black and white the brand palette, with #6B97FF kept for focus and selection?

### [[02-wiki/02-demand-generation/01-context/04-content/subtopics.md]]

- [ ] Will you keep publishing the tool-call count every month?

### Competitors

- [ ] Alpic, FastMCP Gateway by Prefect and Vercel are researched: research others by name, such as Mcpfy or Blaxel?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
