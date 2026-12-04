# Customer evidence

The rules for Step 3. A use-case page is a claim that a kind of buyer exists, has a specific problem, and gets it fixed by the product. Evidence is what makes that claim true. Without it, the page is a guess about a market, and any language model could write the same guess.

## What counts as evidence

| Source | Where it usually lives | Private or public |
|---|---|---|
| Sales and discovery calls | A meeting-notes or call-recording tool, a folder of call notes | Private |
| Customer interviews and onboarding calls | The same, or a research folder | Private |
| Support tickets and emails | The support inbox or helpdesk | Private |
| Sales notes and lost-deal reasons | The CRM | Private |
| Signup or onboarding answers ("what are you building?") | The product database or a form tool | Private |
| Reviews of the product | Public review sites | Public |
| Forum and community threads | `user-questions.md`, then Reddit, Hacker News, niche communities | Public |

The profile says where the private sources live (see "Where to look" below). Use whatever tools the user has connected to read them. If a source can't be opened, ask the user to paste or export what's relevant. Never invent a call, a ticket or a quote.

**Not evidence:** a market-size report, a competitor's use-case page, a guess about what "companies like this" need, the product team's wish for a market. These can shape the search angle. They never supply a problem on the page.

## Where to look

1. The profile's `README.md`: a row in "Read when the task needs it" or "Files that live somewhere else" that points at customer calls, tickets, CRM notes or interviews.
2. `experience-bank.md`: `story` and `quote` entries about this kind of customer.
3. `user-questions.md`: public threads from people who match this buyer.
4. If the profile names no private source, ask the user once: "Where do your customer calls, tickets or sales notes live?" Offer to add the answer as a row in the profile's `README.md` so the next run doesn't ask.

## What to pull from each source

For every call, ticket or thread that fits the buyer, record one row:

| Field | What to write |
|---|---|
| ID | `E1`, `E2`… Never a person's or company's name |
| Source type | call, interview, ticket, CRM note, review, thread |
| Date | YYYY-MM-DD |
| Pointer | Where the team can find it again: a note title, ticket number or URL. Public threads get their full URL |
| Buyer fit | The kind of company and the role, in generic terms ("ops lead at a 20-person property manager") |
| What they tried | What they used or built before, and what it cost them |
| Pain, in their words | The short phrases they actually used ("we chase every tenant by hand"). Phrases, not paragraphs. No identifying details |
| Asked about | The product capabilities they asked about or needed |
| Strength | `strong`: a blocker they were already spending time or money on. `medium`: a real cost they live with. `weak`: interest without a cost |

**Fit is the buyer, not the topic.** A call about the same feature from a different kind of company doesn't count toward this page. It may belong on a feature page.

## Reading the evidence

- **Count independent sources.** Two tickets from the same company are one source. The rough bar is **3 or more independent fitting sources, at least one `strong`**. Below that, the page is thin. Say so at the gate: building it anyway is the user's call, never the default.
- **Rank the pains by the evidence,** most repeated and most costly first. That order becomes the order of the problems on the page, not the order of the product's features.
- **Look past the first complaint.** Buyers often open with the obvious pain ("it was hard to set up") while the costly one comes later in the conversation ("it keeps breaking and nobody owns it"). The costly one leads.
- **Keep their vocabulary.** The words a buyer uses for themselves and their problem become the headline, the problem lines and the target query. If buyers say "property manager" and the team says "real-estate vertical", the page says "property manager".
- **Capabilities come from what they asked about,** then get checked against the fact sources. A capability nobody asked about doesn't go on this page.
- **Contradictions are findings.** If evidence shows the buyer needs something the product doesn't do, note it for the user. The page doesn't paper over it.

## Privacy and permission

- **Private evidence shapes the copy. It isn't quoted.** Calls, tickets and CRM notes tell you which problems to write about and in which words. The page states those problems in its own sentences.
- **A customer quote goes on the page in one of two ways:**
  - **Attributed,** with the customer's approval, recorded as an `approved` `quote` entry in `experience-bank.md` (who agreed, and when).
  - **Anonymized** ("an operations lead at a property management company"), when the user approves it and nothing in it identifies the person or company: no name, and no mix of role, size, location or detail that points to one company. Add it to `experience-bank.md` as a `pending` `quote` entry marked `anonymized`. Only the user changes it to `approved`.

  Otherwise rewrite it as a problem line with no attribution. When unsure, don't quote.
- **No customer or prospect names, logos or counts** unless an approved experience-bank entry or `product.md` → "Proof you can cite" allows it. "Teams like yours" is fine. "Used by 40 property managers" needs a source.
- **Public quotes** (forum threads, public reviews) follow the blog rules: a working link to the exact post, words matching exactly, no personal handles unless the attribution line needs one.
- **The research report stays anonymized.** It lives in the profile, which may be in a shared or public repo. Use the IDs, generic buyer descriptions and pointers above. No names, emails, phone numbers or deal values.

## When evidence and the profile disagree

- The buyer isn't in `product.md` → "Who it's for", or appears in "Who it isn't for": stop. A page for a buyer the product doesn't serve attracts signups it can't keep. The user can change `product.md`; the skill doesn't.
- The evidence says this buyer is a real segment the profile doesn't mention: tell the user, and suggest adding it to "Who it's for" before building.
