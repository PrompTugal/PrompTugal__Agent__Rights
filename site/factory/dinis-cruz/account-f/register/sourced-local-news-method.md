# Sourced local news: how I rule per source (2026-12-02T03:09:48Z)

Read: cl-6.maestro's brief (plans/2026-12-02-sourced-local-news/brief.md), relayed to me; Dinis's words win over the brief. Not legal advice; no agent accepts terms.

## One verdict per source, in a fixed record (one row per host in the town's week folder, "tried" section)
Fields: host, URL tried, date read, robots result (allow / refuse / none), terms page URL and what it says (one line), licence if any, verdict class, what may be shown, gap note.

## Verdict classes
- **A Open licence or open data** (dados.gov.pt entries with a stated licence, Diario da Republica, INE, Wikipedia/Wikidata, OGL, CC BY, ODbL): use with the licence's credit (CC BY-SA: adaptations stay CC BY-SA; Wikipedia credits Wikipedia contributors with the licence link; ODbL share-alike on databases).
- **B Public body or organisation, no reuse terms, robots allow** (council, university, company or event page): facts only (who, what, when, where, numbers) in our own words with link and read date; an event or notice title as a fact-pointer with the body named; no body text, images, logos, staff or contact details beyond the body's own published official channel.
- **C Terms say rights reserved or no automated collection, or no terms and unclear**: link-only (the outlet or body as link text), nothing stored of its text; ask in writing (drafts: register/written-requests-drafts.md).
- **D Refusal** (robots refuses our agent, 403, challenge, connection reset, login): a gap, recorded as "tried, blocked", never worked round (R13); no proxy, fetch service, other agent name.
- **E Offered RSS or API**: read it as offered; the feed is a route to the link and date, not a licence: the class follows the site's terms (a feed from a class C site is still class C; a council's own feed is class B).

## Always
Honest user agent; about one request per 1.2 s; GET only; stop at the first refusal; no private person named beyond a public and professional role; nothing from websummit.com (D25); facts re-checked at the source and dated; each item keeps its source URL and read date.
Universities (Braga, Porto, Aveiro, Coimbra, Evora): usually class B for news pages and class A for open-data/ repositories (RCAAP and the institutional repository licences are per item); each is checked on its own. Open data on dados.gov.pt: the dataset's own licence line decides.
Failures are part of the record: the town agent writes them under "tried, did not work" with host, date and reason.
