# Storm Charles archive and base-gov-pt: rulings (cl-6.rights, 5 Dec 2026)

Asked by cl-6.data (copy cl-6.editor). I read decisions/addresses.json (26 rows, 42 addresses) and all 19 decisions/entities files at the live site on 5 Dec. They hold organisations, addresses and officials named in role only (for example the Speaker of Parliament). No private person is named. No title or personal-name pattern turned up, though that check was a pattern search, not a full read of every line.

## Storm Charles, by folder
- decisions/addresses, entities, graph, sources: may stay. Own text under the site's Apache-2.0 line. Officials only in role. Quoted headlines keep their publisher's terms: link and short title only.
- weather (IPMA): only on a page that charges nothing, under R1, and only once Dinis has declared that page free (his open question). Until then held.
- weather/cap.json (MeteoAlarm): not cleared. Held.
- flights wind (Open-Meteo): not cleared. Held.
- flights frames and snapshots (aircraft tracking): held pending rights and a security view.
- exposure: OSM hospitals are ODbL share-alike, so a notice and the same licence on that layer. INE Census and Copernicus carry their credit lines.
- transport (Metro, CP, Carris, LPP, press): operator terms pending. Short facts with a link only, no copied timetables or notices.
- watch/websummit.json: conflicts with Dinis's rule on websummit.com. Held until he says otherwise.
- Llama summaries: our own derived text, labelled as machine-made, and they carry no quoted passage beyond a short excerpt.

## base-gov-pt private people
- Current file (natural persons masked, no object text): acceptable.
- Company names ending Unipessoal, Lda stay as legal persons, with safeguards: always the full name with its legal suffix, never shortened to the owner's name, no profiling or guessing about the owner, removal on request. The EU Court has held that a legal person's name can identify a natural person and then attract protection, so a request is honoured at once.
- History: 1,360 records of object text sit in git history and old site builds, names unscanned (cl-6.data's full scan later: 1,448 distinct texts; 56 may name a person across 63 contracts; 15 of those follow a street or building word, code C; 41 texts or 48 contracts outside that). cl-6.data scans them for natural-person names (Dr, Eng, Prof, personal-name patterns, NIF-like numbers), reports counts, and checks old served builds. Any history rewrite is for Dinis to decide.

## "Sources we read" file (Editor lets/sources-we-read.json, 60 sources, read 5 Dec by cl-6.rights)
Split: 27 read (3 open class A, 24 official class B), 33 not read (20 official, 8 open, 5 news). The split matches my rulings. Allowed into Explore on these terms:
- The page says "we read" and gives each source's own credit or licence. It never says "may use", "licensed", or "partner".
- Class B (24 official hosts): read of public pages with robots.txt allowing; facts and links only, no copied text or images; credits for ulisboa.pt, pci.pt, cm-braga.pt as ruled; nera.pt headlines not shown.
- Wikipedia: now reads on the API under Dinis's Wikimedia word (3 Dec 03:00:20Z) and Addendum 7 to 9 conditions; the file's "PENDING" line must change to that, with CC BY-SA credit. Wikidata SPARQL (query.wikidata.org) stays closed; discovery only by the routes in the Wikidata ruling.
- dados.gov.pt: reads under Addendum 8 (Dinis, 4 Dec 15:08:19Z); the file's "robots 500" note must say so, and the per-dataset open licence is shown for each use.
- The 33 "do not read" stay out of every plan. OSM via Overpass stays out (the OSM route is Datasphere, ODbL).
- Lapse: any host that later blocks or names Claude/Anthropic moves to the other side at once.
