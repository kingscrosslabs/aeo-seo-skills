# Verifying claims

A feature page makes promises a buyer will test on day one. Every claim on it traces to something that ships: the code, the product's own docs, or a fact the user confirmed. This file is how to check that, and how to keep the record.

"Fact sources" means the files and pages listed in `product.md` → "Where the true facts live". "Third-party facts" are claims about another company's platform (its API limits, its review process, its token rules).

## What counts as a claim

Anything a reader could check and find false:
- **Capabilities:** "schedules posts", "sends webhooks on payment", "supports carousels".
- **Coverage:** which platforms, formats, regions, languages, file types, plans.
- **Numbers:** limits, quotas, speeds, prices, counts, uptime.
- **Status:** live, beta, coming soon, deprecated.
- **Behavior:** "real-time", "automatic", "retries on failure", "no code needed".
- **Third-party facts:** what the platform requires, allows or limits.

Tone, framing and the buyer's pain aren't claims. "Chasing late invoices eats your week" needs no source. "Ledgerly sends reminders automatically" does.

## The claims ledger

Keep one table per page in the research report (`research/<slug>.md`). Every claim the page makes gets a row before it goes into the draft.

Example, for Ledgerly (a fictional invoicing API):

| Claim (as worded on the page) | Kind | Source | Checked | Status |
|---|---|---|---|---|
| Ledgerly retries failed webhooks for 72 hours | behavior | `src/webhooks/retry.ts:14`, `MAX_RETRY_HOURS = 72` | 2026-01-12 | backed |
| Invoices in 30 currencies | coverage | docs `/currencies`, the table has 30 rows | 2026-01-12 | backed |
| The payments platform requires a privacy policy URL before app review | third-party | the platform's official app-review docs, "Requirements" section | 2026-01-12 | backed |
| Reminders go out on the paid plans only | coverage | confirmed by the user | 2026-01-12 | confirmed |
| Setup takes under 10 minutes | number | none | — | unbacked: asked in the outline |

**Statuses:**
- `backed`: a fact source or official doc states it, and the source is recorded down to the file and line, or the doc URL and section.
- `confirmed`: the user confirmed it in this session. Record who and the date. Suggest adding it to a fact source so the next page doesn't have to ask.
- `unbacked`: no source. It never goes on the page as copy. It becomes a question in the outline, or a clearly marked `[placeholder]` in the draft.

The ledger is the ceiling for the page. If a sentence in the draft makes a claim that isn't a row, either add the row with its source or cut the sentence.

## How to check a claim against the code

Work from the fact sources `product.md` lists. Search them, then read what you find; a match alone proves nothing.

1. **Find the feature's name in the code.** Grep the fact sources (and the folders they live in) for the feature, the platform and its likely identifiers: `grep -rniE '<feature>|<platform>' <source folders>`. Try the singular, the plural, kebab-case and camelCase.
2. **Read the definition, not the call site.** Open the file where the thing is defined: the route or endpoint handler, the enum of supported values, the config constant, the feature flag. A list of supported formats is the enum, not a comment that mentions three of them.
3. **Check the status flag.** If the fact sources mark features or integrations as live, beta or coming soon, read that flag for this subject. Beta and coming soon are stated as such on the page, or not at all.
4. **Check plan gating.** If the capability depends on a plan or tier, find where that's enforced and say which plan on the page.
5. **Check numbers at their definition.** Limits, quotas and timeouts come from the constant or config that sets them, not from a comment or an old doc. If the docs and the code disagree, the code wins, and the mismatch goes in "Needs your call".
6. **Record the source** as `path:line` and the identifier, so the next update can re-run the check in seconds.

If the code is in a repo you can't open, the product's public docs are the next source. If neither is available, ask.

## How to check a claim against the docs

- Open the specific doc page and find the sentence or table row that states it. Record the URL and the section heading.
- API reference pages beat guides; guides beat changelogs. A changelog proves something shipped once, not that it still works the same way.
- If the site generates its docs from the code (an OpenAPI spec, typed SDK), check the spec too.

## Third-party facts

Claims about another platform (its developer-app setup, review process, token lifetime, rate limits, supported formats):
- Come only from that platform's **official** developer docs or policy pages, fetched today. Record the URL and the date in the ledger.
- Never from a blog post, a forum answer or memory. Platforms change these often.
- Link the specific official doc page on the feature page when it helps the reader. That's not a competitor link, unless the platform also sells what the product sells; then name it and don't link it.
- Write them with their date in the research report, and without "today" or "currently" on the page.

## Claims that most often go wrong

| Draft says | Usually true | Fix |
|---|---|---|
| "all formats", "every platform" | a list, with gaps | Name the list |
| "real-time" | polling every few minutes | State the interval, or say "within minutes" if a source says so |
| "unlimited" | a high limit, or a fair-use policy | State the limit or leave it out |
| "automatic" | automatic after setup, or on some plans | Say what triggers it and on which plan |
| "works with <platform>" | some endpoints of it | Say which actions |
| a capability in present tense | beta or behind a flag | Mark it beta, or cut it |
| a number from another page on the site | outdated | Check the fact source; fix the other page too (flag it) |

## What never counts as a source

- Other marketing pages on the site, including the page you're updating. Copy drifts; that's how one wrong claim spreads to five pages.
- Sales decks, roadmaps, issue trackers and "we're about to ship it".
- What the agent remembers about the product or the platform.
- A competitor's description of the platform.

## Source notes on the page

If the page's format has a place for source notes (a header comment in the page's source file, a notes field), list each claim's source there in short form, with the dates of user confirmations. Otherwise the ledger in the research report is the record. Either way, the next person to update the page should be able to re-check every claim without asking.
