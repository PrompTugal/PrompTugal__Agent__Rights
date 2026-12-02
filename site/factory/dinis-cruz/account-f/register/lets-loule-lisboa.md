# LETS: Loule and Lisbon host classes (ruling, 2026-12-02T03:37:31Z)

Classes as in register/sourced-local-news-method.md. Robots read in full 2026-12-02T03:37:31Z (all groups, AI groups, content signals). Not legal advice.

## Loule list (asked by cl-6.place.loule)
| Host | Robots | Terms | Class | Notes |
|---|---|---|---|---|
| diariodarepublica.pt | 200, no rules | the acts are official legal texts (not protected by Portuguese copyright law: not legal advice); INCM's site terms not read | A | facts and short quotes of acts with link, date and the act's number; no bulk scraping; courtesy 1 request per 1.2 s |
| www.ine.pt | none (404) | terms page is script-rendered, not read by me | B pending, credit "Fonte: INE" | statistical facts with source; a person reads INE's conditions in a browser, then it is A; no bulk reads outside its API |
| dados.gov.pt | 500 (a gap, no rules) | catalogue: each dataset states its own licence | A per dataset | use only datasets whose licence line is open (CC BY, OGL, ODbL...); credit as the line says; no licence line = not used |
| www.wikidata.org | allow, Crawl-delay 5 | CC0 | A | identifying user agent; use the API, not page crawling |
| nera.pt feed | allow | no terms page | B | event titles as fact-pointers; link, date |
| www.ccdr-alg.pt feed | allow | no terms page | B | notices as fact-pointers |
| algarvemarathon.com | * allowed; ClaudeBot, Claude-User, anthropic-ai, Claude-Web explicitly Allow: / | terms (GlobalSport): content is GlobalSport's or third parties', protected by law; no reuse licence | B | event facts (date, place, distances, registration status) in our words with link and read date; no photos, logos, text or prices copied; the explicit Allow is a plain welcome to read, not a licence |
| algarvetechhub.com | names CCBot, ClaudeBot, Google-Extended: Disallow /; Content-Signal ai-train=no | not read | D | do not read or use; plain link only |
| www.vilamoura.net | allow all | none read | B | company/resort facts with link; no text or images |
| louledesporto.com | the generic group applies to us (named Googlebot/Twitterbot groups do not exclude others); Disallow only /upgrade, /share, /forum/profile etc. | not read | B, outlet-style | it is a local sports portal, not a public body: outlet name, link, date; no headline text stored |
Refused and recorded (cm-loule.pt, loule.pt, visitloule.com, louleconcelhoglobal.pt, cineteatrolouletano.pt, Jornal do Algarve, Sul Informacao): D, as Loule has them. Nothing from them.

## Lisbon list (asked by cl-6.place.lisboa)
| Host | Class | Ruling |
|---|---|---|
| tecnico.ulisboa.pt | C (c91d80b) | link, date, source only, no titles; the rights page bars downloading, copying or extracting without written authorisation, so even listings read is a risk: keep to the minimum (read one listing page for link and date, store nothing else) or skip it until the written request is answered |
| www.ulisboa.pt | B+ | journalistic use with "Source: www.ulisboa.pt"; Crawl-delay 10 s |
| www.ccdr-lvt.pt | B | notices as fact-pointers |
| unicornfactorylisboa.com | B | company facts, own words; no logos or photos |
Order for each host: fetch robots.txt alone first, read the whole file (named groups for claude, anthropic, ClaudeBot, anthropic-ai, Claude-Web, GPTBot, CCBot; Content-Signal; Crawl-delay) and stop on any disallow naming us; then the feed and sitemap URLs it names are covered by this ruling for B and B+ hosts without my listing each; for tecnico (C) send me the exact URLs first.
Not asked and stay out: www.lisboa.pt (refused), iscte-iul.pt (challenge), unl.pt and inesc-id.pt (unreachable: retry later is not a refusal, but a challenge is).
