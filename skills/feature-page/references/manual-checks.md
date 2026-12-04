# Manual checks

Run these when the site has no check command for pages. Report each one as pass, fixed, or left (with the reason).

## Errors (fix before shipping)

- [ ] **Every claim** on the page is a `backed` or `confirmed` row in the claims ledger. No `unbacked` claim is in the copy.
- [ ] **No `[placeholder]`** or guidance comment is left, unless the user agreed to ship it as a draft.
- [ ] **Title** plus the brand suffix from `site.md` is 60 characters or fewer, with no year.
- [ ] **Description** is 110–160 characters.
- [ ] **Every field** the template requires is filled.
- [ ] **The page is registered** everywhere the template page is: the list of every page, the navigation or footer group, the sitemap or route manifest, the Markdown mirror registry, whatever `site.md` or the template's footprint shows.
- [ ] **Every internal link** points at a live page in the site's list of pages. None points at a draft.
- [ ] **No link** goes to a competitor's site.
- [ ] **Exactly one H1**, and headings don't skip levels.
- [ ] **Structured data** is present (generated or hand-written), and the FAQ schema matches the visible FAQs word for word.
- [ ] **Code samples** have a language tag and use real endpoint and field names from the docs.
- [ ] **Images** have alt text and exist at their paths.
- [ ] **The site builds** (`site.md` → Commands → Build), and the type checker, linter and tests pass if the site has them.

## Warnings (fix unless there's a reason not to)

- [ ] The first sentence under the H1 answers the target query and names the product and the subject.
- [ ] At least 2 internal links out, and 2–3 existing pages edited to link in.
- [ ] 3–6 FAQs, each opening with a direct answer of 40 words or fewer.
- [ ] One name per thing across the page and its sibling pages.
- [ ] No "today", "currently", "as of", "yet" or "new" in the copy.
- [ ] No sentence matches a sibling page's with only the platform or capability name swapped.
- [ ] No competitor named, unless the site's Decisions allow it.

If the site would benefit from a real check command, note it for `aeo-seo-technical-audit`.
