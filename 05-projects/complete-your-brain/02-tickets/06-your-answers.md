---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/01-identity/identity.md]]

- [ ] Is the team over 50 people across Milan, Berlin and London, as the about page says?
- [ ] Is €9M the total raised, against the €8.3M the funding press adds up?

### [[01-foundations/01-identity/problem.md]]

- [ ] Does the home's "35% of hires fail within 18 months" come from a study you can name?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Does Simone Patera own sales and partnerships, as we read from his career?

### [[01-foundations/03-offer/offerings.md]]

- [ ] Is Skillvue Decide sold as a product of its own, though it has no page?

### [[01-foundations/03-offer/packaging.md]]

- [ ] Does every customer start with a pilot on one talent decision before the annual licence?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is the licence priced on the people assessed per year, as two third parties say?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Is UniCredit a customer, as llms.txt says, though no story names it?
- [ ] Is Douglas the beauty retailer that mapped 2,200 people across 370+ stores?

### [[01-foundations/02-audience/02-segments/03-skills-mapped-before-the-spend.md]]

- [ ] Has a customer other than Fidia bought Skillvue to map skills before a training budget?

### [[01-foundations/02-audience/01-icp/exclusion-rules.md]]

- [ ] Is 900 employees, Europ Assistance's size, the smallest company you would sell to?

### [[01-foundations/02-audience/03-archetypes/buying-committee.md]]

- [ ] Do the employee representatives review a pilot before employees are assessed?

### [[02-wiki/04-revenue-operations/01-context/02-scoring/account-scoring.md]]

- [ ] Is a competency model named in an account's job ads the strongest sign of fit?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Is the validation study against human experts published, so a buyer can read it?
- [ ] Is the ManpowerGroup proof of concept won at VivaTech running in one of its markets?

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [ ] Would you assess one week's applicants for one role for free, as a first step?

### [[02-wiki/01-product-marketing/01-context/02-personas/head-of-talent-acquisition/profile.md]]

- [ ] Head of talent acquisition is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/head-of-talent-management/profile.md]]

- [ ] Head of talent management and L&D is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/hr-director/profile.md]]

- [ ] HR director is our reading of who buys: is it right, and what would you change?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
