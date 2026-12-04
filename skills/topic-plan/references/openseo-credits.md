# Search data and OpenSEO credits

OpenSEO is the only source of search numbers. Find the project with `list_projects` (the name is in `site.md` → Search data); never hardcode its ID.

## Free calls (use these first)

| What | Tool | Notes |
|---|---|---|
| Queries the site already gets impressions for, and where it ranks | `get_search_console_performance` | Dimensions `['query','page']`, last 28 days. Needs Search Console connected in the project. Normalize page URLs (`http`/`https`, `www`, trailing slash) before comparing pages |
| Seed ideas: queries where the site's best page ranks 4–6 or 11–20, then saved topics | `get_suggested_keywords` | Up to 10 seeds. Feed them to `research_keywords` |
| Pages most worth improving, scored by demand and outcomes | `get_search_opportunities` | Needs Search Console and GA4. If it returns `ga4_not_connected`, skip it and say so |
| Keywords already saved in the project, with cached metrics | `list_saved_keywords` | Check before paying for metrics |
| What an AI visibility check would cost | `estimate_ai_visibility_cost` | Prices a one-off check (`runNowCostUsd`) for the project's tracked prompts. In US dollars, not credits |
| Saving keywords, project context, research log, account balance | `save_keywords`, `get_project_context`, `update_project_context`, `whoami` | — |

## Paid calls

Real costs seen on 2026-12-04. Costs change: run `whoami` before and after, and put the real figure in the research log line.

| What | Tool | Cost | Cache, reuse window |
|---|---|---|---|
| Volume, KD, CPC, intent | `get_keyword_metrics` | About **20 credits for 65 keywords** in one call; up to 700 keywords per call. About a third of long-tail keywords come back with no row, and many with no KD | The query's row in `query-bank.md`: `volume <n>, KD <kd>, <YYYY-MM>`, or `no data, <YYYY-MM>`. Reuse for **90 days** |
| Live results: format, who ranks | `get_serp_results`, depth 20, `finalUrls: true` | About **4 credits per keyword** at depth 20 without `finalUrls`; `finalUrls` costs about half. Up to 10 keywords per call, but use calls of 5 (see below). Repeating the same call within 12 hours is free | `research/serps/<query-slug>.md`. Reuse for **30 days** |
| What AI engines answer and cite for one prompt | `explore_prompt` | Credits per uncached model (ChatGPT alone by default). Cached answers are free for 7 days. Needs a paid OpenSEO plan | The prompt's row in `query-bank.md` (source `ai-prompt`). Reuse for **30 days** |
| A one-off check of the project's tracked AI prompts | `run_ai_visibility_check` | US dollars, priced by `estimate_ai_visibility_cost` first. Only when the project already tracks prompts | OpenSEO keeps the results (`get_ai_visibility_results`) |
| New keyword ideas around a seed | `research_keywords` | **~54 per seed** at the default limit, 1–5 seeds per call. Clickstream data doubles it | `query-bank.md` |
| What a competitor's domain ranks for | `get_domain_keyword_suggestions` | **~100–300 per domain**, cached 12 hours | `query-bank.md`, as `hypothesis` rows |
| Same, filtered by rank, volume or brand terms | `get_ranked_keywords` | Charged per call | `query-bank.md` |
| Which domains compete for a set of queries | `find_serp_competitors` | Charged per call | Note new names for `competitors.md` |

## What `get_serp_results` returns, and doesn't

- **Organic results:** position, title, a snippet (often with a date) and `domain`. Without `finalUrls`, every `url` is a `google.com/goto` redirect and about a third of results have no `domain`, which breaks the overlap check. With `finalUrls: true`, the first call starts the job and answers that it's still running; repeat the same call 2–3 minutes later for real page URLs at no extra charge. Start the job, do other work, then collect it.
- **AI Overview and People Also Ask:** OpenSEO returns only whether each block appeared, never its text, sources or questions. Record "AI Overview: yes/no" and "People Also Ask: present/none". For the questions themselves, use Google autocomplete question forms (`how`, `why`, `can`, `is`, `does` + the query) and an `exa-search` answer for the query (or `explore_prompt` when the plan has the budget), and say where they came from.
- **Size:** a call of 10 keywords at depth 20 returns over 100,000 characters, more than most agents can take as one tool result. Use calls of 5. If a result is saved to a file anyway, read it with a script (`jq` or Python), not by paging.

## Rules

- **Check the cache first.** Before any paid call, look for the query in `research/serps/` and `query-bank.md`, check `list_saved_keywords`, and read the research log in `get_project_context`. Reuse anything inside its window, and say that you reused it.
- **Batch every paid call.** One `get_keyword_metrics` call for every candidate that lacks fresh data. `get_serp_results` in calls of 5, for the shortlist only. `research_keywords` with up to 5 seeds per call. Never make one call per keyword.
- **Competitor-domain calls are optional.** Run `get_domain_keyword_suggestions` or `get_ranked_keywords` only when the free sources and the bank give too few candidates, or the user asks. Say the cost before the call.
- **Write the results back** so nothing gets bought twice:
  - Each results page goes to `research/serps/<query-slug>.md`: the date, the top 20 organic results (URL or domain, and title), whether an AI Overview and People Also Ask appeared, any questions found elsewhere with their source, and a one-line verdict on the top 5 (what kind of page ranks, how strong). A note on each result's approximate length is optional: it needs a page fetch.
  - Each keyword's metrics go into its `query-bank.md` row, including candidates that end up skipped and keywords that returned no data.
  - `save_keywords` (free) stores the metrics in the OpenSEO project too. Tag them with the bank's cluster names only after the user agrees to the tag names once.
  - Every paid session ends with one `update_project_context` `appendResearchLog` line in OpenSEO: what ran, on which queries, and the credits it cost. The `[research]` line in `aeo-seo-log.md` waits for Step 6.
- **Budget.** A topic plan counts as one batch: use the batch budget in `site.md` → Search data. If it's empty, use about 300 credits per plan, and stop paid calls at a balance of 100. A typical first plan (about 65 keywords measured, 20 results pages read) costs about 100–120 credits. AI visibility checks are priced in dollars and need the user's yes every time.
  - In a live session, ask before going over the budget: say how much and why.
  - In an unattended run, go ahead while credits remain and report the overage.
- **Out of credits or down?** Ask the user for the numbers, or stop. Never guess a volume or a ranking.
