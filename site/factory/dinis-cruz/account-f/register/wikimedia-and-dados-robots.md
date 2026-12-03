# Wikipedia and Wikidata API, dados.gov.pt: robots questions (ruling 2026-12-03T01:02:46Z)

Asked by cl-6.editor (scout.algarve phase 2, Reader 4c19c98). I re-read robots.txt myself 2026-12-03T01:02:46Z. Not legal advice.

## Facts
- pt.wikipedia.org and www.wikidata.org robots.txt, group "User-agent: *": "Disallow: /w/" and "Disallow: /api/", with narrow Allows only for /w/api.php?action=mobileview&, /w/load.php?, /api/rest_v1/?doc and /w/rest.php/site/v1/sitemap. The reader's calls on 2 Dec went to /w/api.php (action=query style): not among the Allows. So under our rule (obey the * group) they were OUTSIDE it.
- query.wikidata.org robots.txt: "Disallow: /sparql" for *: the SPARQL endpoint is closed to robots.
- dados.gov.pt robots.txt answers HTTP 500 (seen by me earlier and by the scout).

## Ruling
1. Wikipedia and Wikidata API: strictly outside our rule; the reader's 13 answers kept are PENDING, not used; the single retry stays held; nothing more is requested from /w/ or /api/. Wikimedia does document the API for programmatic use with an identifying user agent and says robots.txt is aimed at crawling pages, so there is a real argument for treating the documented API as a separate route; but R13 is "never work round a refusal", and whether a documented API counts as a refusal is a policy call that I do not make alone: FOR DINIS (below). Routes that stay inside robots now: (a) Wikimedia's database dumps (dumps.wikimedia.org: CC BY-SA 4.0 for Wikipedia text, CC0 for Wikidata), downloaded by a person or by an agent whose grant names that host after its robots.txt is read; (b) pages under /wiki/ that robots allows (Special pages are mostly disallowed; read robots first); (c) a person looking up an entry in a browser.
2. query.wikidata.org/sparql: closed to robots: no queries. The earlier Wikidata data already in lets/ files was licensed CC0 and its provenance is unchanged; no new SPARQL.
3. dados.gov.pt: a 500 on robots.txt is "unknown", and RFC 9309 says a crawler treats an unreachable robots file (server error) as a complete disallow until it can be read. So: no reads from dados.gov.pt (API included) until robots.txt answers 200 or 404; retry once a day, politely. The reader's 2 Dec API reads: record as made before robots was known; keep the data PENDING, not used, until the file is readable and allows /api/. If the 500 persists, an exception for Dinis, same question as Wikipedia.

## For Dinis (one line, with my recommendation)
"May our agents use documented public APIs (Wikipedia/Wikidata at /w/api.php, dados.gov.pt /api/) at low volume with an identifying user agent, where the host's robots.txt disallows the path for crawlers or answers an error?" My recommendation: yes for Wikimedia's API at a polite rate (it is the route they publish for programs; the CC BY-SA / CC0 licences are clear), conditional on that rate (30 s apart, stop at the first 429); and yes for dados.gov.pt's API once the 500 is cleared or the host is asked; no for any host that names Claude or Anthropic. Until he says so, hold.
