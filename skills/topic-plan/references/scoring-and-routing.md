# Scoring, routing and the plan mix

How `topic-plan` turns a pile of candidate queries into an ordered plan. The site's Decisions table wins over anything here: if it sets its own scoring model, cluster order or mix, use that instead and say so in the plan.

## Score each candidate

**Score = Intent × Winnability × Fit**, each 1–3. The highest possible score is 27.

| Factor | 3 | 2 | 1 |
|---|---|---|---|
| **Intent** (the query bank's Intent column) | `pain`: stuck, closest to buying | `eval`: comparing options | `learn`: early research |
| **Winnability** (from the live results page) | Weak results: stale dates, thin pages, forum threads, docs that don't answer the question | Mixed: one or two strong pages, gaps in the rest | Strong, current guides from established sites across the top 5 |
| **Fit** (from `product.md` → Who it's for, What makes it different) | The searcher is the buyer `product.md` describes, and the product solves the problem the query names | The buyer is right, but the product only touches the problem | A different buyer, or a problem the product doesn't solve |

- **Drop** anything under 12, and anything with Fit 1, however much volume it has.
- **Drop** queries `product.md` → Who it isn't for describes: set them to `skip: not our buyer`.
- **Ties break in this order:**
  1. **First-hand proof.** The topic has an `approved` entry in `experience-bank.md`. A page only this site could write beats a generic one.
  2. **Search Console momentum.** The site already gets impressions for it.
  3. **Volume.** For niche technical queries, compare volumes within a cluster, not the absolute number.
- **Before the results page is read**, score Winnability provisionally from KD (under 30 → 3, 30–50 → 2, over 50 → 1) to pick the shortlist. Replace it with the read of the live results once you have them.

Show the three factors and the product for every row in the plan, so the user can argue with a number instead of a vibe.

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
| A query the site already ranks for at positions 5–20 | — | The page skill that owns that page, in its update mode | `update` |

If `site.md` has no row for the page type a candidate needs, keep the candidate and say so in the plan: the page skill will set up the first page of that type with the user.

## Plan mix

The defaults below hold unless the Decisions table sets a different mix.

- **8–12 rows.** Fewer when the data only supports fewer. Never pad the plan to hit a number.
- **Cluster, don't scatter.** Most rows support one or two pillar pages and link to each other. Three pages pointing at one pillar do more for it than three pages spread across three pillars.
- **Every row supports a page that exists** (from `site.md` → List of every page), or a page planned earlier in the same plan.
- **Balance the types.** Not all how-tos, not all listicles. Follow what each results page rewards.
- **At least one money-page row** (comparison, feature or use-case page) when the data supports one, or an update that adds links from the plan's posts into those pages.
- **Updates count as rows.** A page at positions 5–20 often moves more for less work than a new page.
- **No two rows share 30% or more of their top-10 results.** Merge them: one page owns the query, the other becomes its H2 or FAQ.
- **Two backups**, the next-best rows, for when the user drops something.

## Order the plan

1. Updates to pages at positions 5–20 that have real impressions.
2. The pillar page, or the money page, the cluster links into, if it doesn't exist yet. A post can't link to a page that isn't live.
3. The highest-scoring new pages, breaking ties as above.
4. Anything time-bound (a launch, a policy change, a seasonal query) moves up to the week it matters.

Recommend the first three in order, with one line each on why.
