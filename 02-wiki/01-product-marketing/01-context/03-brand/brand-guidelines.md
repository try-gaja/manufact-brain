---
status: emergent
scope: company
description: "How the company looks and sounds, and the pre-publish checks"
last-reviewed: 2026-11-30
tags: [brand, voice]
related: []
---

# Brand guidelines

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.9 | source: https://manufact.com/branding/mcpuse-branding.zip · 05-projects/complete-your-brain/history.md -->

**Manufact publishes in black and white, with the zinc greys of its interface and one light blue for focus and selection, sets its headlines in Outfit and its text in Inter, and signs with a wordmark and a symbol of three rounded shapes.** It sounds like an engineer explaining the protocol to another engineer: numbered steps, a number in every launch post, plain verbs, and the jokes kept for LinkedIn and X.

## Logo

The wordmark "Manufact" in black on a transparent ground, a white version for dark grounds, and a symbol of three rounded shapes on a black or a white app icon: https://manufact.com/branding/logo.svg, and the kit https://manufact.com/branding/mcpuse-branding.zip, still named for mcp-use.

## Colours

<!-- source: https://manufact.com/_next/static/immutable/chunks/3g_40g_mrubnd.css · https://manufact.com/branding/logo.svg -->
| Name | Hex | Used for |
|---|---|---|
| Black | #000000 | the wordmark, the symbol and the dark app icon |
| White | #FFFFFF | the logo and the symbol on dark grounds, the page ground |
| Zinc 950 | #09090B | body text |
| Zinc 900 | #18181B | primary buttons and dark surfaces |
| Zinc 50 | #FAFAFA | light grounds and cards |
| Zinc 500 | #71717A | secondary text |
| Light blue | #6B97FF | the focus ring and the text selection, the one colour beyond the greys |
| Red | #EC003F | errors |

## Typefaces

<!-- source: https://manufact.com/_next/static/immutable/chunks/3mnj11r83vsdt.css -->
Outfit for headings, weight 500 with tight tracking; Inter for body text, a variable face from 100 to 900; the system monospace for labels set small and uppercase.

## Do and do not

| Do | Do not |
|---|---|
| set the wordmark in black on light grounds and in white on dark ones, from the kit | colour the wordmark: the kit prints it in black and white only |
| keep the light blue for focus, selection and one highlight | fill a surface with the blue or the red |
| set headings in Outfit and text in Inter | use EB Garamond or Source Serif 4, which the site loads and no page uses |
| write Manufact for the company and mcp-use, lowercase with a hyphen, for the framework | call the company mcp-use, the name it left on 2026-02-04 |

## Voice principles

<!-- source: https://www.linkedin.com/in/pietrozullo · https://manufact.com/blog/manufact-mcp-v2 · https://x.com/manufact -->
1. **Name the protocol detail.** A sentence names the client, the hint or the field that broke: "a tool hint set to "true" is a string where a boolean is expected".
2. **A number in the post.** Tool calls by month, servers on the leaderboard, days to a launch: the company publishes its own running count.
3. **Steps a reader can follow.** Numbered how-tos that end on a command or a link, as "How to test your MCP server across coding agents: 1. Create a test suite".
4. **The builder signs.** A post is written by the person who built the thing: Andrew Khadder on the MCP server he rebuilt, Pietro Zullo on the submission rules.
5. **Light where the channel is light.** Jokes, emoji and event invitations on LinkedIn and X; none on the site or in the docs.

## Checklist before publishing

1. **Conversation.** Would the author say this to a customer in a working session? If it reads too polished, rewrite it.
2. **Specificity.** Could this line appear unchanged in a competitor's post? If yes, it is not ours.
3. **Experience.** Does it require having built, sold or failed at something? If it could be written from reading alone, the voice is missing.
4. **Value.** Does it teach something new, raise trust, or make the reader want to send it to a peer?
5. **Numbers.** Are all the numbers real, and does the piece say where each one comes from?
6. **Cold read.** Read it as a stranger would: ask a third party, or an LLM told to read it cold, then read it aloud.
7. **AI patterns.** Does it sound like AI? Readers spot the patterns, such as "X isn't just Y, it's Z" or "The hard truth".
8. **Terminology.** Are the terms the ones of the messaging and the positioning, or has the piece drifted into generic language?

**This page is read from the public site.** Put the brand book, the press kit or the logo files in `09-sources/raw/` and ask the brain to process them: `ingest` rewrites this page from them.

## Related documents

- [[01-foundations/04-narrative/messaging.md]], what the company says; this page decides how it looks and sounds
- [[01-foundations/04-narrative/positioning.md]], the position every piece holds
- [[02-wiki/02-demand-generation/01-context/04-content/pillars.md]], what each author writes about in their own name
- [[.claude/rules/banned-formulas.md]], the phrases no page and no post uses
