# Query bank

Every search query and AI prompt considered for this site, in one place, so nobody researches or targets the same thing twice. Every page skill reads it before planning or writing.

**Rules**
- Log a query the moment someone thinks of it, even unvalidated, with source `hypothesis`.
- Before writing a page, set its target query to `targeted: <slug>`.
- One page owns one primary query. Other queries in its cluster become its H2s and FAQs.
- Write queries in lowercase, exactly as people type them. Autocomplete wording beats your wording.
- Search data from OpenSEO goes in the Data column as `volume <n>, KD <kd>, <YYYY-MM>`. Reuse it for 90 days before paying for it again.

**Columns**
- **Source:** `hypothesis` (a guess), `autocomplete` (Google suggests it), `volume` (a measured number), `search-console` (the site already gets impressions for it), `ai-prompt` (a prompt you check in ChatGPT, Perplexity and Claude)
- **Intent:** `pain` (stuck, closest to buying), `eval` (comparing options), `learn` (early research)
- **Status:** `open`, `targeted: <slug>`, `answered-by: <slug>` (covered as an H2 or FAQ), `skip: <reason>`

## How to pick a query

Treat each query as a hypothesis. Each step is a cheaper test than writing the page.
1. **Does anyone type it?** Check autocomplete. If Google never suggests the phrasing, reword it or keep it as an FAQ.
2. **How many people?** Pull volume and difficulty from OpenSEO. For niche technical queries, compare volumes within a cluster rather than judging the absolute number.
3. **Can you win it?** Read the live results. Stale posts, thin docs or unanswered threads mean you can. Strong, current guides mean pick another query.
4. **Can you say something nobody else can?** Check `experience-bank.md`. A page built on first-hand material beats a generic guide.
5. **After publishing, measure.** Log new queries Search Console shows for the page, with source `search-console`.

---

<!-- One section per cluster. Copy the table. -->

<!-- Example: | invoicing api | volume | eval | volume 880, KD 34, 2026-01 | targeted: invoicing-api-guide | -->

## SEO skills for coding agents (category)

Logged 2026-12-04 by topic-plan. The category queries: people looking for skills to install. Pillar: the homepage.

| Query | Source | Intent | Data | Status |
|---|---|---|---|---|
| aeo skill | search-console | eval | no data (OpenSEO returned no row), 2026-12; Search Console 2026-11-04 to 2026-12-01: 3 impressions, position 5, homepage | targeted: / |
| aeo skill github | autocomplete | eval | no data (OpenSEO returned no row), 2026-12 | open |
| aeo agent | search-console | learn | volume 720, KD 27, 2026-12; Search Console: 1 impression, position 92 | open |
| op seo skills | search-console | eval | no data (OpenSEO returned no row), 2026-12; Search Console: 7 impressions, position 90 (likely a misspelling of "openseo skills") | open |
| claude code seo | autocomplete | eval | volume 90, KD 36, 2026-12 | open |
| claude code seo skill | autocomplete | eval | volume 110, KD 5, 2026-12 | open |
| claude code seo skill github | autocomplete | eval | volume 10, KD n/a, 2026-12 | open |
| claude code seo plugin | autocomplete | eval | volume 10, KD n/a, 2026-12 | open |
| claude code seo agent | autocomplete | eval | volume 10, KD n/a, 2026-12 | open |
| claude seo | autocomplete | eval | volume 720, KD 8, 2026-12 | open |
| claude seo skill | autocomplete | eval | volume 590, KD 10, 2026-12 | targeted: /blog/claude-seo-skills |
| seo skills claude code | autocomplete | eval | volume 30, KD 5, 2026-12 | open |
| seo skills github | autocomplete | eval | volume 20, KD n/a, 2026-12 | open |
| seo skills codex | autocomplete | eval | no data (OpenSEO returned no row), 2026-12 | open |
| codex seo skill | autocomplete | eval | volume 30, KD n/a, 2026-12 | targeted: /features/codex-seo-skills |
| cursor seo skill | autocomplete | eval | no data (OpenSEO returned no row), 2026-12 | open |
| seo aeo skill | autocomplete | eval | volume 10, KD n/a, 2026-12 | open |
| ai agent seo skills | autocomplete | eval | volume 10, KD n/a, 2026-12 | open |
| best claude code seo skills | hypothesis | eval | no data (OpenSEO returned no row), 2026-12 | open |
| claude code skills for seo | hypothesis | eval | volume 10, KD n/a, 2026-12 | open |
| ai seo agent github | autocomplete | eval | no data (OpenSEO returned no row), 2026-12 | open |
| seo agent open source | autocomplete | eval | no data (OpenSEO returned no row), 2026-12 | open |
| aeo skills | autocomplete | eval | no data (OpenSEO returned no row), 2026-12 | open |
| claude seo github | autocomplete | eval | volume 140, KD 37, 2026-12 | open |
| claude code seo github | autocomplete | eval | volume 10, KD n/a, 2026-12 | open |
| seo skills for claude | autocomplete | eval | volume 50, KD 10, 2026-12 | open |
| seo skills | volume | eval | volume 390, KD 11, 2026-12 | open |

## Alternatives to other skill repos

Competitors from `competitors.md`. AI answers for "best Claude Code skills for SEO" name these (Exa answer, 2026-12-04).

| Query | Source | Intent | Data | Status |
|---|---|---|---|---|
| claude-seo | autocomplete | eval | no data (OpenSEO returned no row), 2026-12 | open |
| claude-seo alternative | hypothesis | eval | no data (OpenSEO returned no row), 2026-12 | targeted: /alternatives/claude-seo |
| marketingskills | autocomplete | eval | volume 1300, KD 26, 2026-12 | open |
| marketingskills alternative | hypothesis | eval | no data (OpenSEO returned no row), 2026-12 | open |
| marketingskills github | autocomplete | eval | no data (OpenSEO returned no row), 2026-12 | open |

## Doing SEO with a coding agent (how-to)

| Query | Source | Intent | Data | Status |
|---|---|---|---|---|
| how to use claude code for seo | autocomplete | pain | volume 10, KD n/a, 2026-12 | targeted: /blog/claude-code-for-seo |
| claude code seo audit | autocomplete | pain | volume 10, KD n/a, 2026-12 | targeted: /features/claude-code-seo-audit |
| claude code seo prompt | autocomplete | pain | volume 10, KD n/a, 2026-12 | open |
| keyword research claude skill | autocomplete | pain | no data (OpenSEO returned no row), 2026-12 | open |
| keyword research with claude | autocomplete | pain | no data (OpenSEO returned no row), 2026-12 | open |
| ai seo audit | autocomplete | eval | volume 90, KD 63, 2026-12 | open |
| ai seo audit free | autocomplete | eval | volume 10, KD n/a, 2026-12 | open |

## Getting cited by AI answer engines

| Query | Source | Intent | Data | Status |
|---|---|---|---|---|
| how to get cited by chatgpt | autocomplete | pain | volume 260, KD 3, 2026-12 | targeted: /blog/how-to-get-cited-by-chatgpt |
| how to get cited by ai | autocomplete | pain | volume 90, KD n/a, 2026-12 | open |
| how to get cited by perplexity | autocomplete | pain | no data (OpenSEO returned no row), 2026-12 | open |
| how to get cited in ai overviews | autocomplete | pain | volume 20, KD n/a, 2026-12 | open |
| how to show up in google ai overviews | autocomplete | pain | no data (OpenSEO returned no row), 2026-12 | open |
| how to get mentioned in chatgpt | autocomplete | pain | volume 50, KD n/a, 2026-12 | open |
| how to get your brand mentioned in chatgpt | autocomplete | pain | no data (OpenSEO returned no row), 2026-12 | open |

## AEO explainers

| Query | Source | Intent | Data | Status |
|---|---|---|---|---|
| what is aeo | autocomplete | learn | volume 5400, KD 23, 2026-12 | open |
| aeo vs seo | autocomplete | learn | volume 1900, KD 24, 2026-12 | open |
| aeo vs geo | autocomplete | learn | volume 1900, KD 22, 2026-12 | open |
| answer engine optimization | autocomplete | learn | volume 2400, KD 47, 2026-12 | open |
| generative engine optimization | autocomplete | learn | volume 4400, KD 44, 2026-12 | open |
| llms.txt | autocomplete | learn | volume 3600, KD 53, 2026-12 | open |
| llms.txt examples | autocomplete | learn | volume 170, KD 29, 2026-12 | open |
| llms.txt vs robots.txt | autocomplete | learn | no data (OpenSEO returned no row), 2026-12 | open |
| aeo tools | autocomplete | eval | volume 480, KD 23, 2026-12 | open |
| answer engine optimization tools | autocomplete | eval | volume 590, KD 18, 2026-12 | open |

## Search data for agents (MCP and integrations)

| Query | Source | Intent | Data | Status |
|---|---|---|---|---|
| seo mcp | autocomplete | eval | volume 90, KD 6, 2026-12 | open |
| seo mcp server | autocomplete | eval | volume 30, KD n/a, 2026-12 | open |
| google search console mcp | autocomplete | eval | volume 590, KD 20, 2026-12 | skip: we read Search Console through OpenSEO and ship no MCP (Mika, 2026-12-04) |
| openseo mcp | autocomplete | eval | no data (OpenSEO returned no row), 2026-12 | open |
| openseo claude | autocomplete | eval | no data (OpenSEO returned no row), 2026-12 | open |

## SEO for startups (buyer)

| Query | Source | Intent | Data | Status |
|---|---|---|---|---|
| seo for startups | autocomplete | learn | volume 390, KD 10, 2026-12 | targeted: /blog/seo-for-startups |
| seo for startups no budget | autocomplete | pain | no data (OpenSEO returned no row), 2026-12 | open |
| seo strategy for startups | autocomplete | learn | volume 10, KD n/a, 2026-12 | open |
| seo services for startups | autocomplete | eval | volume 140, KD 0, 2026-12 | open |
