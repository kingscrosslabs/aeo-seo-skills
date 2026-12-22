---
name: topic-plan
description: 'Proposes the next cluster of 8–12 pages for the user''s site from real search data: what to write or update, the target query for each, which page skill builds it, which existing page it supports, and the order to ship them. Pulls Search Console and keyword data from OpenSEO in one batch, checks the query bank and user questions so nothing is planned twice, scores every candidate, and records the approved plan in the query bank and the log. Writes nothing on the site. Use when the user says "what should we write about", "what should we blog about", "plan topics", "topic cluster", "content plan for SEO", "keyword plan", or "what pages should we build". Not for writing the pages (use blog-post and the other page skills).'
---

# Topic Plan

Turns search data, the query bank and real user questions into a short, ordered plan of pages that link into each other. It stops for approval once, on the plan. It writes nothing on the site: each approved row goes into the query bank and the log, named with the page skill that builds it (`blog-post`, `comparison-page`, `feature-page` or `use-case-page`). It doesn't write the pages, and it doesn't run the weekly routine (that's `aeo-seo-weekly`, which can call this skill).

**The idea behind every rule below:** a plan is a set of bets. Search data says which bets people will see, the site's own pages say where a new page can send readers, and the product says which readers are worth having. A topic the site can't say anything new about, or that brings readers it can't serve, isn't worth a page however big its volume.

**References in this skill:**
- `references/openseo-credits.md`: which OpenSEO calls are free, which cost credits, the cache, and the budget rules. Follow it for every paid call.
- `references/scoring-and-routing.md`: the score, which page skill builds which kind of query, the plan mix and the ship order. Read it before Step 4.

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
- `site.md` → Primary goal (it sets the Intent score), "Where each page type lives", the List of every page, and Search data (the OpenSEO project, the Search Console property and the credit budget).
- `product.md` → Who it's for, Who it isn't for, and What makes it different. They set the Fit score.
- The whole Decisions table: exclusions, cluster order, a scoring model or plan mix of the site's own, and whether AI answer engines come first.
- `query-bank.md` and `user-questions.md`, in full.
- `experience-bank.md`, for which topics have `approved` entries (the first tie-breaker), and `competitors.md`, for "<competitor> alternative" candidates.

## Step 2: Map what exists

Build the picture of the site before looking for anything new. No paid calls here, and no writes.

1. **Pillars.** From `site.md` → List of every page, list the product, feature, comparison, use-case and pricing pages, and the homepage. Each one is a pillar that new pages can link into. Note which page types `site.md` has no row for yet.
2. **Pages already targeting a query.** Every `targeted: <slug>` row in `query-bank.md`, plus the posts in the blog folder `site.md` points to. For a live page with no row in the bank, name its main query: the query its title and H1 answer, preferring one the page already gets Search Console impressions for. Show it on the plan's Pillars line; Step 6 writes it to the bank (`targeted: /` for the homepage, `targeted: <slug>` for other pages).
3. **Pages planned but not live.** A `targeted: <slug>` row whose page isn't in the list of pages yet is a planned page from an earlier plan. Don't plan it again. If the planned queue already holds 8 or more pages, tell the user and ask whether to plan more or to build what's planned first.
4. **What the last plan decided.** The most recent topic plan in the log, and any cluster order in the Decisions table.
5. **Scope.** Settle with the user, only if the request doesn't already: the whole site, or one pillar or cluster. Default to the pillar with the most Search Console impressions and the fewest pages linking into it, and say so. If the site has fewer than 3 pillars, or under about 100 impressions in the last 28 days, the scope is the whole site.

## Step 3: Find candidates

Cast wide, cheapest sources first. Aim for 20–30 candidates before the modifier family, so the shortlist has something to choose from.

**A. The site's own search data** (free, per `references/openseo-credits.md`)
- `get_search_console_performance`, last 28 days, dimensions `['query','page']`. Normalize page URLs first (`http`/`https`, `www`, trailing slash), or one page looks like two.
  - A query with impressions that isn't in the bank: add it with source `search-console`.
  - A page at positions 5–20, with 50 or more impressions, for a query it doesn't cover in an H2 or FAQ: an **update** candidate, not a new page. Below 50 impressions the average position is noise.
  - A query whose impressions are spread across two or more of the site's pages: a sign they compete. Note it for the overlap check.
- `get_suggested_keywords`: seeds near the top 3 or page 1. Keep them for Step 3D.
- `get_search_opportunities`: pages worth improving, more update candidates. If it returns `ga4_not_connected`, skip it and say so.

**B. The banks**
- `query-bank.md`: every `open` row in scope, `hypothesis` rows included.
- `user-questions.md`: when 3 or more `open` questions cluster around something no page answers, that's a candidate. Use the askers' wording for the query. A question a live page only half answers is an FAQ for that page: note it as an update, not a new page.

**C. What real people ask, and what AI engines answer**
- **Threads** (recommended: `exa-search`). Search around the problems `product.md` → Who it's for describes, in several phrasings: the problem itself, `how do you <task>`, `alternative to <x>`, `<category> pricing`. Phrase each search as the question a person would post, with no domain filter and a start date about 6 months back. Exa returns forum threads, community posts and articles in one pass.
- **Fallbacks, in order:** `last30days`; the agent's web search on dev.to, Indie Hackers, Stack Overflow and GitHub Discussions; the "discussions and forums" results in `get_serp_results`. Reddit often refuses automated reads: `last30days` gets a 403 without its own key, and some web-search tools refuse the domain. Say which source ran.
- **Log each useful thread** in `user-questions.md` in its format, mapped to a query in the bank. The format needs a working URL: if you only saw a thread's title (for example in search results), don't log it. If no threads turn up, log none and say so in the plan.
- **AI answers.** Ask the 3–5 main questions of this scope the way a buyer would ask an assistant. Use `explore_prompt` (ChatGPT by default; it costs credits per uncached model, so say so first). If the project already tracks AI prompts, price a one-off `run_ai_visibility_check` with `estimate_ai_visibility_cost` first and ask, because it's charged in dollars. Without either, use an `exa-search` answer as a stand-in and say it's a stand-in. For each answer, note whether it names the site, which competitors it names, and what kind of pages it cites. A question AI engines answer without the site, or badly, is a candidate with source `ai-prompt`.
- **Competitors.** A competitor that AI answers or results pages keep naming, and that `competitors.md` doesn't list, is a candidate for "<competitor> alternative". List the new names under Needs your call; they go into `competitors.md` only when a page needs their facts.

**D. Expand the stems**
- **Autocomplete (free).** For each new stem, check what Google suggests: `curl -sG 'https://suggestqueries.google.com/complete/search' --data-urlencode 'client=firefox' --data-urlencode 'q=<stem>'`. Autocomplete wording beats your wording. Rephrase or drop stems Google never suggests. Question forms (`how <stem>`, `why <stem>`, `can <stem>`) also stand in for People Also Ask, which OpenSEO doesn't return.
- **The modifier family.** `best <topic>`, `<topic> free`, `<topic> pricing`, `<topic> api`, `<topic> alternatives`, `<a> vs <b>`, and question forms (`how to…`, `is…free`, `do I need…`). Add the ones autocomplete confirms for the strongest stems now, so Step 3E logs them.
- **`research_keywords` (paid).** Only when A–C and autocomplete give too few candidates. Up to 5 seeds in one call, from `get_suggested_keywords` and the pillars.
- **Competitor domains (paid, optional).** `get_domain_keyword_suggestions` or `get_ranked_keywords` on a competitor from `competitors.md`, only when the bank is thin or the user asks. Say the cost first.

**E. Log every candidate now,** before any scoring: a row in its cluster section of `query-bank.md`, in lowercase, with its source, intent label (`references/scoring-and-routing.md` → Intent) and status `open`. Set anything `product.md` → Who it isn't for describes to `skip: not our buyer`, and anything a decision rules out to `skip: <the decision>`. Everything else stays `open` until Step 6, even if it scores badly. Nothing gets researched twice.

## Step 4: Pull search data (one batch)

Read `references/scoring-and-routing.md` first. Follow `references/openseo-credits.md` for every paid call: cache first, batch, write back.

1. **Metrics, in one call.** One `get_keyword_metrics` call for every candidate without data from the last 90 days. Write each result into its bank row as `volume <n>, KD <kd>, <YYYY-MM>`, or `no data, <YYYY-MM>` when OpenSEO returns no row. Correct intent labels the metrics change (an OpenSEO `navigational` label is a reason to look, not a verdict).
2. **Shortlist.** Score every candidate (Intent × Winnability × Fit × Volume), using KD for a provisional Winnability. Drop what the reference says to drop. Keep the top 12–15, plus every update candidate.
3. **Read the results pages** for the shortlist, plus the main query of each existing page close to them: `get_serp_results`, depth 20, `finalUrls: true`, in calls of 5, skipping anything cached in the last 30 days. Start the calls, carry on with other work, and repeat them 2–3 minutes later to collect. For each, note:
   - **Format:** what kind of page ranks. It decides the page type and the page skill.
   - **Winnability:** stale dates, thin pages, forum threads and videos in the top 10 mean it's winnable. Strong, current guides across the top 5 mean it isn't. Replace the provisional score.
   - **AI Overview and People Also Ask:** OpenSEO only says whether they appeared. Note that. The questions for H2s and FAQs come from autocomplete question forms and the AI answers in Step 3C.
   - **Whether the site or a competitor already ranks**, and where.
4. **Overlap check.** Follow `references/scoring-and-routing.md` → Overlap: compare top-10 URL sets, group each candidate with the one it overlaps most, and turn 30%+ overlaps into one page or an update row.
5. **Write everything back:** each results page to `research/serps/<query-slug>.md`, the metrics to the bank and `save_keywords`, and one OpenSEO research-log line (`appendResearchLog`) with the credits spent. Nothing goes in `aeo-seo-log.md` yet.
6. **Budget.** Before a paid call that would take the plan over the batch budget in `site.md`, say how much and why, and ask (in an unattended run, go ahead and report it).

## Step 5: Propose the plan (approval gate)

Apply the mix and the order from `references/scoring-and-routing.md`, then present the plan in chat:

```
Scope: the pillar or cluster, and why this one now
Pillars: the existing pages this cluster links into, each with its main query (and "new to the bank" if Step 6 will add it)
OpenSEO credits spent: n (or "0, reused cache from <date>")
Scoring model: the default, or the Decisions table's own

| # | Working title | Page skill | Type | Target query | Volume · KD | Score (I×W×F×V) | Supports page | Links to | Why now |
|---|---|---|---|---|---|---|---|---|---|

Ship first: rows 1–3 in order, one line each on why
Backups: up to 2 rows that passed, same columns ("none passed" if none did)
Dropped: each strong-looking candidate you cut, with the reason (overlap, Fit, a decision, unwinnable results, navigational for a brand)
Missing page types: any row whose page type site.md has no row for yet, and what setting up the first one involves
First-hand gaps: for each of the first three with no approved experience-bank entry, the one question you'd ask the user
Needs your call: anything the Decisions table doesn't settle, with a recommendation, plus new competitor names from Step 3C
```

- **Working title:** plain and specific, with the target query near the front. The page skill sets the final title.
- **Page skill:** `blog-post`, `comparison-page`, `feature-page` or `use-case-page`. **Type:** `how-to`, `listicle`, `explainer` or `changelog` for blog posts, `update` for an existing page (name its URL in Supports page or the title), `—` for the other page skills.
- **Links to:** the other rows in this plan the page links into (a how-to into the feature page it uses, a listicle into the comparison pages). Leave it blank when there are none.
- **Why now:** the evidence in one line: impressions and position, a quick win, a cluster of user questions, an AI engine answering without the site, a launch.
- **Planned slug:** the target query in kebab-case, 3–6 words, no year. Show the slugs under the table so the user can change them.
- **Missing page types:** the first page of a new type needs a layout or template, navigation, sitemap and structured data, and whatever `site.md` → Never says about shared components. Say so, and order the plan knowing that row 1 of a new type takes longer than the rest.

Wait for approval or edits. Write nothing to the query bank statuses or `aeo-seo-log.md` before this. When `aeo-seo-weekly` runs this skill, it puts the plan in front of the user as its own approval gate.

## Step 6: Record the plan

On approval:

1. **Query bank.** For each approved new page, set its target query to `targeted: <planned slug>` in its cluster section (create the section if the cluster is new). The page skill keeps that slug unless its own research changes the target query, and then moves the status. Write the live pages' main queries from the Pillars line (`targeted: /` for the homepage). Leave update rows as they are: their page already owns the query. Merged queries get `answered-by: <planned slug>`. Return rows the user dropped to `open`, or `skip: <reason>` if the user says never. Set candidates cut for data reasons to `skip: <reason>`, so the next plan doesn't research them again.
2. **Log.** Under today's date in `aeo-seo-log.md` (create the date heading if it's missing, newest on top):
   ```
   - [decision] Topic plan: <n> pages around <pillars>, in this order:
     1. "<target query>" → <page skill> (<type>), /<planned path>, supports <page>
     2. …
   - [research] Topic plan data: <n> keywords measured, <n> results pages read, <n> AI answers checked, <credits> credits.
   ```
   Add a `[decision]` line for any choice the user made at the gate that future plans should follow.
3. **Decisions table.** Only when the user made a standing choice: a cluster order, an exclusion ("no pages for integrations we don't support yet"), a scoring or mix rule of their own. One row each, with why and when to revisit.
4. **User questions.** Make sure every new thread from Step 3C is logged and mapped to its query. Their statuses change when a page answers them, not now.
5. **Hand off.** Tell the user what to run next: row 1's page skill, with its target query. Profile changes are files in the user's project; commit them only if the user asks. Nothing on the site changes.

## Quality check

Before showing the plan, confirm:
- Every row's target query is in `query-bank.md`, with data from the last 90 days, or `no data` and a note on why the row is kept anyway.
- No row targets a query another page or an earlier plan already targets.
- No two rows share 30% or more of their top-10 results, and no new page shares 30% or more with an existing one.
- Every row names a page skill, and supports a page that's live or planned earlier in the same plan.
- Every row scores 18 or more with Fit above 1, or is a `learn` row with Fit 3 and Winnability 3, unless the Decisions table sets another model, and the plan says which model it used.
- Nothing in the plan is ruled out by the Decisions table or `product.md` → Who it isn't for.
- Every volume, KD and position came from OpenSEO; none is guessed. Every AI-answer claim names the tool that produced it.
- Every paid result is written back (bank, `research/serps/`, `save_keywords`) and the credits are in OpenSEO's research log.

After recording, confirm the bank statuses and the log entry are saved. Check each file; don't report "recorded" without it.

## Related skills

- `blog-post`: builds the how-to, listicle, explainer and changelog rows, and updates existing posts.
- `comparison-page`: builds the "<competitor> alternative" and "<product> vs <competitor>" rows.
- `feature-page`: builds the integration and capability rows.
- `use-case-page`: builds the rows aimed at one kind of buyer.
- `aeo-seo-weekly`: picks each week's rows from the plan, runs the page skills, and calls this skill when the planned queue runs low.
- `aeo-seo-technical-audit`: for site-wide gaps the plan exposes (pages not indexed, no sitemap entry, missing structured data).
- `aeo-seo-setup`: builds the site profile this skill reads.
