---
status: emergent
scope: company
description: "Before and after, told through named people"
last-reviewed: 2026-11-30
tags: [marketing]
related: []
---

# User stories

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://manufact.com/customer-stories · 05-projects/complete-your-brain/history.md -->

**Three moments at Ridgeline Data, a data API company of 300 people, each told today and once Manufact is in place.** [HYPOTHESIS] Built by us: Maya Okafor is its platform engineer, Tom Brandt its CTO, Priya Shah the product manager of its AI channel.

## The first submission

| Before | After |
|---|---|
| Maya has the MCP server working and a launch date for the ChatGPT app in ten days | Maya has the same server and the same launch date |
| she reads the store's guidelines page by page and fills the form | she runs the publishing checks on her preview URL |
| she sets the tool hints from memory and takes screenshots by hand | the checks flag two tools with no output schema and a hint typed as a string, and she fixes them |
| she submits and waits | the submission pack writes the listing copy, the screenshots and the reviewer's test cases |
| two weeks later the rejection says that test cases failed, and names none | she submits once |
| she guesses, fixes three things and submits again | the app is approved before the launch date |
| the launch slips, and Priya explains it to marketing | Maya is the engineer who shipped Ridgeline into ChatGPT on the date |

## The release after a client update

| Before | After |
|---|---|
| Maya ships a change to the search tool on a Tuesday | Maya ships the same change |
| she tests it in ChatGPT and it works | the eval suite runs it in ChatGPT, Claude and Codex across three models |
| Claude has updated how it renders widgets | the Claude run fails with a screenshot of the blank widget |
| the widget renders blank in Claude, with no error shown | the merge is blocked, and a fix prompt goes to her coding agent |
| on Thursday a customer writes to support | she fixes it and the suite passes in every client |
| Priya reads the ticket and asks what else is broken | Priya sees the week's goals and the one failed tool in the analytics |
| Maya spends Friday clicking through every client | Maya ships on Tuesdays and trusts the result |

## The third team asking for a server

| Before | After |
|---|---|
| Tom has two teams with MCP servers and a third asking | Tom has the same three teams |
| each team built its own auth and hosting | the first two run on Manufact in Ridgeline's own cloud, behind SSO |
| security reviews the third stack from the start | security reviewed the platform once, with its roles and audit logs |
| the review takes a quarter | the third team starts from Maya's template on the first day |
| the team waits, and builds a fourth way to do auth | the server ships in its first sprint |
| the executives ask why MCP is slow at Ridgeline | the executives read one dashboard of usage across the three servers |
| Tom spends the board meeting on delays | Tom is the CTO who set the standard every team ships on |

## Related documents

- [[02-wiki/01-product-marketing/01-context/01-messaging/use-cases.md]], the situation each story tells as a scene
- [[02-wiki/01-product-marketing/01-context/01-messaging/messaging-matrix.md]], the persona and the value each story carries
- [[02-wiki/01-product-marketing/01-context/02-personas/README.md]], who the people in the stories are

<!-- CTA -->
---

## Want a story for every use case?

gaja reads your calls and writes a before and after for each use case, set in your customer's working day. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
