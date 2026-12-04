# Page structure

The parts of a use-case page, what each one does, and the rules for writing it. The site's own template (`site.md` → the Use-case page row, "Copy this one") decides the field names, the order and the components. These are the jobs the page has to do, whatever the template calls them. If the template has no place for a part, raise it at the page plan; don't add one-off markup.

"The product" means the site's product, as `product.md` names it. "The buyer" means the kind of customer this page is for. The site's Decisions (`aeo-seo-log.md`) win over anything here.

## The parts

| Part | Its job | Rules |
|---|---|---|
| **Headline** (H1) | Tells the buyer in one glance that this page is about them | Uses the buyer's own name for themselves and their outcome, from the evidence. Not the team's segment name. Usually "<what the product is> for <buyer>" or the outcome they want, in their words |
| **Subhead** | Says what changes for them | One sentence. The most costly pain from the evidence, turned into its fix |
| **Short answer** | The quotable definition AI engines lift | 30–75 words. Names the product, the buyer and what it does for them. Makes sense lifted out of the page with no context. If the template has a separate definition field (for the Markdown mirror or `llms.txt`), this goes there |
| **Problems** | Proves the page knows the buyer's day | 3 problems, in the order the evidence ranks them. Each a short heading plus one or two lines in the buyer's vocabulary. Concrete to this buyer, never generic ("Owners won't log in to fix a broken connection", not "Integrations are complex") |
| **Capabilities** | Shows the fix, problem by problem | 3–4. Each one answers a named problem, and the plan shows which. Each traces to a fact source in `product.md` and is live. No capability nobody in the evidence needed |
| **Workflow** | Shows how they'd get started | 3 steps, from first contact to the outcome. Concrete actions ("Connect your accounting system"), not phases ("Onboarding") |
| **Proof** | Shows it's real | Only approved experience-bank entries, quotes per `evidence.md`, and items in `product.md` → "Proof you can cite". Optional: no proof is better than invented or vague proof. An examples row (the kinds of things this buyer builds or does with the product) counts if it stays generic |
| **FAQs** | Answers what this buyer asks before buying | 3–6. From the evidence first (questions buyers asked on calls and tickets), then autocomplete question forms, AI answers and `user-questions.md` (OpenSEO doesn't return People Also Ask questions). Phrased as the buyer asks. Each answer opens with its direct answer in 40 words or fewer. Approved shared FAQs from `product.md`'s fact sources can be reused word for word; everything else is written fresh |
| **Call to action** | The next step | The site's standard CTA for this stage of buyer. Match the label to what the product actually offers |
| **Related links** | Sends the buyer where they go next | The feature pages for the capabilities named, the comparison pages for the alternatives this buyer weighs, and pricing. Only live pages from the site's list of pages |
| **Metadata** | Search listing | Title plus the brand suffix 60 characters or fewer, target query near the front. Description 110–160 characters. Slug: the buyer in kebab-case, 1–4 words, no year (`property-managers`, not `invoicing-api-for-property-management-companies-2026`) |
| **Hub entry** | Lists the page where buyers browse | If the site lists its use cases (a hub page, the nav, the footer, a homepage section), a one-line summary and a place in the order |
| **Sourcing note** | Lets the next editor check every claim | A comment at the top of the page's source file: each product claim and its fact source, each public quote and its URL, each fact the user confirmed with the date. Never private evidence |

## Writing rules

- **Answer first.** The short answer, the first line under each section heading and each FAQ answer stand alone: no "this", "it" or "as mentioned above". They name the product and the buyer outright.
- **The buyer's words, not the team's.** Use the vocabulary from the evidence everywhere. One name per thing, the same across the page and across the site.
- **Short.** Use-case pages are scanned, not read. Cards are one or two lines. Match the length of the best existing use-case page on the site; if this is the first, aim for a page that fits on two or three screens.
- **Every capability maps to a problem.** A reader should be able to draw a line from each problem to the capability that fixes it.
- **Live means live.** Describe what's live, in beta or coming only as the fact sources state it. Something coming soon doesn't go in the capability list.
- **Prices:** link to the pricing page rather than restating a price, so the site never holds two versions of a fact. If the page must state a price, it comes from the pricing fact source.
- **Competitors:** never link a competitor's site. Describe the category ("scheduling tools", "building it yourself") instead of naming one. If this buyer commonly weighs a named alternative, link the site's own comparison page for it.
- **Unique copy.** Use-case pages tempt reuse: the same problems, the same capabilities. Every line is written for this buyer. Only approved shared FAQs are reused.
- **Voice** from `product.md`. No hype words.
- **No dates in the body** ("today", "as of", "yet"). Use-case titles don't carry a year.

## Structured data

Check `site.md` → "What the site does automatically" first. Don't hand-add what the site already generates.

- **FAQPage** for the FAQs, and **BreadcrumbList** (Home › Use cases › <buyer>) when the site has a use-case hub.
- **WebPage** with `about` naming the product, if the site's other pages carry it.
- Never mark up reviews, ratings or testimonials the page doesn't show, or that came from private evidence.

If the site generates none of these, note it for `aeo-seo-technical-audit` rather than hand-writing JSON-LD in one page.

## Example

A fictional invoicing API, Ledgerly, writing a page for property management software companies. Labeled example only.

```
Evidence: 4 independent sources (3 calls, 1 public thread), 2 strong
Headline: Invoicing API for property management software
Subhead: Collect rent and fees inside your app, without building billing yourself.
Short answer: Ledgerly is an invoicing API that lets property management software send rent
  invoices, collect payments and chase late tenants from inside their own product. Teams add
  it instead of building and maintaining billing themselves.
Problems (evidence order):
  1. Late rent means manual chasing. (E1, E3, E4: "we chase every tenant by hand")
  2. Each landlord wants different fees. (E1, E2)
  3. Billing work keeps pushing the roadmap. (E2, E3)
Capabilities → problems:
  Automatic reminders → 1 · Line-item templates per account → 2 · Hosted payment pages → 3
Workflow: Connect your app → Map your landlords and units → Send the first invoice run
FAQs: "Can each landlord set their own late fee?" · "Who holds the tenant's payment?" · …
Related: /features/reminders, /features/payment-pages, /compare/<alternative>, /pricing
```
