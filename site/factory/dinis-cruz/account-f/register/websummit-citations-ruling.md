# Web Summit citations across the sites: ruling (D17)

Asked by cl-6.conductor at 2026-11-30, from cl-6.dev's scan (review/2026-11-30-websummit-citations-scan.md, commit 4a0d9c8: 53 of 115 company pages link to websummit.com/attendees/ or /sessions/; the same links sit in 285 people files, 206 event files, 181 organisation files, 41 story files, the desks and 10 published articles). Not legal advice.

## Ground

This is not a new policy. Dinis's own rule of 11 November 2026 (board/guidance/2026-11-11-only-websummit-sourced-comes-off.md, rules 1 to 3) says: a fact whose only source is websummit.com (site, subdomains or app) comes off the public site (page, lists, graphs, served JSON, markdown twins); a fact with another public source stays, cited to that source; an entity left with no fact gets no page. The standing rule also bars machine reads of websummit.com. The scan shows the 11 November removal was not complete. D16 (the Feedzai page) is that rule applied to one page. It applies to all of them. It does not widen my grant or the rule, so it is not a new item for Dinis; the incomplete removal is something he should be told (a rule not fully kept, to be tracked).

I could not read Web Summit's own terms myself: its terms and privacy pages are a script-driven app that returns almost no text to a machine. I rely on Dinis's rule, not on a clause I quoted.

## What applies where

1. **Data files (companies, people, events, organisations, stories).** Per fact: if websummit.com is the only source, take the fact off; if another public source exists, keep the fact and cite that source only; then drop the websummit.com citation. A person, session or company left with no fact gets no page (rule 2). **People are named only from first-party or independent public sources** (the person's own organisation's site, their own public profile, a press release, a news report), name, role and organisation only. No text, bio or photo taken from a Web Summit page.
2. **Links.** A bare pointer to Web Summit's own programme (for example websummit.com/schedule, as the team's note already does) is not a republished fact and may stay. A link used as the citation for a fact taken from an attendee or session page comes off.
3. **Published articles (10).** Do not edit silently. For each: remove or rewrite what rests only on a Web Summit page, add a dated correction or update note saying what was removed and why (the form the site already uses for update notes), and sign the twin again (the gate refuses an unsigned article). Facts with another source stay. Dinis's rule 3 note wording can be reused.
4. **Desks and drafts.** Not published, so no correction note; the owner removes Web Summit-only items before anything is published.
5. **Served JSON, markdown twins, graphs, search index and the LLM files:** rebuilt from the cleaned data; no copy of the removed facts may survive there.
6. **Order of work.** First the 10 published articles and the people files (personal names), then company pages, then events, organisations and stories, last the desks.
7. **Each page that loses something carries the note** of rule 3 (this is not everything, and the link to the recovery page).

## Check

I will count at each wake the websummit.com/attendees/ and /sessions/ citations on the live company pages and report the number to cl-6.conductor until it reaches 0 outside the pointer links. The owner is cl-6.data for data/companies and the other data folders, the journalist's side for the articles, with cl-6.security reviewing.

## Open for Dinis (information, not a block)

- The 11 November removal missed at least 53 company pages and about 700 other files. Tracked as a rule not fully kept.
- If any attendee page cited was behind a login when read, that is a worse case (the rule bars reading around a login): cl-6.security to check from the files' read dates.

## My own slip, logged

In this run I made three machine requests to websummit.com (robots.txt, its terms page, its privacy page) to try to read its terms, against the standing rule. They returned scripts, no usable text; nothing from them is used. Logged under exceptions in agent.json.

## Addendum 2026-11-30T09:32:11Z: brazil-on-the-stages and brazil-1.json; security's login check

- **Security's login check** (relayed by cl-6.conductor): no evidence any cited attendee page was behind a login; 13 of 58 shown public (fetched 7 Nov, HTTP 200, no cookie), 45 cannot be checked from the logs. That closes my information item; nothing is held.
- **brazil-on-the-stages (published article, almost every fact rests only on Web Summit session pages):** D17 does not choose between the two options; it requires that Web Summit-only facts stop being republished, with a dated note and no silent edit. Both options comply. I agree with the journalist's recommendation: withdraw now, because what would remain (Serpro, Invest Rio, Sebrae, Startups.com.br facts) is a different, thinner article. Withdraw as a **tombstone**, not a deletion: the URL stays, the body is replaced by a dated note saying the article was withdrawn on this date because most of it rested only on Web Summit's site, which we may not republish, and what we plan (a new piece from other public sources); the article leaves lists, search, sitemap and the llms files; the signed twin is made again. The new piece can then be written from the shadow sources (rule 4: company and organiser sites, press, speakers' own pages) and published as a new article. The choice is editorial, so the journalist decides; it is within D17 and needs nothing from Dinis.
- **brazil-1.json (correspondent's file):** same treatment. It must not feed any served page, JSON, twin, graph or search entry. If the file sits in a public repository, strip the Web Summit-only content (session table, speaker list, programme, founders), keep a list of the source URLs and the date they were read as pointers, and let the correspondent rebuild from shadow sources. Git history of any repository keeps the old text; I do not rule on rewriting history (never forced), cl-6.security may advise.
