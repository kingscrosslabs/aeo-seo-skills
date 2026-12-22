---
name: feature-page
description: 'Writes or updates a feature page on the user''s site: one page for one integration ("<platform> API", "<tool> integration") or one capability of the product. Checks every claim against the code or docs, researches the query and what people ask, drafts the answer paragraphs, feature cards, how-it-works steps and FAQs in the site''s template, wires the page in, previews it, and ships it after approval. Also updates feature pages when the product changes. Use when the user says "feature page", "product page", "integration page", "capability page", "page for <feature>", "page for the <platform> API", or "update the <feature> page". Not for use-case pages (use use-case-page), comparison pages (use comparison-page) or blog posts (use blog-post).'
---

# Feature Page

Writes one feature page that tells a buyer exactly what the product does for one integration or one capability, and that AI engines can quote when someone asks whether the product does it. It works one page at a time and stops for approval twice: on the outline, and before shipping. It doesn't write pages about kinds of customers (that's `use-case-page`), competitor pages (that's `comparison-page`) or articles (that's `blog-post`).

**The rule behind everything below:** every claim on the page is backed by the code or the docs. A feature page is a promise a buyer tests on day one, and an AI engine repeats it to everyone who asks. A claim that isn't backed becomes a question for the user or a clearly marked `[placeholder]`, never copy.

**References in this skill:**
- `references/verifying-claims.md`: what counts as a claim, the claims ledger, and how to check a claim against code, docs and third-party docs. Read it before Step 3.
- `references/page-structure.md`: the two kinds of page, what each part of the page does, and the writing rules. Read it before Step 4.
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
- `site.md` → the Feature page row of "Where each page type lives", the list of every page, the Design system, the Commands, Shipping, and "What the site does automatically".
- The page in the row's "Copy this one" column, in full: its source file, its header comment or source notes, and every place it's registered.
- `product.md` → "Where the true facts live" (every source in it), "What makes it different", "Who it's for" and the Voice.
- `query-bank.md`, `experience-bank.md`, `user-questions.md`, and `research/` for this subject.

If `site.md` has no Feature page row, the site has no feature pages yet. Say so and stop: the page needs a template first. Offer to work it out with the user: the URL pattern for each kind (integration and capability), the source file and format, which parts the template renders (`references/page-structure.md`), and where a page gets registered (list of pages, navigation, sitemap). The first page then becomes the "Copy this one" page; add the row to `site.md`. Suggest `aeo-seo-technical-audit` for structured data and sitemap gaps.

## Step 2: Intake

Establish these. Ask only for what the request and the profile don't already make clear:

1. **Kind:** an **integration page** (the product working with one named platform or tool) or a **capability page** (one thing the product does, across platforms). See the table in `references/page-structure.md`.
2. **Subject:** which platform, tool or capability, by its official name.
3. **Target query:** the exact phrase people search or ask an AI engine. Integrations: "<platform> api", "<platform> integration", "<product> <platform>". Capabilities: "<capability> api", "<capability> software", "how to <capability> automatically".
4. **New page or update?** Check the site's list of pages. If a page for this subject exists, go to [Updating an existing feature page](#updating-an-existing-feature-page).
5. **Is it live?** Check the fact source for what's live vs. coming soon. If the subject is coming soon, in beta or behind a flag, stop and ask whether the page should exist yet. A page must never imply that something works when it doesn't. Check the Decisions table for a rule on unreleased integrations.

Check the target query in `query-bank.md`:
- If another page already targets it, stop and tell the user. An update to that page is usually the better move.
- Otherwise set it to `targeted: <slug>`, and mark the cluster queries the page will answer in its FAQs `answered-by: <slug>`. Add any query that isn't in the bank yet.

## Step 3: Research

No approval needed. Just do it, following `references/openseo-credits.md` for every paid call: cache first, batch, write back. Read `references/verifying-claims.md` first.

**A. What the product does here (the claims ledger)**

This is the ceiling for every sentence on the page, so it comes first.
- Go through each fact source `product.md` lists and collect everything the product does for this subject: actions, endpoints, supported formats and fields, limits, plan gating, status. Grep the code for the subject's name and identifiers, then read the definitions (the handler, the enum, the config constant, the status flag), not just the matches.
- Read the product's docs for the subject. Where docs and code disagree, the code wins, and the mismatch goes in "Needs your call".
- Write each fact as a row in the claims ledger, with its source (`path:line` or doc URL and section) and today's date. Anything you'd like to say but can't source is an `unbacked` row, which becomes a question in the outline.
- Note what the product does on other platforms but **not** on this one. Those are limits to state honestly, and cards to leave out.

**B. What doing it without the product costs**
- **Integration:** from the platform's **official** developer docs, fetched today: developer-app setup and review, auth and token lifetimes, rate limits, per-account-type differences, webhooks. Each fact is a `third-party` ledger row with its URL and date. These become the "why" cards.
- **Capability:** what building it or doing it by hand involves, from the fact sources, the docs and approved experience-bank entries.

**C. Search data**
- **Already ranking?** Run `get_search_console_performance` (free) for the target query and its close variants, with dimensions `['query','page']`. If one of the site's pages sits at positions 5–20 for it, update that page instead and tell the user.
- **Real numbers.** Get volume, KD and CPC for the target query and its family in one `get_keyword_metrics` call: `<subject> api`, `<subject> integration`, `<product> <subject>`, `<subject> pricing`, `how to <task> with <subject>`, plus question forms. Confirm the target query, or swap in a variant with more demand or lower difficulty.
- **Read the live results** (`get_serp_results`, depth 20, `finalUrls: true`) like an editor:
  - **Format:** product pages, official docs, or how-to articles? If the top results are all how-tos, a `blog-post` may win this query better than a feature page. Say so and let the user choose.
  - **AI Overview:** OpenSEO says only whether one shows, not its text. If one shows, the first answer sentence must be quotable on its own.
  - **People Also Ask:** OpenSEO says only whether the block shows, not its questions. Gather the questions from autocomplete question forms and AI answers instead (see `references/openseo-credits.md`). They're the first source for FAQs.
  - **Who ranks, and what they miss:** no limits stated, no code, vague coverage. Those gaps are the angle.
  - Use `exa-search` (or web search), or `explore_prompt` for a key prompt, to see what AI engines answer and cite, and whether they name the product.
- **Overlap with the site's own pages.** Sibling feature pages (the capability page that lists this platform, the integration pages under this capability) and blog posts on the subject: fetch their queries' results in the same batch and compare the top-10 URL sets.
  - **Under ~30% shared URLs:** build both. The new page doesn't use the sibling's query in its title or H1, and the two link to each other.
  - **30% or more:** don't build. Update the existing page and tell the user.

**D. What people ask**
- Start with `user-questions.md`, then run `last30days` on the subject ("<subject> api", "<subject> integration", "how do you <task> on <platform>"). For anything older, or if `last30days` isn't installed, use `exa-search` with the question phrased the way a person would post it and no domain filter (it returns forum threads and community posts in one pass); without it, web search on dev.to, Indie Hackers, Stack Overflow and GitHub Discussions. Don't rely on `site:reddit.com`: Reddit refuses most automated reads. If nothing turns up, say so and move on.
- Collect 5–8 questions people actually ask, worded their way, with links. Prefer the ones that probe limits and setup ("does it support…", "do I need app review…", "how long does…"). They become FAQs. Log new threads in `user-questions.md`.
- A quote goes on the page only if the template has a slot for one, and then only verbatim with a working link.

**E. Experience.** Read the subject's section of `experience-bank.md` and pick the `approved` entries that fit (a setup story, a usage stat). If there are none, note what a good entry would be, as a question in the outline.

**F. Save the research report** to `research/<slug>.md` in the profile:
- the claims ledger (every row, with sources, dates and statuses)
- the keyword table (keyword, volume, KD, CPC, intent, date), the notes on the results page, and the overlap verdict
- the questions, with links
- the decisions (kind, target query, title)
- the OpenSEO credits spent

Updates start from this file.

## Step 4: Outline (approval gate)

Read `references/page-structure.md`, then present the outline in chat, mapped onto the template's parts:

```
Kind and subject:
Title: ≤ 60 characters minus the brand suffix's length (site.md), target query near the front, no year
H1:
Description: 110–160 characters
Target query: with volume, KD and the date measured
Already ranking? Overlap verdict: the Search Console result; sibling pages checked and % shared URLs
Answer paragraph(s): drafted in full
"Why" cards: one line each, with the ledger source
Feature cards: one line each, with the ledger source
How it works: the steps; the code sample's source, if any
Limits: what the product doesn't do here, from the ledger
FAQs (3–6): the questions
Internal links: 2+ live pages; Inbound links: the 2–3 pages I'll edit to link here
Where it gets registered: list of pages, navigation, sitemap, mirror (from site.md or the template's footprint)
First-hand: the experience-bank entries I'll use (or "none yet", plus the question I'd ask)
OpenSEO credits spent: n (or "0, reused cache from <date>")
Claims I need you to confirm: every unbacked claim, as a yes/no question
```

Wait for approval or edits. Confirmed claims go in the ledger as `confirmed`, with the date. Claims the user doesn't confirm stay out. Don't draft before this.

## Step 5: Draft

1. **Create the page** by copying the "Copy this one" page (or the scaffold command in `site.md` → Commands, if there is one) to the new page's source path. Keep its structure; replace its content.
2. **Slug:** from the URL pattern in `site.md`, the subject in kebab-case, the way searchers write it. No year.
3. **Fill each part** following `references/page-structure.md`. Every sentence that makes a claim maps to a ledger row. If a sentence needs a fact that isn't a row, leave a `[placeholder]` and add the question to "Needs your call"; never fill the gap from memory or from another marketing page.
4. **Write the source notes** in the template's header comment or notes field, if it has one: each claim's source in short form, and each user confirmation with its date.
5. **Use the site's components.** Build the page only from the template and the site's shared components (`site.md` → Design system). If the page needs something the components can't express, stop and ask; it belongs in the shared components, not in the page.
6. **Wire it in.** Register the page everywhere the site needs it, following `site.md` → Where a new page gets registered. If that's empty, find them from the template page's footprint: search the repo for the template page's slug or route (`grep -rn '<template-slug>' <app folder>`). Every file that names it (the list of pages, the navigation, the footer, the sitemap, a Markdown mirror registry, structured data) needs an entry for the new page too. Don't hand-edit anything `site.md` lists under "What the site does automatically". Offer to add the list of places to `site.md`.
7. **Inbound links.** Edit the 2–3 pages from the outline to link here: the capability page that lists this platform, the integration pages under this capability, a related blog post or the docs.
8. Leave the page unpublished (a draft flag, or uncommitted on a branch) until Step 8.

## Step 6: Check and preview

1. **Run the site's check command** (`site.md` → Commands): the page check, plus the build, type checker, linter and tests if the site has them. Errors must be fixed. Warnings are an editorial checklist: fix them unless there's a reason not to, and say which you left and why. If the site has no check command, run `references/manual-checks.md` instead.
2. **Re-check the claims.** Read the page top to bottom and match every claim to a `backed` or `confirmed` ledger row. Re-open the source of any row you aren't sure still says the same thing. Any claim without a row comes out or becomes a `[placeholder]`.
3. **De-AI the copy**, in this order, over the answer paragraphs, cards, steps and FAQ answers:
   1. `humanizer`: the rewrite pass. Apply its edits, but keep every fact, number and official name exactly as sourced.
   2. `no-ai-slop`: the detect pass on the humanized text. Fix everything it flags. If a fix would change a claim, keep the claim and rephrase around it.

   If either tool isn't installed, run `references/de-ai-checklist.md` for that pass and say so.
4. **Re-run the check** after both passes, and re-check any claim a rewrite touched.
5. **No links to unpublished pages.** A link to a draft can break the production build. Run the build if the site has one.
6. **Every external link opens.** Run `curl -sIL -o /dev/null -w '%{http_code} %{url_effective}\n' <url>` on each external URL. Drop or replace anything that isn't a 200 on the intended page.
7. **No duplicated copy.** Take 3–4 distinctive sentences (an answer paragraph, a card, an FAQ answer) and `grep -rF` each across the site's content and page folders. Any hit outside this page gets rewritten. Check sibling pages for the same sentences with only the subject name swapped.
8. **Preview.** Start the dev server from `site.md` and open the page. Check: it renders with no console errors; the code sample renders; the navigation and footer link to it if the template's pages appear there; its Markdown mirror loads if the site has mirrors; light and dark mode if the site has both. View the source and confirm the structured data is there and the FAQ schema matches the visible FAQs. Screenshot the top of the page.

## Step 7: Final review (approval gate)

Show the user:
- the preview screenshot and the local URL
- the check result
- the claims ledger: each claim on the page with its source, and which ones the user confirmed
- confirmation that both de-AI passes ran, with a line on what each changed
- the search line: target query with volume and KD, the overlap verdict, and the OpenSEO credits spent
- **Needs your call:** one batched list of every open item, each with a recommendation:
  - every `[placeholder]` left, and the question behind it
  - mismatches between code and docs found during research
  - wrong or stale claims found on other pages of the site (often the capability page that lists this platform)
  - any rule bent, and why

When `aeo-seo-weekly` runs this skill in a batch, it collects this list for the user instead of stopping here. A page with an open placeholder or an unconfirmed claim stays unpublished until the user answers.

Wait for explicit approval to ship.

## Step 8: Ship

On approval:

1. **Publish the page:** clear any draft flag, and set its last-modified date if the site tracks one.
2. **Run the check again.** Zero errors.
3. **Log it** under today's date in `aeo-seo-log.md` (create the date heading if it's missing, newest on top):
   `- [change] Published /<path>, targeting "<target query>". <n> claims, all sourced in research/<slug>.md.`
   Add a `[decision]` line for any call the user made at the gates that future pages should follow, and copy standing decisions into the Decisions table.
4. **Update the banks:** add `<slug>` to the `used in:` list of every experience-bank entry the page uses, and make sure the query bank statuses from Step 2 are saved.
5. **Ship it the way `site.md` → Shipping says** (a branch and pull request, a push, a CMS publish). Stage only what this skill touched: the page, the files it was registered in, the pages edited for inbound links, its research report and new search-results files, the log and the banks. Other changes in the working tree may be someone else's work in progress.
6. **After the deploy,** run the checks `site.md` lists under "After deploy", at minimum that the live URL (and its Markdown mirror, if any) loads.
7. **Report** what shipped, with the live URL (or the pull request link). Suggest requesting indexing in Google Search Console's URL Inspection if the site has no IndexNow ping, or for faster Google pickup.

## Updating an existing feature page

Update instead of writing a new page when:
- **the feature changed in code:** a capability, format, field or limit was added or removed, the subject's status changed (beta to live, live to deprecated), or plan gating or pricing changed
- research shows the site already ranks at positions 5–20 for the target query, or a new subject shares 30% or more of its top-10 results with this page
- a claim on the page no longer matches its source (found by the drift check below, or reported)
- the page has a year in its title and it's the December 1 rollover (rare; feature page titles shouldn't carry a year, so remove it instead)

How:
1. **Start from `research/<slug>.md`.** If there's no report (the page predates this skill), build the claims ledger from the live page first: every claim it makes, checked against the fact sources.
2. **Run the drift check.** Re-run every ledger row against its source: re-open each `path:line` or doc URL, then grep the fact sources for anything new about the subject. Re-fetch third-party facts from the platform's official docs. Mark each row unchanged, changed, or gone.
3. **Find the other pages that state the same facts.** When an integration is added or removed, every capability page that lists platforms by name is now wrong, and so are integration pages that list capabilities. Grep the site's pages for the subject's name and fix them in the same change, or list them in "Needs your call".
4. **Refresh the research** that has aged: search data (the cache windows still apply), questions, experience-bank entries.
5. **Keep the URL.** Set the last-modified or updated date to today if the site tracks one. If the feature was removed, don't delete the page silently: ask the user whether to redirect it to the closest live page or keep it with an honest note, and log the choice.
6. **Diff old against new.** The page should be more accurate and more specific, not just longer.
7. Show the diff and the reason for each change, and get a yes (the same gate as Step 7).
8. Run Step 6's checks, add `- [change] Updated /<path>: <what changed>` to `aeo-seo-log.md`, update the research report and ledger, and ship as in Step 8.

Don't touch a page just to bump its date.

## Quality check

Before showing the final review, confirm:
- Every claim on the page is a `backed` or `confirmed` row in the claims ledger, with its source and date. No `unbacked` claim is in the copy.
- The subject is live according to the fact sources, or the page says exactly what its status is.
- Third-party facts come from the platform's official docs, fetched today.
- The target query is marked `targeted: <slug>` in the query bank, and no other page targets it.
- The first sentence under the H1 answers the target query and names the product and the subject.
- Title plus brand suffix is 60 characters or fewer with no year; the description is 110–160 characters.
- The page is registered everywhere the template page is, and nothing automatic was hand-edited.
- No link to a competitor's site, and no link to an unpublished page.
- At least 2 internal links out, and 2–3 existing pages edited to link in.
- Sibling pages that list this subject by name are correct, or flagged.
- Both de-AI passes ran, and no fact changed in them.
- The research report is saved with the full ledger, and every paid OpenSEO call is in the research log.

## Related skills

- `use-case-page`: for pages about a kind of customer and the job they hire the product for.
- `comparison-page`: for "<product> vs <competitor>" and "<competitor> alternative" pages.
- `blog-post`: for how-tos and explainers on the subject, which link to this page. Use it instead when the results page rewards articles.
- `topic-plan`: decides which pages to build and in what order.
- `aeo-seo-weekly`: runs this skill in batches and decides which pages need an update.
- `aeo-seo-technical-audit`: for site-wide gaps the page exposes (no structured data, no sitemap entry, no Markdown mirror).
- `aeo-seo-setup`: builds the site profile this skill reads.
