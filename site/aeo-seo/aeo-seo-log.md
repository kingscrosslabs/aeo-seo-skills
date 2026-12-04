# AEO/SEO log

A dated record of every AEO and SEO change, decision and measurement for this site. Read it before any AEO/SEO work, so nothing gets redone and no settled decision gets reopened. Anyone who changes something, agent or human, adds a line.

**How to add an entry**
- Newest day at the top. One bullet per item, tagged:
  `[change]` shipped to the site · `[decision]` a choice and why · `[research]` data pulled or reviewed · `[baseline]` a measurement to compare against later.
- Standing decisions also go in the Decisions table, so nobody has to read the whole log to find them.
- Write dates as YYYY-MM-DD. Never "today" or "last week".

---

## Decisions (standing)

These win over the skills' default rules when they conflict.

| Date | Decision | Why | Revisit when |
|---|---|---|---|
| 2026-11-19 | The goal of search is GitHub stars and `npx skills add` installs. Not leads, not signups. | The site's only CTA is "Star on GitHub" | The site gets a second CTA |
| 2026-11-19 | AI answer engines (ChatGPT, Perplexity, Claude, Google AI Overviews) come first; Google rankings second. | People ask their agent which skills to install | AI referrals stay at zero after 3 months of pages |
| 2026-11-19 | Keep this profile public, in `site/aeo-seo/`. | It's a live example of the skills running on their own site | Something in it needs to be private |
| 2026-11-19 | Every change ships through a branch and a PR that Mika merges. Never push to main. | Every change so far has shipped that way | Never |
| 2026-11-20 | Use Vercel Web Analytics for site visits, AI referrers included, and GitHub Insights → Traffic for repo referrers. | Nothing measured visits before | A signup or email CTA is added |
| 2026-12-04 | No pages for MCP queries ("google search console mcp", "seo mcp") until we ship an MCP. | We read Search Console through OpenSEO; a page would promise something we don't have | We ship an MCP |
| 2026-11-19 | A change to a shared component in `site/src/` gets made in content-creation-skills too. | The two sites share one design system (`site/README.md`) | The sites split |

---

## Log

### 2026-12-04
- [decision] Topic plan: 7 pages around Claude Code and Codex SEO skills, AI citations and DIY SEO, in this order:
  1. "claude code seo audit" → feature-page (capability), /features/claude-code-seo-audit, supports / — score 27
  2. "claude seo skill" → blog-post (listicle), /blog/claude-seo-skills, supports /features/claude-code-seo-audit — score 54
  3. "claude-seo alternative" → comparison-page (alternative), /alternatives/claude-seo, supports /blog/claude-seo-skills — score 27
  4. "codex seo skill" → feature-page (capability), /features/codex-seo-skills, supports / — score 27
  5. "how to get cited by chatgpt" → blog-post (how-to), /blog/how-to-get-cited-by-chatgpt, supports / — score 24
  6. "how to use claude code for seo" → blog-post (how-to), /blog/claude-code-for-seo, supports /features/claude-code-seo-audit — score 18
  7. "seo for startups" → blog-post (how-to), /blog/seo-for-startups, supports /blog/claude-seo-skills — added by Mika over the score (learn, W2 fails the learn rule); angle: SEO with no budget, using free open-source skills
- [decision] Feature page first: the other pages link to it. Dropped "google search console mcp" (we ship no MCP; see Decisions).
- [research] Topic plan data: 43 keywords measured, 22 results pages read, 108 credits.
- [change] Skill list on the homepage: topic-plan, comparison-page, feature-page and use-case-page are now available, alongside setup, technical-audit and blog-post. aeo-seo-weekly is marked building.
- [research] IndexNow: the first production run (2026-11-20) returned HTTP 202. Ticked in site.md.

### 2026-11-20
- [research] Technical audit: overall C− (A D+, B D+, C A, D F). Report: research/audits/technical-audit-2026-11-20.html. Evidence: research/audits/2026-11-20/.
- [research] Search Console URL inspection: homepage "Submitted and indexed", Google's canonical matches ours.
- [decision] Add analytics (Vercel Web Analytics). The missing script wasn't on purpose (Mika, 2026-11-20).

### 2026-11-19
- [baseline] Search Console (sc-domain:aeo-seo-skills.com), 2026-10-20 to 2026-11-16: 0 impressions, 0 clicks. The site launched on 2026-11-19 (PR #2), so this is the true zero.
- [change] Created the OpenSEO project "AEO-SEO Skills" (US / English) and connected the Search Console property.
- [research] Live site check: sitemap index, robots.txt, `llms.txt`, JSON-LD (WebSite, Organization, SoftwareSourceCode, FAQPage), and canonical tags are all there. Missing: `og:image`, `llms-full.txt`, `.md` mirrors, RSS, IndexNow. These are for `aeo-seo-technical-audit`.
- [decision] Built this profile with `aeo-seo-setup`.
