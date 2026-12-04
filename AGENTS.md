> For Mintlify product knowledge (components, configuration, writing standards),
> install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

This repo is Cortana's help site, **help.usecortana.ai**. The same standard lives in the app repo
(`AgentKong/AgentKong_App`) as the `help-docs` skill, `.claude/skills/help-docs/SKILL.md`. Keep the two in sync.

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Run `mint dev` to preview locally
- Run `mint broken-links` to check links

## Two readers, one page

1. **A customer** who wants A-to-Z instructions with zero noise.
2. **The support AI**, which reads every page section by section (each heading is one unit) and links its
   answers to that heading. Every section makes sense on its own, and renaming a heading breaks its links.

Matei (2026-08-31): "Simpler docs are better, linear orientation is best. Overview: do this, do this, do this.
Screenshots in a timeline."

Matei's law (2026-12-02, after reading the help docs page by page): too much text and the wrong structure
overwhelm a person. The AI has the full context, so it should organise the information better than any person
would. Where an older line here disagrees, the law wins.

## Where a page goes: parent, child, sibling

- **An A-to-Z setup guide is only the path everyone walks**, numbered (4, 4.1, 4.2…). Ad Tracking's old A-to-Z
  is the model, down to "download the Chrome extension and set up Meta Ads".
- **What isn't for everybody is not an A-to-Z page** (NMI payments, Instagram and Facebook comments, Google LSA,
  Instagram and Messenger DMs, tracking links):
  - a simple one is a **child** of the page it belongs to (NMI is just a conversion source, so it goes under
    conversion sources, maybe as a detailed toggle);
  - a bigger one gets **its own section** outside the A-to-Z.
- **Siblings sit under one parent.** Zoom and WebinarJam go under "Connect the webinar platform", not two pages.
  Import history is a child of conversion sources.
- **One app page = one doc page** at most. A sub-feature is a child or a toggle, never a page beside it.
- **A new kind of data with no clear home** (contacts vs the CRM pipeline, custom audiences): stop and ask Matei,
  a new page or merged into one, before you write it.
- **Any restructure** (moving, merging or splitting pages) gets Matei's OK, page by page.
- **Copy these:** Calendar (numbered, timelines, lots of pictures), Cortana Forms, Video tracking, Webinars, AI
  agents, the Sales dashboard (it still needs its numbers). **Never these:** CRM (one giant chunk), Cortana Claw
  (to be removed: the MCP developer docs replace it).

## The shape of a page

Lean on top, deep underneath. In order:

1. **Frontmatter**: `title` (sentence case) and `description` (one sentence a support answer could open with).
   Add `last-verified: <date>` and the app route the page documents.
2. **Loom and transcript**, only if a Loom exists (never hold a page for a video): the embed, then the verbatim
   transcript in an `<Accordion>`.
3. **Overview**: 2 or 3 sentences: what this is, what you have at the end.
4. **The walkthrough**: short `##` sections in the exact order the app asks for them, numbered steps inside.
   **UI labels** in bold, exactly as the app shows them. One full-screen screenshot per meaningful moment, in a
   `<Frame caption>` with real alt text.
5. **Depth at the bottom, never in the body**: anything technical, edge-case or long goes in an
   `<AccordionGroup>` below the walkthrough, one `<Accordion>` per topic (every setting: what it does, its
   default, our recommendation; how counting rules work; limits; troubleshooting). A person skips it; the support
   AI reads it.
6. **FAQ**, at the bottom, in a toggle: 3 to 8 questions written the way a frustrated customer types them.
7. **Next step**: one line or a `<Card>` to the next page in the journey.

## Style

- **Lots of negative space and line breaks.** No bulky blocks that mix bold, bullets and plain text, and no
  clashing colour callouts stacked together.
- **Never describe in text what the picture already shows.** Never state the obvious ("pick a font and size").
- **The step names the action; the picture shows the screen.** The support AI never sees the pictures, so a step
  names what to do and the exact button: "Click **Save**", never "click the button shown above".
- **Never use em dashes** in a page: not in text, captions, alt text or descriptions. Use a colon, a comma or a
  new sentence.
- **Never assume.** Every label, default, toggle and error message is checked against the app. What you cannot
  check is marked `TODO: verify`, never invented.
- Use active voice and second person ("you")
- Keep sentences concise: one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references

## Screenshots

- **Never a real customer's data.** Before any capture, swap real names, emails, amounts and business labels
  (calendar names, offer names, domains) for presentable fakes, the same personas across a page.
- **Always the full screen, white (light) mode only.** Never a narrow sliver of the page. Capture at 2x.
- **Every screenshot points:** boxes, highlights and arrows on what the step is about. Prefer one full-screen
  capture with several numbered highlights (purple rounded outlines, a numbered badge in brand purple `#a855f7`)
  over several pictures. The badge numbers match the step numbers. The Chrome extension pages are the example.
- Files: `images/<area>/<page-slug>/NN-verb-noun.png`, with the raw captures in a `raw/` folder beside them.

## How a change ships

- A branch (`docs/<topic>`) and a pull request into `main`. Matei reviews every doc change and approves it before
  it merges, the docs machine's drafts included: never a self-merge.
- Before the pull request: every label checked, `mint broken-links` clean.
- A merge to `main` publishes the site. The support AI reads the new pages at its next sync, every 6 hours.

## Terminology

- **Payment link**: a Cortana-generated checkout URL (Stripe, Whop, Fanbasis, or PayPal) sent from **My Links** or the extension **Payment Link** tab. It is a card form, not a sales page.
- **Tracking link**: a contact-specific short link to a destination you control. One contact + one destination = one link.
- **Embedded checkout**: a Cortana checkout snippet that runs on the customer's own page (or an AI-built page they host). It carries attribution, rep credit, and commissions. Cortana does **not** host a testimonials wrapper around Stripe.
- **High-ticket send**: when a buyer needs testimonials or a "what's included" list before paying, do **not** send a payment link and do **not** propose a Cortana-hosted checkout page. Tell them: build (or AI-generate) a sales page, paste the embedded checkout, save that URL as a tracking link, and have the rep send the tracking link for that one contact. Same motion as the payment URL builder. Canonical page: [Send a sales page](/sales/send-a-sales-page).

## Content boundaries

- Do not document, propose, or invent a Cortana-hosted sales page, testimonials wrapper, or "what's included" checkout theme. That is not a product. The documented path is: customer-hosted (or AI-built) page + embedded checkout + tracking link per contact. Canonical page: `sales/send-a-sales-page.mdx`.
