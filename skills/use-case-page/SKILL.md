---
name: use-case-page
description: 'Writes or updates a use-case page on the user''s site: one page per kind of customer that buys the product, in that buyer''s own words. Grounds every problem on the page in real customer evidence (calls, tickets, interviews, sales notes, forum threads), checks the buyer against who the product is for, plans the headline, problems, capabilities, workflow and FAQs for approval, drafts and wires in the page, previews it, and ships it after a second approval. Also updates existing use-case pages. Use when the user says "use case page", "use-case page", "page for <kind of company>", "vertical page", "industry page", "page for <buyer>", or "update the <buyer> page". Not for feature pages (use feature-page) or comparison pages (use comparison-page).'
---

# Use-Case Page

Writes one use-case page: a page for one kind of customer that says, in their own words, what the product fixes for a company like theirs. It works one page at a time and stops for approval twice: on the page plan, and before shipping. It doesn't write pages about one capability or integration (that's `feature-page`) or against one competitor (that's `comparison-page`).

**The idea behind every rule below:** every problem on the page comes from real customer evidence, never from a guess about the market. Calls, tickets, interviews, sales notes and public threads tell you which buyers exist, what hurts them, and the words they use for it. The product's fact sources tell you what it can honestly offer them. A use-case page written from a market guess reads like every other one, and buyers can tell.

**References in this skill:**
- `references/evidence.md`: what counts as evidence, where to find it, how to record it, and the privacy and permission rules. Follow it in Step 3.
- `references/page-structure.md`: the parts of a use-case page, what each one does, the writing rules, structured data, and a labeled example. Read it before Step 4.
- `references/openseo-credits.md`: which OpenSEO calls cost credits, the cache, and the budget rules. Follow it for every paid call.
- `references/manual-checks.md`: the checks to run by hand when the site has no check command.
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
- `product.md` → "Who it's for", "Who it isn't for", "Where the true facts live" and "Proof you can cite". The first two decide whether the page gets built at all.
- `site.md` → the Use-case page row of "Where each page type lives", "List of every page", the Commands, Shipping, Design system and "What the site does automatically".
- The best existing use-case page (the row's "Copy this one"), and any README or template `site.md` points to for it. They set the fields, the components and every place a new page gets wired in.
- The profile `README.md` rows that point at customer evidence (calls, tickets, CRM notes, interviews), if any.
- `experience-bank.md`, `user-questions.md`, `query-bank.md`, and `research/` for this buyer.

If `site.md` has no Use-case page row, the site has no use-case pages yet. Say so and stop: the page needs a home first. Offer to work out the URL pattern, the source file format, the template and where use cases are listed (a hub page, the nav) with the user, using `references/page-structure.md` as the starting point, then add the row to `site.md`.

## Step 2: Intake

Establish these. Ask only for what the request and the profile don't already make clear:

1. **The buyer:** the kind of company and the role that buys, in the words they'd use for themselves ("property managers", not "real-estate vertical"). If the evidence later shows they call themselves something else, the evidence wins.
2. **New page or update?** Check the site's list of pages for an existing use-case page for this buyer or a close one. If there is one, go to [Updating an existing use-case page](#updating-an-existing-use-case-page).
3. **Fit check.** Compare the buyer with `product.md`:
   - In "Who it isn't for": stop and say so. The page would attract customers the product doesn't serve. Changing that is a `product.md` decision for the user, not something this skill works around.
   - Not clearly in "Who it's for" (an adjacent or new segment): say so and ask whether to go on. Recommend updating "Who it's for" first if the user says yes.
   - Clearly in "Who it's for": go on.
4. **Target query:** the phrase this buyer types or asks an AI engine, usually "<what the product is> for <buyer>" or "<task> for <buyer>". Treat it as a hypothesis until Step 3.

Check the target query in `query-bank.md`:
- If another page already targets it, stop and tell the user. An update to that page is usually the better move.
- Otherwise note it. The status is set after research confirms the query (Step 3D).

## Step 3: Evidence

No approval needed. Follow `references/evidence.md`. Customer evidence comes first, because a buyer with no evidence gets no page, and that's cheaper to learn before spending credits.

**A. Customer evidence** (private sources)
- Open every source the profile points to and pull each call, interview, ticket, CRM note or onboarding answer that fits this buyer. The sources are listed in `product.md` → Where customer evidence lives. If that section is empty, ask the user where customer evidence lives and offer to add it there.
- Record one anonymized row per source in the format `references/evidence.md` gives: what they tried, the pain in their own words, the capabilities they asked about, and how strong it was.
- Count independent sources. Fewer than about 3, or none rated `strong`, means the page is thin. Keep going, but the plan says so and building it is the user's call.

**B. What real people say in public**
- Start with `user-questions.md`, then run `last30days` with the buyer and their pain in several phrasings ("<task> for <buyer>", "how do <buyer> handle <task>", "<buyer> software"). For older threads, or if `last30days` isn't installed, use `exa-search` with the question phrased the way a person would post it and no domain filter (it returns forum threads and community posts in one pass); without it, web search on dev.to, Indie Hackers, Stack Overflow and GitHub Discussions. Don't rely on `site:reddit.com`: Reddit refuses most automated reads. If nothing turns up, say so and move on.
- Public threads and reviews from this buyer count as evidence and can be quoted with a working link to the exact post, words matching exactly.
- Log new threads in `user-questions.md` in its format.

**C. Search data** (follow `references/openseo-credits.md`: cache first, batch, write back)
- **Already ranking?** Run `get_search_console_performance` (free) for the target query and variants, with dimensions `['query','page']`. If a page on the site sits at positions 5–20 for it, update that page instead and tell the user.
- **Real numbers.** One `get_keyword_metrics` call for the target query and the buyer's variants: the buyer's other names, "<task> for <buyer>", "<buyer> software", "best <category> for <buyer>", and question forms from the evidence. Use-case queries are often small. Compare within the set and pick the phrasing buyers use most, not the biggest number in the abstract.
- **Read the live results** (`get_serp_results`, depth 20, `finalUrls: true`): what ranks (vendor use-case pages, listicles, forum threads), what they say about this buyer, and whether an AI Overview or People Also Ask appears. OpenSEO doesn't return their text: gather the buyer's questions from autocomplete question forms and AI answers instead (see `references/openseo-credits.md`). Gaps are the angle: generic pages with no real buyer problems, no workflow, no answers to what the buyer asks.
- Use `exa-search` (or web search) to see what AI engines cite for the query, and whether any answer names the product.
- **Overlap with the site's own pages.** Feature pages and other use-case pages can compete with this one. Fetch the closest sibling's query in the same batch and compare top-10 URL sets: under ~30% shared, build both and link them to each other; 30% or more, don't build, update the existing page and tell the user.

**D. Facts, query status and the report**
- **Capabilities.** For each capability the evidence asks about, find it in the fact sources `product.md` lists and confirm it's live. Note anything the buyer needs that the product doesn't do: it goes to the user, not onto the page.
- **Proof.** Pick `approved` experience-bank entries about this buyer and anything in "Proof you can cite" that fits. If there's none, note what a good entry would be.
- **Competitor facts,** if the page mentions an alternative, cite a source fetched today. Check `competitors.md` first.
- **Query bank.** Set the confirmed target query to `targeted: <slug>`. Mark the buyer variants and questions the page will answer `answered-by: <slug>`. Add any query that isn't there yet.
- **Save the research report** to `research/<slug>.md`: the anonymized evidence table and count, the public quote shortlist with links, the keyword table, the results-page notes and overlap verdict, the capability facts with sources, the decisions (buyer name, target query, slug), and the OpenSEO credits spent. No names or identifying details from private evidence (see `references/evidence.md`). Updates start from this file.

## Step 4: Page plan (approval gate)

Read `references/page-structure.md`, then present the plan in chat:

```
Buyer: who, in their words · Fit: where they sit in product.md "Who it's for"
Evidence: n independent sources (n strong), one anonymized line each: type, date, pain in their words
  Thin? say so, and recommend build / wait for more evidence
Target query: with volume, KD and date · Already ranking? Overlap verdict
Title (≤ 60 with brand suffix) · Description (110–160) · Slug
Headline and subhead
Short answer (30–75 words): names the product and the buyer
Problems (3, in evidence order): one line each, with the evidence IDs behind it
Capabilities (3–4): each mapped to a problem, each with its fact source
Workflow (3 steps)
Proof: experience-bank entries, approved or anonymized quotes, or "none"
FAQs (3–6): where each question came from
Related links: feature, comparison and pricing pages (live only)
Hub entry: the one-line summary and its place in the list
Wiring: every file or place the page gets added to, copied from the best existing page
OpenSEO credits spent: n (or "0, reused cache from <date>")
Gaps: what this buyer needs that the product doesn't do
Facts I need from you: anything not in the fact sources
```

Wait for approval or edits. Don't draft before this.

## Step 5: Draft

1. **Create the page** with the site's scaffold command if it has one for use-case pages (`site.md` → Commands). Otherwise copy the best existing use-case page (`site.md` → "Copy this one") to the new slug.
2. **Fill it in** from the approved plan, following the writing rules in `references/page-structure.md`. Replace every `[placeholder]` and delete every guidance comment.
3. **Add the sourcing note** at the top of the source file: each product claim and its fact source, each public quote and its URL, each fact the user confirmed and the date. Never private evidence.
4. **Wire it in everywhere the best existing page is wired.** Use `site.md` → Where a new page gets registered. If it's empty, search the repo for that page's slug to find each place, and offer to save the list there afterwards: the site's list of pages, the use-case hub or list, the nav or footer, the Markdown mirror, any test that lists pages. Add the new page to each, in the same form. If the site has a hub entry order, follow it.
5. **Use the site's components.** Build only from the shared components in `site.md` → Design system. If the page needs something the library doesn't have, stop and ask; it belongs in the shared library, not inside this page.
6. **Inbound links:** edit 2–3 related pages (the feature pages for the capabilities named, a related post) to link here in a sentence where this page answers the reader's next question.

Leave the page unpublished (a draft flag, a branch, unpublished in the CMS) until Step 8.

## Step 6: Check and preview

1. **Run the site's check command** (`site.md` → Commands) and any tests that cover use-case pages. Errors must be fixed. Warnings are an editorial checklist: fix them unless there's a reason not to, and say which you left and why. If there's no check command, run `references/manual-checks.md`.
2. **De-AI the text**, in this order, over every line of copy, the short answer and the FAQ answers:
   1. `humanizer`: the rewrite pass. Keep the buyer's vocabulary from the evidence; it's the point of the page, not an AI tell.
   2. `no-ai-slop`: the detect pass on the result. Fix everything it flags. If a fix would change a fact or the buyer's wording, keep them and rephrase around them.

   If either tool isn't installed, run `references/de-ai-checklist.md` for that pass and say so.
3. **Re-run the check** after both passes.
4. **Trace every claim.** Each capability and product fact maps to a fact source; each quote is an approved entry or a public quote whose link opens and matches word for word. Run `curl -sIL -o /dev/null -w '%{http_code} %{url_effective}\n' <url>` on each external link; open Reddit and X in the browser if curl is blocked.
5. **No private evidence leaked.** Re-read the page and the research report for names, company details, deal values or verbatim lines from calls and tickets that weren't approved.
6. **No links to unpublished pages,** and no link to a competitor's site. If the site has a build command, run it.
7. **No duplicated copy.** `grep -rF` 3–4 distinctive lines (a problem line, an FAQ answer) across the site's pages, other use-case pages above all. Any hit outside an approved shared FAQ gets rewritten.
8. **Preview.** Start the dev server from `site.md`, open the page, its Markdown mirror if the site has one, and every place it's wired in (the hub, the nav). Check a phone-width viewport and, if the site has one, dark mode. Screenshot the top of the page.

## Step 7: Final review (approval gate)

Show the user:
- the preview screenshot and the local URL
- the check result, and every place the page is wired in
- confirmation that both de-AI passes ran, with a line on what each changed
- the evidence line: how many sources, how many strong, and which problem each supports
- the search line: target query with volume and KD, and the OpenSEO credits spent
- **Needs your call:** one batched list, each item with a recommendation:
  - quotes waiting for approval (anonymized or attributed)
  - a thin evidence base, if it is one
  - gaps between what this buyer needs and what the product does
  - facts still unverified
  - stale or contradictory facts found on other pages of the site
  - any rule bent, and why

When `aeo-seo-weekly` runs this skill in a batch, it collects this list for the user instead of stopping here. A page whose open items would change what it says stays unpublished until the user answers.

Wait for explicit approval to ship.

## Step 8: Ship

On approval:

1. **Publish the page** the way the site's format does it (clear the draft flag, set the published or last-modified date to today).
2. **Run the check again.** Zero errors.
3. **Log it** under today's date in `aeo-seo-log.md` (create the date heading if it's missing, newest on top):
   `- [change] Published /<use-case path>/<slug> for <buyer>, targeting "<target query>". Evidence: <n> sources.`
   Add a `[decision]` line for any call the user made at the gates that future use-case pages should follow, and copy standing decisions into the Decisions table.
4. **Update the banks:** add `<slug>` to the `used in:` list of every experience-bank entry the page uses, and make sure the query bank statuses from Step 3D are saved.
5. **Ship it the way `site.md` → Shipping says** (a push, a pull request, a CMS publish). Stage only what this skill touched: the page, every file it was wired into, the pages edited for inbound links, the research report and new search-results files, the log and the banks. Other changes in the working tree may be someone else's work in progress.
6. **After the deploy,** run the checks `site.md` lists under "After deploy", at minimum that the live URL and its hub listing load.
7. **Report** what shipped, with the live URL. Suggest requesting indexing in Google Search Console's URL Inspection if the site has no IndexNow ping.

## Updating an existing use-case page

Update instead of writing a new page when:
- new evidence changes the picture: a new pain that outranks one on the page, a capability now live that buyers asked for, or a capability retired
- a fact the page states has changed (a feature, a limit, a price if the page states one)
- research shows the site already ranks at positions 5–20 for the target query, or a new buyer page would share 30% or more of its top-10 results with this one
- the buyer's own name for themselves has shifted in the evidence
- the title carries a year and it's the December 1 rollover (use-case titles rarely should)

How:
1. **Start from `research/<slug>.md`.** Pull the evidence added since the report's date and add it to the table. Re-run the parts of Step 3 that have aged: search data (the cache windows still apply), capability facts, public quotes.
2. **Re-rank the problems** against the full evidence table. Change the order or the wording only where the evidence moved.
3. **Re-check every quote's permission** in `experience-bank.md`. A quote whose approval was withdrawn comes off the page.
4. **Keep the URL.** Set the updated or last-modified date to today.
5. **Diff old against new.** The page should be more accurate to the buyer, not just longer. If it only grew, cut.
6. Show the diff and the reason for each change, and get a yes (the same gate as Step 7).
7. Run Step 6's checks, add `- [change] Updated /<use-case path>/<slug>: <what changed>` to `aeo-seo-log.md`, update the research report, and ship as in Step 8.

Don't touch a page just to bump the date.

## Quality check

Before showing the final review, confirm:
- The buyer is in `product.md` → "Who it's for" and not in "Who it isn't for".
- Every problem on the page traces to evidence rows in the research report, in the buyer's words, and the evidence count is stated.
- Every capability maps to a problem, traces to a fact source in `product.md`, and is live.
- No private evidence appears on the page without approval; no customer name, logo or count without an approved source.
- Every public quote opens at its link and matches word for word.
- The short answer is 30–75 words, stands alone, and names the product and the buyer.
- Title plus brand suffix is 60 characters or fewer; the description is 110–160 characters.
- No link to a competitor's site, and no link to an unpublished page.
- The page is wired into every place the best existing use-case page is, and 2–3 existing pages link in.
- The target query is marked `targeted: <slug>` in the query bank, and no other page targets it.
- Both de-AI passes ran.
- The research report is saved and anonymized, and every paid OpenSEO call is in the research log.

## Related skills

- `feature-page`: for a page about one capability or integration. Use-case pages link to these for each capability they name.
- `comparison-page`: for "<product> vs <competitor>" pages. Link them when this buyer weighs a named alternative.
- `blog-post`: for how-tos and explainers aimed at this buyer, which can link up to this page.
- `topic-plan`: decides which pages to build and in what order, including which buyers get a use-case page.
- `aeo-seo-weekly`: runs page skills in batches and flags pages that need an update.
- `aeo-seo-technical-audit`: for site-wide gaps the page exposes (no structured data, no Markdown mirror, no hub).
- `aeo-seo-setup`: builds the site profile this skill reads.
