# Manual checks

Run these when the site has no check command for comparison pages, and on top of a check command that doesn't cover them. Report each one as pass, fixed, or left (with the reason).

## Errors (fix before shipping)

- [ ] **Title** starts with the target query, and title plus the brand suffix from `site.md` is 60 characters or fewer.
- [ ] **Description** is 110–160 characters.
- [ ] **Every question H2** ends in "?" and is followed directly by a 40–60 word answer that names both products and holds at least one number.
- [ ] **At least one comparison table,** and every row is a dimension where the product is stronger.
- [ ] **"Stay with <X> if you"** has 2–3 items, each with a source checked this run.
- [ ] **Every competitor fact** in the page and the sources note has an `https` source URL and a date from this run.
- [ ] **No link** goes to a competitor's site, and the sources note prints URLs as plain text.
- [ ] **Every internal link** points at a live page in the site's list of pages. None points at a draft.
- [ ] **Every product fact and price** traces to a fact source in `product.md`.
- [ ] **Assumptions** (accounts per customer, billing period) appear before the first number that depends on them.
- [ ] **Every required field** in the template is filled, and no `[placeholder]` or guidance comment is left.
- [ ] **Exactly one H1,** and headings don't skip levels.
- [ ] **"Last updated"** is visible and matches `WebPage.dateModified` and the sitemap date, if the site emits them.
- [ ] **FAQPage schema** holds every question section and FAQ word for word, and nothing else.
- [ ] **Images and logos** have alt text, exist at their paths, and are visible on the page background.

## Warnings (fix unless there's a reason not to)

- [ ] About 5 paragraphs; none over 3 sentences or about 60 words; no two paragraphs in a row.
- [ ] No fact restated across paragraphs.
- [ ] 600–1,200 words of visible copy, FAQ included.
- [ ] 4–6 FAQs, none repeating a question section.
- [ ] At least one section exists only on this page (usually the gap).
- [ ] No wording like "honest alternative", "where they win" or "We'll be upfront".
- [ ] One primary CTA per view, plus one secondary path.
- [ ] At phone width (375px), no horizontal page scroll; tables scroll inside their wrapper.
- [ ] The year, if in the title, is right for today's date (it rolls over on December 1).
- [ ] The page's Markdown mirror, if the site has one, carries every question, both tables and the sources.

If the site would benefit from a real check command for comparison pages, note it for `aeo-seo-technical-audit`.
