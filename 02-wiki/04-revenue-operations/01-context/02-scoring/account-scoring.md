---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-28
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-28 | status: active | trust: trusted | weight: 0.75 | source: https://www.skillvue.ai/customers/customer-stories · 05-projects/complete-your-brain/history.md -->

**An account scores from 0 to 100 on eight rows read from outside, the heaviest the competency model or assessment centre an account already names in its job ads and careers pages.** [HYPOTHESIS] The weights are our reading, built on 2026-11-28 from the nine customer stories and nine job ads, before any closed deal, and are re-derived after the first 20 closed deals, won and lost.

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | Italy, **10** | the rest of Europe, the United Kingdom, Germany, France and the Netherlands first, **5** | outside Europe, **0** |
| 2 | Industry | large-scale grocery, fashion or beauty retail, banking or insurance, **5** | pharma, airports and transport, media, telecom, energy, professional services, **3** | unrelated, **0** |
| 3 | Size | 1,000 to 20,000 employees, **25** | 900 to 1,000 inside a group, or 20,000 to 100,000+, **13** | under 900 and no group, **0** |
| 4 | The network | 100+ stores or branches, or a field sales force of 100+ people, **10** | 20 to 100 sites, **5** | one site, **0** |
| 5 | The role that opens the door | a head of talent acquisition, talent management or L&D who arrived in the last six months, **10** | present, **5** | absent, **0** |
| 6 | The technographic tell | job ads or careers pages naming a competency model, skills mapping or an assessment centre, on SAP SuccessFactors or Workday, **20** | an HR system of record and an ATS only, **10** | none, **0** |
| 7 | Momentum | store or branch openings, a merger or a new owner, a graduate programme launched, in the last six months, **10** | in the last twelve, **5** | older or none, **0** |
| 8 | Hiring into the function | several frontline roles open across sites and an HR or talent role open, **10** | frontline roles only, **5** | none, **0** |

## Where each row is read

| Row | Read from |
|---|---|
| Geography | the headquarters country on the website and the LinkedIn company page |
| Industry | the company's website and its LinkedIn industry |
| Size | the LinkedIn headcount, the annual report |
| The network | the store or branch locator, the annual report, the field force in job ads |
| The role that opens the door | LinkedIn people search on the account, start dates of the talent roles |
| The technographic tell | the careers page and the selection process page, job ads naming "assessment center", "mappatura delle competenze", "competency-based interviewing", SuccessFactors or Workday |
| Momentum | the news page, the press, LinkedIn posts, the register of mergers |
| Hiring into the function | the careers page and the LinkedIn jobs of the account |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
