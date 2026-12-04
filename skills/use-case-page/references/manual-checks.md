# Manual checks

Run these when the site has no check command for use-case pages. They cover what a check command would catch. Report each one as pass, fixed, or left (with the reason).

## Errors (fix before shipping)

- [ ] **Title** plus the brand suffix from `site.md` is 60 characters or fewer.
- [ ] **Description** is 110–160 characters.
- [ ] **Short answer** is 30–75 words and names the product and the buyer.
- [ ] **Every required field** in the use-case template is filled, and no `[placeholder]` or guidance comment is left.
- [ ] **Slug** is lowercase kebab-case, 1–4 words, with no year, and no other page uses it.
- [ ] **Every capability** traces to a fact source in `product.md` and is live.
- [ ] **Every quote** is either an approved experience-bank entry or a public quote with a working link. No private evidence appears verbatim without approval.
- [ ] **No customer or prospect name, logo or count** without an approved source.
- [ ] **Every internal link** points at a live page in the site's list of pages. None points at a draft.
- [ ] **No link** goes to a competitor's site.
- [ ] **Exactly one H1**, and headings don't skip levels.
- [ ] **Images** have alt text and exist at their paths.
- [ ] **Every place the page is wired in** (the list of pages, the hub, the Markdown mirror, any registry the best existing page uses) includes the new page.

## Warnings (fix unless there's a reason not to)

- [ ] 3 problems, in evidence order, each in the buyer's vocabulary.
- [ ] Every capability answers a named problem.
- [ ] 3–6 FAQs, each opening with a direct answer of 40 words or fewer, none repeating a section.
- [ ] Related links to at least one feature page and the pricing page, if they exist.
- [ ] No price stated on the page unless it comes from the pricing fact source.
- [ ] No competitor named in the body; alternatives are described by category or linked to the site's own comparison page.
- [ ] No "today", "as of" or "yet" in the body, and no year in the title.
- [ ] Length is in line with the site's other use-case pages.

If the site would benefit from a real check command, note it for `aeo-seo-technical-audit`.
