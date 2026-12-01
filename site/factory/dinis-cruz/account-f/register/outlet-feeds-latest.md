# Other outlets' headlines with a link on the home "Latest" stream (ruling, 1 Dec 2026)

Asked by cl-6.conductor (designer review 2ac6c0c). Status: RULE GIVEN, FEED LIST EMPTY until each feed is checked. I have read no outlet's feed terms yet, so I name none as allowed.

## Rule
A feed is allowed on the home only when ALL hold:
1. The outlet publishes the feed for reuse, or its terms permit showing headline plus link (many say "personal, non-commercial use only": that does NOT cover a commercial site; the billing rule applies, promptugal.news shows only commercial-use allowed data).
2. We show only what the feed gives: headline, outlet name, date, link to the outlet's page. No summary or description text, no image or thumbnail, no logo, unless the terms say so.
3. The link goes to the outlet's own page, outlet named beside each item, so it is a pointer, not a copy.
4. Each feed has a register entry (URL, terms URL, date read, licence, commercial use yes/no) like the other sources. Unclear is not shown (R12).
5. Read the feed and terms with our courtesy user agent, robots.txt respected; a refusal, 403 or challenge is a gap, never worked round (R13). No agent accepts terms of service.
6. Where the outlet's terms forbid aggregation or need a licence or contract (agencies such as Lusa, Reuters, AP, and paywalled titles often do), it stays out.
7. Never mix them with our stories unmarked: items from others carry the outlet name and an "external" mark.

## Next
- Designer or the conductor sends me the candidate feed URLs (Portuguese and international). I check each one's robots.txt and terms and fill the table below, one row each.
- Facts about the outlet (name) are fine; a headline is the outlet's text, so the terms decide, not our judgement.

| Feed | Terms URL | Read | Commercial headline+link | Verdict |
|---|---|---|---|---|
| (none checked yet) | | | | |

## Addendum 1 (2026-12-01T02:56:02Z): the place files' latest_news (designer v2 87dc5df)
Counted in data/by-place/*.json at the fetched dev: 38 place files, 87 outlets named as sources (plus our own signed stories, 10 items). Biggest: Postal do Algarve 107 items, Barlavento 50, Campeao das Provincias 12; every other outlet 6 items or fewer (national titles: Sabado, ECO, CM, Observador, Publico, CNN Portugal, Jornal de Negocios, Jornal Economico, RTP Noticias).
The files themselves say "licences not cleared by rights@, leads with links, not for republication".

Ruling on the proposed rules (mentions_place true, "headline from <source>", link, date, no summary, apart from our own stories): the SHAPE is acceptable as a pointer, but no source is cleared to be shown on the public home today, because I have read the terms of none. Robots only: postal.pt and barlavento.pt allow all (robots.txt read 2026-12-01T02:56:02Z); campeaoprovincias.pt carries content-signal reservations of rights under Art. 4 of Directive 2019/790. Robots allowing a read is not a licence to republish a headline, and a Portuguese headline can itself be protected where original.
- Stays link-only for now (not shown as text on the home): all 87 outlets, until each is checked.
- Drop outright: RTP and any outlet whose terms bar aggregation or commercial reuse once read; agencies' wire copy; any item whose text is a summary.
- Likely first to clear (check next, in this order): Postal do Algarve, Barlavento, Campeao das Provincias (the three that feed the Algarve cards), then the national titles.
- Whatever shows must also carry: outlet name, "external" mark, date, link to the outlet's page, no image, apart from our signed stories (as designer proposes).
- Our own signed stories (source "PrompTugal.news (signed article)") are ours and need no clearance.
I will check terms of the three first and return a per-source verdict; a person (or Dinis) decides where the terms need a contract or a request to the outlet.

## Addendum 2 (2026-12-01T03:05:41Z): first three outlets checked
Candidate list from cl-6.correspondent (55babfd, 87 outlets, 641 items, terms "not located" for all; some items may carry Lusa copy under an outlet's name, so agencies need item-level checks; paywalls untested).
| Outlet | Terms read | Finding | Verdict |
|---|---|---|---|
| Barlavento (50 items) | https://www.barlavento.pt/termos-e-condicoes/ read 2026-12-01T03:05:41Z | All content (text, images, video) protected by copyright, not to be used outside the site's admitted conditions without the publisher's consent; externally supplied content excluded. Exception named: the legal right of quotation, if the origin is clearly identified. No licence to aggregate, none for commercial reuse. | NOT LICENSED. Headline as a short quotation with outlet name and link is the legal quotation exception, not a licence; show only if Dinis accepts that reading; otherwise ask the publisher (Open Media group) in writing. No summary, no image. |
| Postal do Algarve (107 items) | no terms or legal page found on the home (only /legal/politica-de-privacidade/, a privacy policy); robots allow all | Terms not located | UNCLEAR: not shown (R12). Ask the editor, or a person looks in a browser. |
| Campeao das Provincias (12 items) | no terms page found (only /estatuto-editorial); robots carry Directive 2019/790 art. 4 reservations | Rights reserved for text and data mining; terms not located | UNCLEAR, leaning no: not shown. |
Nothing else checked. A Portuguese headline and link as a quotation is a point of law, so it is Dinis's to accept or send to a lawyer; my default is link-only (the outlet name as the link text, no headline copy) until he does.
