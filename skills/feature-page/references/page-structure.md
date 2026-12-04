# Page structure

What each part of a feature page does, and the rules for writing it. The site's own template (`site.md` → the Feature page row, "Copy this one") decides what the parts are called, their order and which ones exist. Map each part below onto the template's fields. If the template has no slot for a part, skip it or ask; never add raw HTML or one-off styling to make room.

"The product" means the site's product, as `product.md` names it. "The subject" means the integration or capability the page is about. The site's Decisions (in `aeo-seo-log.md`) win where they conflict with anything here.

## The two kinds

| | Integration page | Capability page |
|---|---|---|
| **About** | The product working with one named platform or tool | One thing the product does, across every platform it supports |
| **Typical query** | "<platform> api", "<platform> integration", "<product> <platform>", "connect <platform> to <x>" | "<capability> api", "<capability> software", "how to <capability> automatically" |
| **Reader** | Already uses the platform, wants it to do more, or is weighing building on its API directly | Has the job to do, is choosing how |
| **"Why" cards are about** | What working with the platform directly costs: its developer-app setup, review, auth and token rules, rate limits, maintenance | What doing the job without the product costs: building it, doing it by hand, stitching several tools |
| **Feature cards are** | The product's capabilities, restated for this platform, limited to what the platform supports | The capability's parts, with the platforms or tools each one covers |
| **Links to** | Capability pages for each feature card; sibling integration pages | Integration pages for each platform named; the docs for the capability |
| **Watch for** | A platform the fact sources mark coming soon or beta; features that work on other platforms but not this one | Lists of platforms by name, which go stale whenever an integration is added or removed |

## The parts

### Title, H1 and description

- **Title:** the target query near the front. Title plus the brand suffix from `site.md` stays at 60 characters or fewer. No year: feature pages are evergreen.
- **H1:** the subject in the words searchers use, with the product's name if it fits (for the fictional Ledgerly: "Ledgerly for <platform>", "Invoice reminder API"). It may differ from the title.
- **Description:** 110–160 characters, names the product and the subject, states one concrete thing the reader gets.

### Answer paragraph(s)

The text an AI engine quotes when someone asks about the subject. 1–4 short paragraphs right under the H1.
- The first sentence answers the target query outright and names the product and the subject. It makes sense lifted out of the page.
- Each paragraph states one checkable fact from the claims ledger. No pronoun that depends on earlier text.
- For an integration page: what the product does with the platform, in one sentence a stranger understands. For a capability page: what the capability is, and which platforms or tools it covers.

### "Why" cards

Usually three. Each names one cost the reader avoids by using the product, grounded in a real requirement:
- **Integration:** the platform's own requirements from its official docs (developer-app setup and review, token lifetimes and refresh, rate limits, a separate integration per account type). Each card cites its official doc in the ledger.
- **Capability:** what building or doing it without the product involves, from the fact sources and the experience bank.

A card title states the benefit in plain words; the body says the specific cost avoided. Never invent a cost the platform doesn't impose.

### Feature cards

One card per capability, restated for this subject. Each card is one ledger row (or a few).
- Only capabilities the fact sources show as live for this subject. A capability live on other platforms but not this one doesn't get a card here.
- Title: the capability's official name, used the same way on every page. Body: what it does here, with the concrete detail (the formats, the fields, the limit).
- Beta features, if the user wants them shown, say "beta" on the card.
- Link each card to its capability page (on integration pages) or its integration page (on capability pages), if that page is live.

### How it works

3–5 numbered steps from sign-up to the first result, taken from the docs' quick-start. If the product has an API and the template has a code slot, show one short sample:
- Copied from the docs or the site's existing code samples, or run against the product. Never written from memory.
- Uses the real endpoint, parameter and field names. A fenced block with a language tag.
- Placeholder credentials only.

### Limits (when the template allows)

What the subject doesn't do, stated plainly, from the fact sources: a platform's formats the product doesn't support, plan gating, a platform rule that applies regardless. Honest limits make the rest of the page more believable, and AI engines quote them when asked "can <product> do X". Never invent a limit, and never pad with one that doesn't matter.

### FAQs

3–6 questions people actually ask about the subject: autocomplete question forms and AI answers (OpenSEO doesn't return People Also Ask questions), user-questions.md, forums, and the questions the ledger raised.
- Question-phrased the way the reader types it. The first sentence of the answer answers it directly, in 40 words or fewer.
- Every answer is made of ledger claims.
- If the site keeps approved FAQ answers in a fact source and the template can pull one in by reference, reference it rather than copying the text, so the answer can't drift. Otherwise write the answer fresh for this page. Never paste another page's answer.
- Include the questions that probe limits ("Does <product> support <format> on <platform>?"). An honest "no" with the alternative is worth more than skipping it.

### Call to action

Match the site's CTA pattern (from the template). The button text names the next step for this reader ("Connect your <platform> account", "Read the <capability> docs"), not a generic "Get started" unless the template fixes it.

### Links

- **Internal:** at least 2, from the site's list of live pages: the related capability or integration pages, the docs for this subject, pricing. Root-relative.
- **Inbound:** 2–3 existing pages edited to link here: the capability page that lists this platform, the docs, a blog post on the subject, the navigation or footer group the template uses.
- **External:** the specific official doc page of the platform where the page cites it. Never a competitor's site.
- Never link a page that isn't live yet.

### Structured data

Check `site.md` → "What the site does automatically" first. If the site generates JSON-LD, don't hand-write it; confirm the new page gets it. Otherwise follow what the template page does. The usual set:
- `SoftwareApplication` (or `Product`) for the product, with only the properties the fact sources back. No ratings or prices that aren't sourced.
- `FAQPage` matching the visible FAQs word for word.
- `BreadcrumbList` matching the URL path.
- `Organization`, if the site doesn't add it site-wide.

### Source notes

If the template's source file has a header comment or notes field, list each claim's source there in short form, with any user confirmation and its date. See `verifying-claims.md`.

## Writing rules

- **One name per thing.** The platform's official API or product name, the same everywhere (for the fictional Ledgerly: "the Ledgerly Webhooks API", not "webhooks" in one card and "event hooks" in another). Use the product's official names for its own features.
- **Extractable.** Each card and FAQ answer survives being quoted alone. Names, not "it".
- **Specific.** Numbers, formats and named fields from the ledger beat adjectives. "Sends a reminder 3, 7 and 14 days after the due date" beats "smart reminders".
- **Short.** Card bodies of 1–2 sentences. Paragraphs of 2–3 sentences.
- **Evergreen.** No "today", "currently", "as of", "yet" or "new". Status words come only from the fact sources.
- **Voice** from `product.md`. Plain, specific, honest about limits. No hype words.
- **Competitors.** Feature pages describe the category, not competitors. A competitor's name appears only if the site's Decisions allow it. Never link one.
- **Unique copy.** Every card, answer paragraph and FAQ is written for this page. The answer paragraphs of sibling pages must not be the same sentences with the platform name swapped.
