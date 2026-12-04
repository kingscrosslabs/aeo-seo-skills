# Search data and OpenSEO credits

OpenSEO is the only source of search numbers. Find the project with `list_projects` (the name is in `site.md` → Search data); never hardcode its ID.

| What | Tool | Credits | Cache, reuse window |
|---|---|---|---|
| Already ranking? Striking distance | `get_search_console_performance` | **Free** | None needed |
| Volume, KD, CPC, intent | `get_keyword_metrics` | About **20 credits for 65 keywords** in one call; up to 700 per call. Long-tail keywords often return no row or no KD | The query's row in `query-bank.md`: `volume <n>, KD <kd>, <YYYY-MM>`. Reuse for **90 days** |
| Live results: format, who ranks, whether an AI Overview or People Also Ask appears | `get_serp_results`, depth 20, `finalUrls: true` | **About 4 per keyword** at depth 20 (about half with `finalUrls`). Calls of 5 keywords. Repeating the same call within 12 hours is free | `research/serps/<query-slug>.md`. Reuse for **30 days** |
| What AI engines answer and cite for a prompt | `explore_prompt` | Charged per uncached model. Cached answers are free for 7 days | The prompt's row in `query-bank.md` (source `ai-prompt`) and the page's research report. Reuse for **30 days** |
| New keyword ideas (`topic-plan` only) | `research_keywords` | **~54 per seed** | `query-bank.md` |
| Saving keywords, project context, research log, account balance | `save_keywords`, `get_project_context`, `update_project_context`, `whoami` | **Free** | — |

Costs seen on 2026-12-04. Credit costs change: when a call's real cost differs from this table, say so in the research log line.

## What `get_serp_results` returns, and doesn't

- **Organic results:** position, title, a snippet (often with a date) and `domain`. Without `finalUrls`, every `url` is a `google.com/goto` redirect and about a third of results have no `domain`. Pass `finalUrls: true`: the first call starts the job and answers that it's still running; repeat the same call 2–3 minutes later for real page URLs at no extra charge. Start it, do other research, then collect it.
- **AI Overview and People Also Ask:** OpenSEO returns only whether each block appeared, never its text, sources or questions. Record "AI Overview: yes/no" and "People Also Ask: present/none". For the questions themselves, use Google autocomplete question forms (`curl -sG 'https://suggestqueries.google.com/complete/search' --data-urlencode 'client=firefox' --data-urlencode 'q=how <query>'`, and the same with `why`, `can`, `is`, `does`), an `exa-search` answer for the query, or `explore_prompt`, and say where each question came from.
- **Word counts and list lengths** aren't returned. Fetch the top 3–5 pages only when the format decision depends on them.
- **Size:** a call of 10 keywords at depth 20 returns over 100,000 characters, more than most agents can take as one tool result. Use calls of 5. If a result is saved to a file anyway, read it with a script (`jq` or Python), not by paging.

## Rules

- **Check the cache first.** Before any paid call, look for the query in `research/serps/` and `query-bank.md`, and read the research log in `get_project_context`. Reuse anything inside its window, and say that you reused it.
- **Batch every paid call.** Put the target query, its modifier family and the sibling queries for the overlap check into one `get_keyword_metrics` call, and into `get_serp_results` calls of 5 keywords each. When writing several pages, run these once for the whole batch before writing any of them. Never make one call per keyword.
- **AI prompts:** ask ChatGPT alone by default. Add other models only when the page's angle depends on them, and say so before the call.
- **Write the results back** so nothing gets bought twice:
  - Each results page goes to `research/serps/<query-slug>.md`: the date, the top 20 organic URLs (or domains) and titles, whether an AI Overview and People Also Ask appeared, any questions gathered elsewhere with their source, and a one-line verdict on the top 5 (what kind of page ranks, how strong). A note on each result's length is optional: it needs a page fetch.
  - Each keyword's metrics go into its `query-bank.md` row.
  - `save_keywords` (free) stores the metrics in the OpenSEO project too.
  - Every paid session ends with one `update_project_context` `appendResearchLog` line: what ran, on which queries, and the credits it cost.
- **Budget.** Use the budget in `site.md` → Search data. If it's empty, use about 25 credits per page and 300 per weekly batch, and stop paid calls at a balance of 100. Run `whoami` before and after each paid session.
  - In a live session, ask before going over the budget: say how much and why.
  - In an unattended run, go ahead while credits remain and report the overage.
- **Out of credits or down?** Ask the user for the numbers, or stop. Never guess a volume or a ranking.
