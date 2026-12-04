---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-28 | company | home, about, product, solutions, trust, press, ROI calculator, English and Italian | curl -sL raw HTML, about 45 reads, llms.txt first | /pricing 404; the two press releases on Google Drive behind a sign-in |
| 2026-11-28 | company | funding press, founders' interviews, LinkedIn Top Startups list | Exa search and one fetch | GlobeNewswire Access Denied; Forbes 2025-05 a Cloudflare challenge; LinkedIn's list read for its first 7,000 characters only |
| 2026-11-28 | competitors | HireVue, SHL and TestGorilla sites, pricing, customers | curl -sL raw HTML, about 28 reads | hirevue.com/it, /fr and /de 403 to curl |
| 2026-11-28 | competitors | G2, Tracxn, European Purpose, reviews, funding | Exa search and one fetch | none |
| 2026-11-28 | audience | nine customer stories, the logo domains, privacy notices, job ads | curl -sL raw HTML, about 48 reads; Exa search; Firecrawl jobs search | Douglas, Moncler and Tecnomat 400 or 403; LinkedIn job ads not read |
| 2026-11-28 | narrative | claims, insights pages, awards, giveaways | curl -sL raw HTML, about 33 reads; Exa search and fetch | one page 403 |
| 2026-11-28 | narrative | Meta Ad Library and LinkedIn Ad Library | Chrome, Playwright held by another chat | the LinkedIn ad detail pages failed twice, so dates and payers not read |
| 2026-11-28 | audience deep | surveys, sector bodies, union documents, the Commission, the Garante, reviews | Firecrawl search and scrape; curl with pdftotext for two PDFs | EUR-Lex an empty file; Normattiva timed out; two Firecrawl PDF scrapes returned nothing; Reddit excerpts only |
| 2026-11-28 | voice | stylesheet, logo files, headlines, press page | curl -sL raw HTML and CSS, about 55 reads | no press kit; the press releases behind a Google sign-in |
| 2026-11-28 | voice | founders' and company LinkedIn posts | Exa search | the company page's cadence not read |
| _(none yet)_ | | | | |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
