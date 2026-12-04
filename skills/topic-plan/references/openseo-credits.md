# Search data and OpenSEO credits

OpenSEO is the only source of search numbers. Find the project with `list_projects` (the name is in `site.md` → Search data); never hardcode its ID.

## Free calls (use these first)

| What | Tool | Notes |
|---|---|---|
| Queries the site already gets impressions for, and where it ranks | `get_search_console_performance` | Dimensions `['query','page']`, last 28 days. Needs Search Console connected in the project |
| Seed ideas: queries where the site's best page ranks 4–6 or 11–20, then saved topics | `get_suggested_keywords` | Up to 10 seeds. Feed them to `research_keywords` |
| Pages most worth improving, scored by demand and outcomes | `get_search_opportunities` | Needs Search Console and GA4 connected. Skip it if GA4 isn't |
| Keywords already saved in the project, with cached metrics | `list_saved_keywords` | Check before paying for metrics |
| Saving keywords, project context, research log, account balance | `save_keywords`, `get_project_context`, `update_project_context`, `whoami` | — |

## Paid calls

| What | Tool | Credits | Cache, reuse window |
|---|---|---|---|
| Volume, KD, CPC, intent | `get_keyword_metrics` | Charged per call, up to 700 keywords per call | The query's row in `query-bank.md`: `volume <n>, KD <kd>, <YYYY-MM>`. Reuse for **90 days** |
| Live results: format, who ranks, AI Overview, People Also Ask | `get_serp_results`, depth 20 | **~5 per keyword**, up to 10 keywords per call. Repeating the same call within 12 hours is free | `research/serps/<query-slug>.md`. Reuse for **30 days** |
| New keyword ideas around a seed | `research_keywords` | **~54 per seed** at the default limit, 1–5 seeds per call. Clickstream data doubles it | `query-bank.md` |
| What a competitor's domain ranks for | `get_domain_keyword_suggestions` | **~100–300 per domain**, cached 12 hours | `query-bank.md`, as `hypothesis` rows |
| Same, filtered by rank, volume or brand terms | `get_ranked_keywords` | Charged per call | `query-bank.md` |
| Which domains compete for a set of queries | `find_serp_competitors` | Charged per call | Note new names for `competitors.md` |

Credit costs change. When a call's real cost differs from this table, say so in the research log line.

## Rules

- **Check the cache first.** Before any paid call, look for the query in `research/serps/` and `query-bank.md`, check `list_saved_keywords`, and read the research log in `get_project_context`. Reuse anything inside its window, and say that you reused it.
- **Batch every paid call.** One `get_keyword_metrics` call for every candidate that lacks fresh data. `get_serp_results` in calls of 10, for the shortlist only. `research_keywords` with up to 5 seeds per call. Never make one call per keyword.
- **Competitor-domain calls are optional.** Run `get_domain_keyword_suggestions` or `get_ranked_keywords` only when the free sources and the bank give too few candidates, or the user asks. Say the cost before the call.
- **Write the results back** so nothing gets bought twice:
  - Each results page goes to `research/serps/<query-slug>.md`: the date, the top 20 organic URLs with titles, the People Also Ask questions, whether an AI Overview appeared, and a one-line note on each top-5 result's format and approximate length.
  - Each keyword's metrics go into its `query-bank.md` row, including candidates that end up skipped.
  - `save_keywords` (free) stores the metrics in the OpenSEO project too.
  - Every paid session ends with one `update_project_context` `appendResearchLog` line: what ran, on which queries, and the credits it cost.
- **Budget.** A topic plan counts as one batch: use the batch budget in `site.md` → Search data. If it's empty, use about 300 credits per plan, and stop paid calls at a balance of 100. Run `whoami` before and after each paid session.
  - In a live session, ask before going over the budget: say how much and why.
  - In an unattended run, go ahead while credits remain and report the overage.
- **Out of credits or down?** Ask the user for the numbers, or stop. Never guess a volume or a ranking.
