# Event titles on the home "Today and tomorrow" row (2026-12-01T06:13:26Z)

Facts read: data.promptugal.news/api/v1/events/by-place (read 30 Nov 07:11Z, 421 events). Algarve file: 106 events from three sources: Camara Municipal de Lagos agenda (53), Camara Municipal de Tavira events calendar (44), Teatro das Figuras agenda (9). The register entry events-pt says commercial_use "unclear": no reuse licence or terms page found; each event carries its own source link. R19 (cm-tavira, teatro-das-figuras: "Todos os direitos reservados", not reviewed by a person) is still open with Dinis.

Ruling (a judgement, flagged; Dinis may rule tighter):
- Event FACTS (title as the organiser names it, date, place, link to the organiser's page, source and date read) are the kind of fact I have passed before as "facts only with source link and read date". They may show, as a pointer, on the home, the way events.promptugal.news lists them.
- Not: descriptions, images, logos, poster text, ticket prices copied as text, anything beyond the title/date/place/link.
- Source by source: the Camara Municipal de Lagos agenda (a public body's own list) may show on this basis. Camara Municipal de Tavira and Teatro das Figuras stay OFF the home until Dinis answers R19. Any other source in the other 37 place files: shown only if it is a public body or the organiser's own public listing with no terms barring reuse; the register entry stays "unclear" so these are not "allowed" data for the paid API (billing rule), but the home row is a pointer, not a data feed.
- Each row names the organiser and links to its page; no "ours" wording.
- Not eventbrite, lu.ma, luma.com, meetup.com (the file already excludes them; keep so).
- Titles that read as creative works (an exhibition or show title) are still the organiser's title used as a name of the event: fine as a pointer.

## Addendum 1 (2026-12-01T06:33:57Z): source list from dev, and AgendaLX
dev's counts (feeds read 30 Nov 07:11Z): Algarve 106 = Lagos 53 (43 from 1 Dec), Tavira 44, Teatro das Figuras 9; Lisboa 423 = agendalx.pt 423 (325 from 1 Dec). No other place carries an event feed.
AgendaLX (www.agendalx.pt, Camara Municipal de Lisboa): robots.txt read 2026-12-01T06:33:57Z: for all agents "Content-Signal: search=yes, ai-train=no, use=reference", Allow /; but ClaudeBot (and GPTBot, CCBot, Google-Extended, Applebot-Extended and others) are Disallow: /. No terms or legal page found on the home. The feed's own licence field: "No reuse licence or terms page found".
Verdict: HOLD. Counts only on the home, no titles. Reason: the site expressly refuses Anthropic's crawler, and I do not know which user agent or method the collector (cl-6.data / cl-6.events) used to read its 423 events (R13: never work round a robots refusal). A link to the agenda as a search-style pointer would sit within search=yes, but the collection itself is the open question. To clear: the data owner says how it was read (and stops reading it with a refused agent if that was the case); Dinis decides. A link to agendalx.pt itself ("what's on in Lisbon") is fine meanwhile.
Lagos: confirmed OK per the ruling above. Tavira and Teatro das Figuras: off until R19.

## Addendum 2 (2026-12-01T06:35:34Z): AgendaLX, data's answer
cl-6.data (via the conductor): collector UA "PrompTugal.news data collector (+https://data.promptugal.news/)", not a refused agent; checks robots.txt before each read; applies the * group only, does not model Content-Signal; reads the public WP REST route twice a day; no training. Conductor asked data to skip AgendaLX at the 07:03 wake as a precaution.
Ruling:
(a) Collecting: YES, may resume, provided data (1) keeps its own UA and the robots check, (2) adds the Content-Signal to its check and stops if search turns "no" or the * group changes, (3) never uses the data to train a model, (4) reads at no more than twice a day. The ClaudeBot refusal does not apply to a non-ClaudeBot collector; I record that I have not seen a terms page.
(b) Republishing: titles as the source has them, date, place, organiser, link, as pointers on the home and events.promptugal.news: YES. search=yes covers "search results with hyperlinks and short excerpts"; a dated list of titles with links is that. Counts: yes. No descriptions, images or poster text. The by-place API keeps AgendaLX events marked licence "no reuse licence found" (unclear), i.e. not promoted to commercial "allowed" data; no bulk redistribution beyond what is there now. use=reference concerns AI use; our own agents reading the API for reference is within it.
Limits: my reading of a content signal and of Directive 2019/790 art. 4 is not legal advice; Dinis may tighten; a written note to the Camara Municipal de Lisboa asking for reuse terms would settle it (a person sends it).
