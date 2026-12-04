# Scoring, routing and the plan mix

How `topic-plan` turns a pile of candidate queries into an ordered plan. The site's Decisions table wins over anything here: if it sets its own scoring model, cluster order or mix, use that instead and say so in the plan.

## Score each candidate

**Score = Intent × Winnability × Fit × Volume**, each 1–3. The highest possible score is 81.

| Factor | 3 | 2 | 1 |
|---|---|---|---|
| **Intent** (how close the searcher is to the site's primary goal action, from `site.md` → Primary goal) | `eval`: choosing a product, tool or option of the kind the site offers. They could take the goal action (sign up, buy, install, star) from this page today | `pain`: stuck on a problem the product solves, not yet looking for a product | `learn`: early research, definitions, background |
| **Winnability** (from the live results page) | Weak results: stale dates, thin pages, forum threads and videos, docs that don't answer the question | Mixed: one or two strong pages, gaps in the rest | Strong, current guides from established sites across the top 5, or the top results all belong to one brand |
| **Fit** (from `product.md` → Who it's for, What makes it different) | The searcher is the buyer `product.md` describes, and the product solves the problem the query names | The buyer is right, but the product only touches the problem | A different buyer, or a problem the product doesn't solve |
| **Volume** (from `get_keyword_metrics`, compared within this plan) | Top third of the plan's measured candidates | Middle third | Bottom third, under 50 a month, or no data |

### Intent: which label a query gets

Set the label when the query is logged (Step 3E). The label, not OpenSEO's word, sets the score. Check in this order:

1. **A competitor's brand, looked up by name** (OpenSEO says `navigational` and the top 3 results are all that brand's own site, repo or docs): drop it, `skip: navigational for <brand>`. "<brand> alternative" and "<brand> vs <x>" are not this: they're `eval`.
2. **The site's own brand:** not a plan row. The homepage owns it.
3. **The wording names a product type or a choice:** a competitor, the product's category, a kind of product (`tool`, `software`, `app`, `plugin`, `skill`, `api`, `integration`, `mcp`), or `best`, `top`, `alternative`, `vs`, `pricing`, `free`: `eval`, whatever OpenSEO's label says.
4. **Otherwise, use OpenSEO's `main_intent`:**

| OpenSEO `main_intent` | The query | Label |
|---|---|---|
| `transactional` | Any | `eval` |
| `commercial` | Any other | `pain` |
| `navigational` | Any other (OpenSEO often labels category terms this way) | `pain` |
| `informational` | How-to, a problem, an error message, "can I", "do I need", "why isn't" | `pain` |
| `informational` | Definitions, "what is", `<a> vs <b>` where neither is a product, background | `learn` |
| None returned | Use the wording: how-to or problem → `pain`, definition → `learn` | — |

### Volume: how to set the tier

- Rank every candidate with measured volume in this plan, highest first, and split the list into thirds. Compare within the plan, never with other sites: on a niche site 300 can be top third.
- Under 50 a month is always tier 1: OpenSEO reports small volumes in rough buckets (10, 20, 30…).
- No data (OpenSEO returned no row) is tier 1. Keep the candidate if the other factors are strong, and say "no volume returned" in the plan.
- A merged row (one page owning several queries) uses its own target query's volume. Never add up the volumes of close variants: OpenSEO's figures for them overlap.

### Keep, drop and break ties

- **Drop** anything under 18, anything with Fit 1, and anything with Winnability 1 (provisional or read), however much volume it has.
- **Learn rows:** a `learn` query (Intent 1) is kept only when Fit is 3 and Winnability is 3. Then it's kept whatever its score, and ranks by its score like any other row. This is how explainers get into a plan.
- **Skip vs drop:** `skip: not our buyer` is only for what `product.md` → Who it isn't for describes, set when the query is logged. A query that scores Fit 1 is dropped at scoring and gets `skip: <reason>` in Step 6.
- **Ties break in this order:**
  1. **First-hand proof.** The topic has an `approved` entry in `experience-bank.md`. A page only this site could write beats a generic one.
  2. **AI-engine evidence**, when the Decisions table puts AI answer engines first: the AI answers checked in Step 3C name a competitor this row answers, or cite pages of this row's kind, and don't name the site.
  3. **Search Console momentum.** The site already gets impressions for it.
  4. **Volume.** The raw number, within the cluster.
- **Before the results page is read**, score Winnability provisionally from KD (under 30 → 3, 30–50 → 2, over 50 → 1; no KD → 2) to pick the shortlist. Replace it with the read of the live results once you have them.

Show the four factors and the product for every row in the plan, so the user can argue with a number instead of a vibe.

## Route each row to a page skill

The query's shape and the results page's format decide the page type. If the top results are a different kind of page than the query suggests, follow the results page.

| Query looks like | The results page shows | Page skill | Type |
|---|---|---|---|
| `how to <task>`, `<task> with <tool>`, error messages | Step-by-step guides | `blog-post` | `how-to` |
| `best <category>`, `<category> tools`, `top <category>` | Lists of options | `blog-post` | `listicle` |
| `what is <term>`, `<term> meaning`, `<a> vs <b>` where neither is a product | Definitions, explainers | `blog-post` | `explainer` |
| A launch or new capability the site just shipped | — | `blog-post` | `changelog` |
| `<competitor> alternative`, `<competitor> vs <product>`, `alternatives to <competitor>` | Alternative lists, head-to-heads | `comparison-page` | — |
| `<platform> api`, `<tool> integration`, `<capability> <category>` | Product and feature pages | `feature-page` | — |
| `<category> for <kind of company or buyer>` | Pages aimed at one kind of buyer | `use-case-page` | — |
| A query the site already ranks for at positions 5–20, with 50+ impressions in 28 days | — | The page skill that owns that page, in its update mode | `update` |

If `site.md` has no row for the page type a candidate needs, keep the candidate and say so in the plan: the page skill will set up the first page of that type with the user. That first page is a bigger job than the rest (a layout or template, navigation, sitemap and structured data, and any shared-component rule in `site.md`), so name it under Missing page types.

## Overlap: one page or two

Compare the top-10 result URLs (from `finalUrls`) of every shortlisted candidate with every other, and with the target queries of existing pages close to them.

1. For each candidate, find the other candidate or existing page it shares the most top-10 URLs with.
2. **Under ~30% shared:** separate pages. They link to each other.
3. **30% or more with an existing page:** no new page. Make it an update row for that page.
4. **30% or more with another candidate:** one page. Group each candidate with the one it overlaps most, then let the highest scorer in each group own its query; the rest become its H2s or FAQs. Assigning by strongest overlap stops chains: if A overlaps B by 50% and C by 30%, A joins B's group, even when C scores higher.
5. If OpenSEO returned redirect URLs, match on domain plus title and say so.

## Plan mix

The defaults below hold unless the Decisions table sets a different mix.

- **8–12 rows.** Fewer when the data only supports fewer. Never pad the plan to hit a number.
- **Cluster, don't scatter.** Most rows support one or two pillar pages and link to each other. Three pages pointing at one pillar do more for it than three pages spread across three pillars.
- **Every row supports a page that exists** (from `site.md` → List of every page), or a page planned earlier in the same plan.
- **Balance the types.** Not all how-tos, not all listicles. Follow what each results page rewards.
- **At least one money-page row** (comparison, feature or use-case page) when the data supports one, or an update that adds links from the plan's posts into those pages.
- **Updates count as rows.** A page at positions 5–20 with real impressions often moves more for less work than a new page.
- **No two rows share 30% or more of their top-10 results.** See Overlap above.
- **Up to two backups**, the next-best rows that passed, for when the user drops something. Fewer if fewer passed.

## Order the plan

1. Updates to pages at positions 5–20 with 50 or more impressions in 28 days.
2. The pillar page, or the money page, the cluster links into, if it doesn't exist yet. This includes a money page planned in this same plan: a post can't link to a page that isn't live.
3. The highest-scoring new pages, breaking ties as above.
4. Anything time-bound (a launch, a policy change, a seasonal query) moves up to the week it matters.

Recommend the first three in order, with one line each on why.
