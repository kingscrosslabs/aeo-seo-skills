# Page structure and writing rules

The rules for every comparison page. "The product" means the site's product, as `product.md` names it. "<X>" is the competitor. "The site's Decisions" means the Decisions table in `aeo-seo-log.md`; it wins where it conflicts with anything here.

The page's format (a component, a content file, a CMS template) comes from `site.md` → the Comparison page row. This file describes what each section does, not how a site renders it. Map each section onto the site's own template and shared components.

Examples use a fictional invoicing API, Ledgerly, and a fictional competitor, Paybook.

## The policy: wins in the comparison, honesty in "Stay with <X>"

A comparison page argues for the product and stays believable by saying plainly where the competitor fits.

- **The comparison blocks show only the dimensions where the product is actually stronger,** chosen per competitor: the ✓/× card, the comparison table, "The <X> gap" and the question sections. No row where the two tie or the competitor wins.
- **Where the competitor is ahead goes in one place:** the "Stay with <X> if you" box (2–3 sourced items), plus at most one FAQ if a buyer would ask. This is the honest exception, and it's required: a page with no exception reads as an ad.
- **Credit the competitor once, specifically.** The "Should you choose…?" answer names who each product fits, in one sentence each. Use the competitor's one true strength from `competitors.md` → "Who it's best for".
- **Never invent a weakness,** never state a competitor strength or weakness you couldn't source today, and never predict what a competitor will do. State what it did or does.
- **Never invent a limit of the product to look fair.** The exception is about the competitor's real strengths, not made-up gaps on your side.
- **Never link to a competitor's site.** Naming it is fine. Source URLs print as plain text in the sources note.
- **Nothing false.** If a claim needs an assumption (accounts per customer, billing period, team size), state the assumption on the page before the first number that depends on it.
- No "honest alternative" or "where they win" framing, and no preamble like "We'll be upfront about this". The page shows its fairness; it doesn't announce it.

### Why the page reads as fair

1. **Concede on breadth, win on fit.** Let the competitor win on what the buyer in `product.md` cares less about (more integrations, a cheaper edge case). Win on what that buyer cares most about. Name that buyer in the hero.
2. **The comparison argues, the boxes concede.** Rows and the gap carry the product's wins with sourced cells on both sides. Concessions live in "Stay with <X> if you" and its FAQ, never as a losing table row.
3. **Same structure both sides.** "Choose <product> if you" and "Stay with <X> if you" sit side by side with parallel items, so it reads as a comparison, not an ad.
4. **A sourced fact does the arguing.** Gray ×, never red. No insults, no adjectives about the competitor.
5. **A visible "Last updated" date.** Freshness is a trust and AEO signal.

## Sections, in order

| # | Section | What it does | Rules |
|---|---|---|---|
| 1 | **Hero** | Says what this page is and who should care, in the first screen | H1: "<X> alternative" plus the core contrast ("Paybook alternative for apps that bill their own customers"). One line under it naming the buyer and the reason to switch, 30 words or fewer. One primary CTA and one secondary path (pricing or docs). Up to 3 short proof points, each from a fact source. "Last updated <date>". No jump links |
| 2 | **Is <product> a good <X> alternative?** | The verdict | A 40–60 word answer, then the ✓/× card (4–6 parallel points each side, product ✓ next to competitor ×), then the comparison table (4–8 rows, wins only) |
| 3 | **The <X> gap** | The one difference that matters most | One heading, a line naming the #1 gap, one short sourced paragraph, up to 3 big figures. One gap per page, agreed with the user at the plan gate. This section is what makes the page unique to this competitor |
| 4 | **What you get with <product>** | What anyone gets on the product, not only the differences | Feature cards from the fact sources. If the site has a shared feature list for compare pages, reuse it |
| 5 | **Should you choose <product> or <X>?** | Who each fits | A 40–60 word answer naming both in one sentence each, then "Choose <product> if you" next to "Stay with <X> if you" (2–3 sourced items) |
| 6 | **How do you switch from <X> to <product>?** | Removes the cost of switching | Numbered steps: what moves, what the user's own customers must redo, roughly how long it takes. One real example from the product's docs (an API call, a settings screen). Say plainly what has to be redone |
| 7 | **FAQ and sources** | Catches the rest of the fan-out questions | 4–6 FAQs (see below), then a sources note: every competitor source URL and the date checked, as plain text |

**Question sections:** 3 by default (alternative, choose, switch). Add a fourth only when research shows a question with its own demand that the FAQ can't hold (a pricing query with volume, an AI prompt the product should win). Every other question goes in the FAQ.

**FAQs** (4–6): the autocomplete-question and AI-prompt questions that didn't get a section (OpenSEO doesn't return People Also Ask questions). Include:
- **One pricing FAQ** ("How does <product>'s pricing compare to <X>'s?") with like-for-like numbers: the plan the buyer in `product.md` would actually buy on each side, at a stated size. Product prices come only from the pricing fact source. Skip it if the site's Decisions rule out price comparisons.
- **At most one limits FAQ** where a buyer would ask what the product doesn't do. List the real gaps from the fact sources and end on who the competitor suits better. Skip it if the site's Decisions rule it out.
- The AI prompts from research that the product should win, worded like the prompt.

**No price table or cost section** unless price is the competitor's #1 gap and the site's Decisions allow it. A competitor's own price may appear wherever it is the gap.

**Optional visual:** one image that shows the angle (the bill for the same customer on both products, an editor side by side). Include the case where the competitor wins if the visual covers it. Skip it if the table already says the same thing.

**Logos:** if the template shows logos, use the competitor's own mark from its own site, saved locally, with the source URL and date in the sources note. Make sure it stays visible on the site's background (strip a dark-mode style that turns it white).

## AEO rules

- **Question-form H2s** that match a real query or AI prompt, ending in "?". No slogan headings.
- **A 40–60 word answer directly under each question H2.** The first sentence answers ("Yes, …", "Ledgerly costs less than Paybook for…"). Name both products outright; no "it" or "they" that needs context. At least one explicit number.
- **One comparison table,** wins only, directly under the question it answers. Rows are what a buyer decides on (price at their size, free plan, setup time, who holds the integrations), not feature checkboxes.
- **Explicit numbers,** each with a source. When billing units differ (per seat vs. per account vs. per invoice), show the per-unit figure and state the assumption first.
- **Each fact appears once in prose.** The hero, the answers and the gap must not restate each other. The ✓/× card and the table may repeat a number from the prose; no fact appears in more than one paragraph.
- **One name per thing,** everywhere on the page and across the site's compare pages.

## Writing rules

- **About 5 paragraphs per page:** the hero line, the 3 answers, the gap. No paragraph over 3 sentences or about 60 words. Anything more goes in the ✓/× card, a table row, a feature card, numbered steps or the FAQ.
- **No two paragraphs in a row** in the same section. Break them with a list, table, code block or note.
- **Lead every block with the answer or the number;** context comes after.
- **600–1,200 words of visible copy,** FAQ included. Visual first: the card, table, boxes and steps carry the page.
- **Unique per competitor.** At least one section (usually the gap) exists only on this page. A template with the name swapped is thin content. Never reuse an FAQ answer or blurb from another page.
- **Voice** from `product.md`: plain, specific, calm. No hype words.
- **Two ways to act:** one primary CTA plus one secondary path. One primary button per view.

## Title, meta and URL

- **URL:** the pattern in `site.md` (usually `/compare/<competitor>`). The competitor's name in kebab-case; "alternative" wording goes in the title and H1, not the URL unless the site's pattern says otherwise. Never a year.
- **Title:** starts with the query: "<X> Alternative: <Product> vs. <X>" or "<X> vs. <Product>". Title plus the brand suffix from `site.md` stays at 60 characters or fewer.
- **Year:** only if the top results for the target query use one. If it does, it rolls over on December 1 and the page gets updated then.
- **Meta description:** 110–160 characters, starting with the query or the strongest number.

## Structured data

Use what the site generates (`site.md` → "What the site does automatically"). Don't hand-roll what the template already builds. The page needs:
- `WebPage` with `dateModified` equal to the visible "Last updated" date.
- `BreadcrumbList`: home › compare hub (if there is one) › "<X> alternative".
- `FAQPage` with a page-unique `@id` (`<url>#faq`) holding every question section and every FAQ, word for word. Nothing in the schema that isn't on the page.
- `Organization` and the product's own type (`SoftwareApplication`, `Product`) if the site already emits them.

If the site can't produce one of these, note it for `aeo-seo-technical-audit` instead of adding page-local markup.

## Internal links

- The compare hub lists the page, if the site has a hub and the user wants this competitor listed (ask; some competitors stay unlisted on purpose and the reason goes in the Decisions table).
- Nav or footer link, if the site lists compare pages there.
- **Inbound:** 2–4 existing blog posts or pages that name the competitor or the category get a contextual link, anchor text = the target query ("Paybook alternative"). Propose the edits at the plan gate; make them after approval.
- **Outbound:** at least 2 internal links to pricing, docs, feature or use-case pages, and to the site's other compare pages where relevant. Never a page that isn't live yet.

## When to make an X-vs-Y page

A page comparing two competitors, with the product as the third option, only when all hold:
1. "<x> vs <y>" has measurable demand in OpenSEO, or it's an AI prompt where neither answer names the product.
2. The product beats both on the buyer's deciding dimension, so the third-option section can be wins-only.
3. Both competitors already have their own compare page on the site (link both).
4. The user approves: it names two competitors on one URL.

Structure: a neutral, sourced table of facts on the two (no ranking, the product not in it), then "Is there an alternative to both <x> and <y>?" with the product's wins. Same sourcing, AEO and schema rules.
