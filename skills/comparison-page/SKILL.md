---
name: comparison-page
description: 'Writes or updates a comparison page on the user''s site: "<competitor> alternative" or "<product> vs <competitor>". Researches the queries and AI prompts people use, re-fetches and dates every competitor claim, shows only the dimensions where the user''s product is actually stronger, puts where the competitor fits in a "Stay with <X> if you" box, and adds question-form sections, quotable answers, a comparison table, FAQs and schema. Approval before drafting and before publishing. Use when the user says "comparison page", "compare page", "<competitor> alternative page", "<X> vs <Y> page", "update the <competitor> compare page", or "refresh the compare pages". Not for listicles comparing several tools (use blog-post).'
---

# Comparison Page

Writes one comparison page per competitor, from research to a live page. The page wins "<competitor> alternative" and "<competitor> vs <product>" searches, and is the page AI engines quote when someone asks for an alternative. Every competitor fact is sourced and dated, and the page never links to the competitor. It stops for approval twice: on the page plan, and before publishing. It doesn't write listicles comparing several tools (that's `blog-post`) or decide which competitors deserve a page (that's `topic-plan`).

**The idea behind every rule below:** a comparison page is believed only when it's specific and fair. The comparison shows the dimensions where the product really wins, each backed by a fact checked today. The "Stay with <X> if you" box says plainly who the competitor suits. A page that could be rebuilt by swapping the competitor's name has no reason to rank.

**References in this skill:**
- `references/page-structure.md`: the policy, the sections in order, the AEO and writing rules, title and schema, internal links, and when to make an X-vs-Y page. Read it before Step 5.
- `references/openseo-credits.md`: which OpenSEO calls cost credits, the cache, and the budget rules. Follow it for every paid call.
- `references/manual-checks.md`: the checks to run by hand when the site has no check command for comparison pages.
- `references/de-ai-checklist.md`: the fallback when `humanizer` or `no-ai-slop` isn't installed.

## Step 1: Load the site profile

Before doing anything, load the site's AEO/SEO profile.

1. **Find it.** Check the project's CLAUDE.md or AGENTS.md for a line starting `AEO/SEO profile:` and use that path. Otherwise use `aeo-seo/README.md` in the current project. If it isn't there, search the project for `aeo-seo/README.md` (skip `node_modules`): use it if there's exactly one, and ask which site if there are several. If the user names a site you're not in, check their global CLAUDE.md or AGENTS.md for an `AEO/SEO sites:` list and use that site's path.
2. **Read the index.** Open the profile's `README.md` and read the files it lists for every task: at minimum `site.md`, `product.md`, and the Decisions table plus the last two weeks of `aeo-seo-log.md`. Open the other files (banks, competitors, research) only when this task needs them.
3. **Respect what's settled.** If a decision in the log rules out this work, or the log shows it's already done, stop and say so instead of redoing it. Decisions win over this skill when they conflict.
4. **Check OpenSEO.** Run `whoami` on the OpenSEO MCP, then `list_projects` to get the ID of the project `site.md` names. If it isn't connected, stop and point the user to the OpenSEO setup in this repo's README. Never guess search volumes or rankings.
5. **No profile?** Stop and offer two choices: run `aeo-seo-setup` (recommended), or point to where the profile lives.

Never state a fact about the product that isn't in one of the fact sources `product.md` lists. If the work needs one that isn't there, ask, or leave a clearly marked `[placeholder]`.

Never publish anything from `product.md` → Private, not quoted, paraphrased or hinted at, on a page or in any public file (`llms.txt`, structured data, alt text, commit messages on a public repo). It's context for you, not copy.

**For this skill, also read:**
- `site.md` → the Comparison page row of "Where each page type lives" (URL pattern, source file, the page to copy), the Design system, Commands, Shipping, the list of every page, and "What the site does automatically".
- The existing comparison page the row says to copy, and the template or component behind it. It sets the page format: which sections and fields exist and what they're called.
- `product.md` → Who it's for, What makes it different, and "Where the true facts live" (pricing, what's live, approved claims, what the product does).
- `competitors.md` → this competitor's section.
- `query-bank.md`, `user-questions.md`, `experience-bank.md`, and `research/` for this competitor.

If `site.md` has no Comparison page row, the site has no comparison pages yet. Say so and stop: the page needs a home first. Offer to work out the URL pattern, the template and its sections (from `references/page-structure.md`) with the user, and whether there will be a compare hub, then add the row to `site.md`.

## Step 2: Intake

Establish these. Ask only for what the request and the profile don't already make clear:

1. **Competitor:** its current name (check for renames in `competitors.md` → Notes), and the slug from the site's URL pattern.
2. **New or update:** if a page for this competitor exists, go to [Updating an existing comparison page](#updating-an-existing-comparison-page).
3. **Page type:** one competitor (the default), or an X-vs-Y page. X-vs-Y pages have their own conditions in `references/page-structure.md`; check them before going further.
4. **Listed or unlisted:** whether the page goes on the compare hub, nav or footer. Check the Decisions table first; ask if it's silent.
5. **The buyer:** from `product.md` → Who it's for. The page is written for that buyer, not for everyone who uses the competitor.

If the competitor has no section in `competitors.md`, add one in its format before Step 4.

## Step 3: Target queries

No approval needed. Just do it, following `references/openseo-credits.md` for every paid call: cache first, batch, write back.

**A. Build the query set.** Before writing a word, list the candidates for this competitor:

| Intent | Patterns | Where it goes on the page |
|---|---|---|
| Alternative | `<x> alternative`, `<x> alternatives`, `<x> <category> alternative`, `<old name>` if renamed | Title, H1, the first question section |
| Versus | `<x> vs <product>`, `<product> vs <x>`, `<x> vs <y>` | The comparison table and the "choose" section |
| Pricing | `<x> pricing`, `is <x> free`, `<x> cost per <unit>` | The pricing FAQ, and a table row if price is a win |
| For the buyer | `<x> alternative for <buyer>`, `<x> for <use case>` | The hero line and the "choose" section |
| AI prompts | "best <category> for <buyer>", "cheaper alternative to <x>", the prompt the product's angle should win | FAQs and question H2s worded like the prompt |

Add every candidate to `query-bank.md` with intent `eval` and the right source.

**B. Search data**
- **Already ranking?** Run `get_search_console_performance` (free) for the candidates, with dimensions `['query','page']`. If a page on the site already ranks at positions 5–20 for the alternative or vs query, update that page instead and tell the user.
- **Real numbers.** Get volume, KD and CPC for the whole set in one `get_keyword_metrics` call. Pick the target query (usually `<x> alternative`, or the vs form if it has clearly more demand). The rest become the title's second half, H2s and FAQs.
- **Read the live results** (`get_serp_results`, depth 20, `finalUrls: true`, for the target query and the top vs query in one call): what kind of page ranks (the competitor's own alternatives page, listicles, review sites, other vendors' compare pages), whether an AI Overview or People Also Ask shows (OpenSEO doesn't return their text: gather the questions from autocomplete question forms and AI answers, per `references/openseo-credits.md`), whether the top results use a year in the title, and where they're weak (stale prices, no sources, no switching steps).
- **What AI engines say.** Run `explore_prompt` on 2–3 of the AI prompts from the query set. Record which products each answer names and which pages it cites, and whether the product appears. The prompts where it doesn't become FAQs or question H2s. Use `exa-search` (or web search) for a wider look at what gets cited.
- **Overlap with the site's own pages.** If a listicle, another compare page or a feature page is close to this query, fetch its query's results in the same batch and compare the two top-10 URL sets:
  - **Under ~30% shared URLs:** build both. The new page doesn't use the sibling's query in its title or H1, and the two link to each other.
  - **30% or more:** don't build. Update the existing page and tell the user.

Set the target query to `targeted: <slug>` in `query-bank.md`, and mark the queries the page will cover as H2s or FAQs `answered-by: <slug>`. If another page already targets the query, stop and tell the user.

## Step 4: Source and verify

No approval needed. Every competitor fact on the page is fetched today, from the competitor's own pages.

1. **Fetch the competitor's sources:** the pricing page (try `/pricing.md` and `/llms.txt` first: they're the fastest reliable read), the docs, the changelog, and any rename or acquisition page. Check whether an enterprise or white-label offer is actually open to sign up. Record each URL with today's date.
2. **Check `competitors.md`.** For every fact there that is older than 90 days, or that today's fetch contradicts, update it: the new fact, its source URL, today's date. Never leave a stale fact for the next page to copy.
3. **Map every dimension** the buyer decides on: product better, tied, worse, or unknown, with a source on both sides (product facts from the fact sources in `product.md`). Then:
   - **Only "better" reaches the page's comparison** (the ✓/× card, the table, the gap, the question sections).
   - **The honest exception:** pick the 2–3 "worse" items a buyer would otherwise miss for "Stay with <X> if you".
   - **The #1 gap:** the single difference that matters most to the buyer. It gets its own section.
   - Keep the rest in the research report as "left off because…", so nobody adds a tied or losing row later.
4. **Units and assumptions.** When the two bill in different units (per seat, per account, per invoice), pick a stated assumption at the buyer's size and compute both sides. Reproduce the competitor's own published example bills with your arithmetic before trusting it. If the site's code holds pricing logic, compute the product's side from it, never by hand.
5. **Proof.** Pick any `approved` experience-bank entry that backs a win (a customer who switched, a migration time, own data). A switch quote from a customer is the strongest proof the page can carry; only `approved` entries go on the site.
6. **What real people say.** Start with `user-questions.md`. Then run `last30days` on `<x> alternative`, `switching from <x>`, `<x> pricing`. For older threads, or if `last30days` isn't installed, use `exa-search` with the question phrased the way a person would post it and no domain filter (it returns forum threads and community posts in one pass); without it, web search on dev.to, Indie Hackers, Stack Overflow and GitHub Discussions. Don't rely on `site:reddit.com`: Reddit refuses most automated reads. If nothing turns up, say so and move on. These shape the angle and the FAQs; they don't go on the page as quotes unless the site's template has a place for them. Log new threads in `user-questions.md`.
7. **Save the research report** to `research/<slug>.md` in the profile:
   - the keyword table (keyword, volume, KD, CPC, intent, date) and the notes on the results pages and AI answers
   - the overlap verdict
   - the dimension map with sources on both sides, the wins, the exception, the #1 gap, and the "left off because…" list
   - the assumptions and the arithmetic, including the competitor's example bills reproduced
   - every source URL with the date checked, and the logo's source if one is used
   - the decisions (target query, title, H1, listed or not)
   - the OpenSEO credits spent

Updates start from this file.

## Step 5: Page plan (approval gate)

Read `references/page-structure.md` first, then present the plan in chat:

```
Competitor and slug: <name>, <URL from site.md's pattern>; listed on the hub: yes/no
Target query: with volume, KD and the date measured; other queries covered, and where
Already ranking? Overlap verdict: the Search Console result; sibling pages checked and % shared URLs
AI check: prompts asked, who each answer named, whether the product appeared
Angle, in one sentence: why the buyer in product.md should switch
Title (n chars with suffix) and meta description (n chars)
H1 and the hero line (≤ 30 words)
✓/× card: 4–6 parallel points, each with its source
Table rows: 4–8, product cell and competitor cell, a source per competitor cell
The <X> gap: the headline, the figures, the sources
Stay with <X> if you: 2–3 items, each sourced
Question sections: each H2 with its 40–60 word answer
Switching steps: what moves, what has to be redone, how long
FAQs (4–6): the question and a one-line answer
Assumptions stated on the page: each, and where it renders
Inbound links: the 2–4 pages I'll edit to link here
competitors.md: facts updated, with old and new values
OpenSEO credits spent: n (or "0, reused cache from <date>")
Facts I need from you: anything not in the fact sources
```

Wait for approval or edits. Don't draft before this. If the user gave the angle and the gap in the request, still show the plan; it's where wrong facts get caught.

## Step 6: Draft

1. **Create the page** the way `site.md` says: the scaffold command if there is one, otherwise copy the comparison page the row names (or the best existing one) and its wiring (route list, sitemap entry, Markdown mirror) by hand.
2. **Use the site's components.** Build every section from the template and the shared components (`site.md` → Design system). Never add one-off styling or a page-local look-alike. If a section needs something the library doesn't have, stop and ask; it belongs in the shared library, not in this page.
3. **Fill it in** following `references/page-structure.md`. Replace every `[placeholder]` and delete every guidance comment. Leave the page unpublished (a draft flag, a branch, or unlisted) until Step 9.
4. **Record the sources where the page keeps them:** the sources note on the page, and a header comment or field in the content file if the format has one (angle, target queries, the "left off because…" list, every source and date).
5. **Set the "Last updated" date** to today, in whatever field feeds the visible date, `WebPage.dateModified` and the sitemap.

## Step 7: Check and preview

1. **Run the site's check command** (`site.md` → Commands) on the page. Errors must be fixed. Warnings are an editorial checklist: fix them unless there's a reason not to, and say which you left and why. Then run `references/manual-checks.md` for anything the command doesn't cover (or all of it, if there's no command).
2. **De-AI the visible copy,** in this order, over the hero, answers, card points, boxes, steps and FAQs:
   1. `humanizer`: the rewrite pass. Apply its edits, except keep the bold lead-ins, bullets, tables and question headings. Those are format, not AI tells.
   2. `no-ai-slop`: the detect pass on the result. Fix everything it flags. If a fix would change a fact or a question heading, keep the fact and the question and rephrase around them.

   If either tool isn't installed, run `references/de-ai-checklist.md` for that pass and say so.
3. **Re-check after both passes:** every number and sourced fact is still exact, and every answer is still 40–60 words. Re-run the check command.
4. **No links to unpublished pages,** and none to a competitor's site. If the site has a build command, run it.
5. **Every source URL opens.** Run `curl -sIL -o /dev/null -w '%{http_code} %{url_effective}\n' <url>` on each one. Replace anything that isn't a 200 on the intended page.
6. **No duplicated copy.** Take 3–4 distinctive sentences (an answer, the gap, an FAQ) and `grep -rF` each across the site's content and page folders. Any hit outside this page gets rewritten.
7. **Preview.** Start the dev server from `site.md` and open the page at phone width (375px) and desktop. Screenshot the first screen at both. Confirm the H2s read as questions, the "Last updated" date shows, tables scroll inside their wrapper, and the JSON-LD holds a `FAQPage` whose count equals question sections plus FAQs. Open the Markdown mirror if the site has one.

## Step 8: Final review (approval gate)

Show the user:
- the preview screenshots (phone and desktop) and the local URL
- the check results, and the manual checks left with reasons
- confirmation that both de-AI passes ran, with a line on what each changed
- the sources list: every competitor fact with its URL and today's date, and the `competitors.md` changes
- the search line: target query with volume and KD, the AI check result, and the OpenSEO credits spent
- **Needs your call:** one batched list of every open item, each with a recommendation:
  - the "Stay with <X> if you" items and any limits FAQ, word for word
  - facts still unverified, and assumptions the numbers depend on
  - hub, nav and footer listing
  - the inbound link edits
  - stale or contradictory facts found on other pages of the site during research
  - any rule bent, and why

When `aeo-seo-weekly` runs this skill in a batch, it collects this list for the user instead of stopping here. A page whose open items would change what it says stays unpublished until the user answers.

Wait for explicit approval to publish.

## Step 9: Ship

On approval:

1. **Publish the page:** clear the draft flag or unlisted state, register it everywhere `site.md` → Where a new page gets registered lists for comparison pages (the hub, nav or footer only if it's listed), and make the approved inbound link edits. Set the competitor's **Our page** line in `competitors.md`.
2. **Run the check again.** Zero errors.
3. **Log it** under today's date in `aeo-seo-log.md` (create the date heading if it's missing, newest on top):
   `- [change] Published /<compare path>/<slug>, targeting "<target query>". Gap: <the #1 gap>.`
   `- [research] Re-checked <X>'s pricing and docs; updated competitors.md: <what changed>.`
   Add a `[decision]` line for any call the user made at the gates that future compare pages should follow (an unlisted competitor, a rule about prices), and copy standing decisions into the Decisions table.
4. **Update the banks:** the query bank statuses from Step 3 are saved, and `used in: <slug>` is on every experience-bank entry the page uses.
5. **Ship it the way `site.md` → Shipping says** (a push, a pull request, a CMS publish). Stage only what this skill touched: the page and its wiring, any logo, the research report and new search-results files, `competitors.md`, the log, the banks, and the pages edited for inbound links. Other changes in the working tree may be someone else's work in progress.
6. **After the deploy,** run the checks `site.md` lists under "After deploy", at minimum that the live URL loads (and its Markdown mirror, if the site has one).
7. **Report** what shipped, with the live URL. Suggest requesting indexing in Google Search Console's URL Inspection if the site has no IndexNow ping, or for faster Google pickup.

## Updating an existing comparison page

Update instead of writing a new page when:
- research shows the site already ranks at positions 5–20 for the target query, or a new page would share 30% or more of its top-10 results with this one
- a competitor fact on the page is older than 90 days, or has changed (a price, a plan, a rename, a feature shipped)
- the product changed in a way that adds or removes a win (a feature going live, a new price)
- it's the December 1 rollover and the title has a year in it (`aeo-seo-weekly` runs these in the first week of December)

How:
1. **Start from `research/<slug>.md`.** Re-run Step 3 for what has aged (the cache windows still apply) and Step 4 in full: **re-fetch every competitor source**, whatever its date.
2. **When the competitor closes a gap, remove the row or section.** Don't soften it into a tie. If it was the #1 gap, pick a new one with the user. When it opens a new gap, add it with its source.
3. **Keep the URL and the slug.** Set the "Last updated" date to today in every place that feeds it. Change the year in the title if it has one.
4. **Update `competitors.md`** with every fact that moved, and the research report with the new sources and dates.
5. **Diff old against new.** The page should be more accurate and more specific, not just longer. If it only grew, cut.
6. Show the diff and the reason for each change, and get a yes (the same gate as Step 8).
7. Run Step 7's checks, add `- [change] Updated /<compare path>/<slug>: <what changed>` to `aeo-seo-log.md`, and ship as in Step 9.

Don't touch a page just to bump the date. A "Last updated" date that moves without a change erodes trust.

## Quality check

Before showing the final review, confirm:
- The target query is marked `targeted: <slug>` in the query bank, and no other page targets it.
- Every product fact traces to a fact source in `product.md`, and every competitor fact to a URL fetched today, listed in the sources note.
- `competitors.md` has no fact for this competitor older than 90 days.
- The ✓/× card, table, gap and question sections hold only wins; "Stay with <X> if you" has 2–3 sourced items.
- Every question H2 ends in "?" and opens with a 40–60 word answer that names both products and holds a number.
- About 5 paragraphs, no fact restated across them, 600–1,200 words of visible copy.
- Title plus brand suffix is 60 characters or fewer; the description is 110–160 characters.
- No link to a competitor's site, and no link to an unpublished page.
- The visible "Last updated" date matches the schema and sitemap; the `FAQPage` holds every question section and FAQ word for word.
- Both de-AI passes ran, and the numbers were re-checked after them.
- The research report is saved, and every paid OpenSEO call is in the research log.

## Related skills

- `blog-post`: for listicles comparing several tools ("best <category> tools"), and the posts that link in to this page.
- `topic-plan`: decides which competitors get a page, and in what order.
- `feature-page` and `use-case-page`: the pages a comparison links out to for depth.
- `aeo-seo-weekly`: runs this skill in batches and flags compare pages whose facts have aged.
- `aeo-seo-technical-audit`: for site-wide gaps the page exposes (no FAQPage or WebPage schema, no sitemap date, no Markdown mirror).
- `aeo-seo-setup`: builds the site profile this skill reads.
