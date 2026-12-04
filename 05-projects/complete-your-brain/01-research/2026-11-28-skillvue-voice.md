---
status: emergent
scope: company
description: "Skillvue voice evidence from 40 public sources"
last-reviewed: 2026-11-28
tags: [research, onboarding]
related: []
---

# Skillvue, voice from public sources

Fetched 2026-11-28, 40 sources (site pages by curl in English and Italian, the stylesheet, the logo files, 3 Exa searches over LinkedIn). The ad-library copy of the narrative variant was not yet written and is not used. No press kit exists (see Press kit). Where a source line holds a dash character, it is written here as a hyphen.

## 02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md

### Logo
- Mark: a lightbulb outline with an "S" cut into it, to the left of the wordmark "Skillvue" in a rounded geometric sans; on the Open Graph card it is white on black · observed · https://www.skillvue.ai/opengraph-image (1200x630 PNG, read 2026-11-28)
- Header logo file, for dark backgrounds: `https://www.skillvue.ai/logos/Skillvue_logo-on_dark.svg` (112x28 viewBox; wordmark `fill="white"`, mark filled with a linear gradient of three stops #4B4DF7, #FF6666, #FF8446) · observed · https://www.skillvue.ai/logos/Skillvue_logo-on_dark.svg
- Second logo file, footer: `https://www.skillvue.ai/logos/Skillvue_logo_solid_white.svg` (same shape; wordmark white, mark gradient stops #6769FF, #FF6550, #FFB74B) · observed · https://www.skillvue.ai/logos/Skillvue_logo_solid_white.svg
- Product sub-logos: `/logos/skillvue-map-logo.svg`, `/logos/skillvue-assess-logo.svg`, `/logos/skillvue-decide-logo.svg`; the Map one holds #4B4DF7, #FF4704 and gradient stops #FF6E39 and #FF8446 · observed · https://www.skillvue.ai/logos/skillvue-map-logo.svg
- Favicon: a black rounded square with the white mark · observed · https://www.skillvue.ai/favicon.svg ; app icons `/web-app-manifest-192x192.png` and `/web-app-manifest-512x512.png`, the 512 one is the `logo` of the Organization schema · observed · https://www.skillvue.ai/
- No dark-on-light logo file is linked from the site; both files are built for dark backgrounds.

### Colours
Counted in the compiled stylesheet `https://www.skillvue.ai/_next/static/immutable/chunks/29ooxu1rioshc.css` (132,496 characters, 2026-11-28), hex values by frequency:
| Hex | Count in the stylesheet | Where it shows |
|---|---|---|
| #4b4df7 | 56 | brand indigo; `theme-color` meta and manifest `theme_color` "#4B4DF7"; hard-coded `text-[#4B4DF7]` 16 times and `bg-[#4B4DF7]` 9 times in the home HTML |
| #121212 | 56 | text black; borders at 20 to 80 per cent alpha |
| #6366f8 | 16 | lighter indigo, hover and rings |
| #0d0d0d | 14 | near-black surfaces |
| #1a1a2e | 11 | deep navy text; also `--chart-3` |
| #e5e7eb | 9 | grey border |
| #3133e7 | 9 | darker indigo, the pressed and hover state (3 `bg-`, 10 `text-` in the home HTML) |
| #ff5656 | 7 | coral, in gradients |
| #f7f7f7 | 7 | light grey surface (9 `bg-[#f7f7f7]` in the home HTML) |
| #8385ff | 6 | light indigo |
| #ff9b46 | 6 | amber in the background glow gradients |
| #ff5f24 | 4 | the orange accent token, `--accent: 16 100% 57%` |
| #040404 | 2 | the page background of the dark home, set on `body` |
Other values below 5 uses: #ff9a9a, #ffaf64, #fdf1ea, #f8ddc9 (peach tints), #e1e2ff, #d9daff, #a9aaff (indigo tints), #16a34a, #ef4444 (status green and red). · observed · the stylesheet above
- Text greys in the home HTML: #4B4B4B (26 uses), #707070 (13) · observed · https://www.skillvue.ai/
- Light theme tokens in `:root`: `--primary: 239 91% 63%` (computes to #4B4DF7), `--accent: 16 100% 57%` (about #FF5F24), `--foreground: 0 0% 5%`, `--background: 240 17% 98%`, `--chart-1: 239 91% 63%`, `--chart-2: 16 100% 57%`, `--chart-3: 240 28% 14%`, `--chart-4: 239 92% 80%`, `--radius: .5rem` · observed · the stylesheet above
- The home page is a dark page: black background, soft orange and indigo radial "orbs" (`#ff9b46` and `#4b4df7` at 4 to 13 per cent alpha); the share card has a top gradient bar running orange to coral to violet to indigo · observed · https://www.skillvue.ai/opengraph-image

**Palette: the company's own words.** None found: there is no brand page or press kit, so no colour is named or printed by the company itself.

**Logo against stylesheet.** The logo's mark gradient runs #4B4DF7 to #FF6666 to #FF8446 (header file) or #6769FF to #FF6550 to #FFB74B (footer file); the stylesheet's brand token is the single #4B4DF7 and the orange token is #FF5F24. The two logo files disagree with each other, and neither orange end (#FF8446, #FFB74B) is a token. · observed · files above

**Design system.** The stylesheet carries a shadcn/ui token block (`--background`, `--card`, `--popover`, `--primary`, `--ring`, `--chart-1..5`, `--radius`). The light block is themed to the brand (primary 239 91% 63%, accent orange, chart colours from the brand); the `.dark` block is the untouched shadcn neutral default (`--background: 0 0% 3.9%`, `--primary: 0 0% 98%`, `--ring: 0 0% 83.1%`, chart colours 220 70% 50% and 160 60% 45%) and is not what the dark home paints, which is hard-coded `#040404`. The brand indigo is hard-coded in utilities far more than it is read from the token. · observed · the stylesheet above

### Typefaces
- Body: Geist (variable file `/fonts/Geist-Variable.woff2`), `body{font-family:Geist,sans-serif;font-size:16px;font-weight:400;line-height:24px}` · observed · the stylesheet above
- Headings (class `font-display`): Mona Sans, self-hosted in eight upright weights, 200, 300, 400, 500, 600, 700, 800, 900 (`MonaSans-ExtraLight` to `MonaSans-Black`) plus italics; the home preloads Bold (700) and SemiBold (600) · observed · the stylesheet and https://www.skillvue.ai/
- Mono: Geist Mono (`GeistMono-Regular.woff2`); one `Inter` fallback declaration · observed · the stylesheet above
- Fonts are served from the company's own domain, not from a font service.

### Do and do not
- The product line is named "Skillvue Map", "Skillvue Assess", "Skillvue Decide" with the company name first · observed · https://www.skillvue.ai/product
- The wordmark is written "Skillvue", capital S, lowercase the rest; the legal name "Algojob S.r.l." appears only in the footer · observed · https://www.skillvue.ai/
- Italian keeps English product and HR terms inside Italian lines: "Review Umane + Skillvue", "skill intelligence", "talent strategy", "Prenota una Demo" · observed · https://www.skillvue.ai/it/soluzioni/performance-management

### Voice principles
Observed on the site and on LinkedIn.
- Claims come with a number: "Talent represents 60-70% of your operating costs." · said · https://www.skillvue.ai/
- The opener names a failure of the status quo, then offers the fix: "Stop gambling on hiring. Start predicting who will perform." · said · https://www.skillvue.ai/solutions/talent-acquisition
- Short declaratives, often in pairs: "Objective. Scalable. Defensible." · said · https://www.skillvue.ai/
- The human decides and the AI measures, as a refrain: "Our AI measures. Your people decide." · said · https://www.skillvue.ai/trust ; "You set the rules. People make the decisions." · said · https://www.skillvue.ai/product/skillvue-assess
- Defensibility as the benefit: "Make talent decisions you can defend." · said · https://www.skillvue.ai/
- The founders write the same claims in the first person plural and add a human image: "it reminded me of when I was a sailor" · said · https://www.linkedin.com/posts/nicolo-mazzocchi-16a39215b_going-to-lisbon-for-one-of-the-first-international-activity-7451891177701691392-MYjg (2026-04-20)

## 02-wiki/01-product-marketing/01-context/01-messaging/taglines.md

### Website headlines (English and Italian side by side, `<h1>` first, read 2026-11-28)
| Page | English | Italian |
|---|---|---|
| Home https://www.skillvue.ai/ and /it | "The Skills Operating System for your organization" | "Il Sistema Operativo delle Competenze della tua organizzazione" |
| Home body (under the h1) | "Skillvue is the objective skills data layer for your enterprise, tailored to your competency framework, grounded in science, scaled by AI, embedded into the HR systems you already run, so every talent decision, from hiring to transformation, is finally the right one." | Italian hero body not read separately |
| Home, final | "Make talent decisions you can defend." with "See Skillvue working on a role from your competency framework, in 30 minutes." | "Prendi decisioni sul talento che puoi difendere." |
| Product | "One platform. Every talent decision, finally objective." | "Un'unica piattaforma. Decisioni sui talenti, finalmente oggettive." |
| Skillvue Map | "Build your unified skills architecture in days, not in months" | "Un'unica architettura delle skill, in giorni, non in mesi." |
| Skillvue Assess | "Measure what people can actually do" | "Misura ciò che le persone sanno fare davvero" |
| Science | "Science you can stake talent decisions on." | "Scienza su cui puoi basare le tue decisioni" |
| Trust | "HR decisions you can defend. AI every team can sign off on." | "Decisioni HR che puoi difendere. Un'AI che ogni team può approvare." |
| Talent Acquisition | "Stop gambling on hiring. Start predicting who will perform." | "Smetti di scommettere sulle assunzioni. Inizia a prevedere chi performerà davvero" |
| Internal Mobility | "Your next best hire might already work for you." | "La tua prossima migliore assunzione potrebbe già work for you." |
| Learning & Development | "Stop funding generic training. Start focusing on the real skill gaps." | "Smetti di finanziare formazione generica. Concentrati sulle aree più critiche." |
| Performance Management | "If results are measured by KPIs, why are competencies still measured by opinions?" | "Se i risultati si misurano con i KPI, perché le competenze si misurano ancora con le opinioni?" |
| Project Resourcing | "Staff projects based on verified capability, not availability." | "Assegna le persone ai progetti in base a capacità verificate, non alla semplice disponibilità." |
| Customer stories | "The decisions that define your organization. Finally backed by proof." | "Le tue decisioni aziendali, finalmente supportate da prove." |
| About | "Unlock human potential and organizational success at scale" | "Sblocchiamo il potenziale delle persone per guidare il successo della tua organizzazione su larga scala" |
| Careers | "Join the team making talent decisions objective." | "Entra nel team che rende le decisioni sul talento oggettive." |
| Talent Pioneers | "Talent Pioneers" | "Talent Pioneers" |
| Insights | "Industry insights and research" | "Ricerche e approfondimenti di settore" |
| Blog | "Newsletters & Articles" | "Newsletter & Articoli" |
| Book a demo | "Let's talk about your talent strategy." | "Parliamo della tua talent strategy." |
All · said · the page's own URL: https://www.skillvue.ai/{product, product/skillvue-map, product/skillvue-assess, science, trust, solutions/talent-acquisition, solutions/internal-mobility, solutions/learning-development, solutions/performance-management, solutions/project-resourcing, customers/customer-stories, about, careers, customers/talent-pioneers, resources/insights, blog, book-meeting}; the Italian pages are at /it/prodotto, /it/prodotto/skillvue-map, /it/prodotto/skillvue-assess, /it/scienza, /it/trust, /it/soluzioni/{talent-acquisition, mobilita-interna, formazione-e-sviluppo, performance-management, project-resourcing}, /it/clienti/storie-di-successo, /it/chi-siamo, /it/lavora-con-noi, /it/clienti/talent-pioneers, /it/risorse/insights, /it/blog, /it/prenota-incontro
- Page `<title>`, home: "Skillvue | The Skills Operating System" · said · https://www.skillvue.ai/
- Meta description, home: "Skillvue is the skills operating system for the enterprise, turning hiring and promotion decisions into defensible calls with psychometric-grade AI." · said · https://www.skillvue.ai/
- Announcement bar on every page: "New: Skillvue Assess - Measure what people can actually do" with the link "See how it works" · said · https://www.skillvue.ai/
- Open Graph card text: "Skillvue" then "The Skills Operating System" · observed · https://www.skillvue.ai/opengraph-image

### Section headers, verbatim, home page
English: "Your Biggest Opportunity" · "of hires fail within 18 months" · "of transformations stall" · "of critical roles have zero ready successors" · "Skillvue brings people processes to life." · "Hire right" · "Develop the right people" · "Promote with confidence" · "De-risk transformation" · "Objective skills flow from jobs, to measurement, to decisions." · "Proof, not promises." · "Built enterprise-ready" · "People are your biggest cost. They can also be your biggest return." · "What's your number?" · "Make talent decisions you can defend."
Italian: "Le persone: la tua più grande opportunità" · "delle assunzioni fallisce entro 18 mesi" · "delle trasformazioni si blocca sul nascere" · "dei ruoli critici non ha successori pronti" · "Skillvue dà nuova vita ai processi delle persone." · "Assumi bene" · "Sviluppa le persone giuste" · "Promuovi con fiducia" · "Riduci il rischio della trasformazione" · "Dati oggettivi sulle competenze: dai ruoli alla misurazione, alle decisioni" · "Fatti, non promesse." · "Costruito per le grandi organizzazioni" · "Le persone sono il tuo costo maggiore. Possono anche essere il tuo ritorno maggiore." · "Qual è il tuo numero?" · "Prendi decisioni sul talento che puoi difendere."
· said · https://www.skillvue.ai/ and https://www.skillvue.ai/it

### Section headers, the other buyer pages
- Product: "Objective skills flow from jobs, to measurement, to decisions." · "Measure and understand who is capable of actually doing the job right" · "HR leaders are betting on people at scale, without evidence" · "Verified skills data you can finally trust" · "One skills language. Defensible talent decisions, made easy." · "Skills data, built into every decision." · "Ready to make every talent decision objective?" · Italian: "Un unico linguaggio delle competenze. Decisioni sui talenti difendibili, in modo semplice." · "Pronto a rendere oggettiva ogni decisione sui talenti?" · said · https://www.skillvue.ai/product and /it/prodotto
- Assess: "You make people decisions at scale without solid proof. AI made it worse." · "Most tools make you choose one - speed, accuracy, or scale" · "Spot cheating without watching anyone" · "Deliver assessments people actually want to complete" · "Start with the use case you need to get right" · "Shortlist on evidence, not CVs" · "Promote people who are ready" · "Put training where the gaps are" · "Measure technical skills in weeks, not months" · "Know who's ready, and show why" · "Changing the way you make decisions, not adding a tool" · "Built on science. Proven with people" · "Ready for HR, IT, legal and employee scrutiny" · "Get verified proof on who's right for roles at scale - before you decide" · a use-case card: "The works council asks: “why this person?”" · Italian: "Decisioni HR su larga scala prese senza prove concrete. L'AI ha solo peggiorato la situazione." · "Seleziona sui fatti, non sui CV" · "La scienza come base. Le persone come prova." · "La direzione chiede: «Perché proprio questa persona?»" · said · https://www.skillvue.ai/product/skillvue-assess and /it/prodotto/skillvue-assess
- Map: "How Skillvue Map works" with steps "01Ingest", "02Generate", "03Validate" · "Define what each job requires" · "Bring consistency across teams and countries" · "Accelerate the mapping. Keep your experts in the driving seat." · "See Skillvue Map in action." · Italian: "Come funziona Skillvue Map" · "Accelera la mappatura. L'ultima parola resta ai tuoi esperti." · said · https://www.skillvue.ai/product/skillvue-map
- Trust: "Built for EU regulation." · "Our AI measures. Your people decide." · "Always a human decision." · "Every score explained." · "Your data. Your rules. EU only." · "Security that's audited, not promised." · "Clear roles. No grey zones." · "Bring your toughest questions." · Italian: "Costruiti per la normativa UE." · "La nostra AI misura. Le tue persone decidono." · "Una sicurezza verificata, non promessa." · "Portaci le tue domande più difficili." · said · https://www.skillvue.ai/trust
- Science: "Two disciplines, one standard of rigor" · "A rigorous, end-to-end verification lifecycle" · "Responsible AI built for high-stakes talent decisions" · Italian: "Due discipline, uno standard rigoroso" · "AI responsabile, costruita per le decisioni che più contano nella gestione del talento" · said · https://www.skillvue.ai/science
- Solutions, common shape: "The blind spots in your hiring decisions" / "I punti ciechi nelle tue decisioni di assunzione" (the same "blind spots in your ..." h2 on all five solution pages), then "From CV screening to skill intelligence" / "Dallo screening CV alla skill intelligence", closing "Ready to hire with confidence?" / "Pronto ad assumere con fiducia?"; the others close "Ready to unlock the talent you already have?", "Ready to prove L&D impact with data?", "Ready to make performance reviews objective?", "Ready to staff projects with confidence?" · said · https://www.skillvue.ai/solutions/talent-acquisition and the four sibling pages
- Customer stories: "How leaders replaced gut feel with evidence" · "Find your story." · "Ready to see what Skillvue can do for your organization?" · Italian: "Scopri come gli HR leader sostituiscono le decisioni basate sull'istinto con prove concrete" · "Trova la tua storia." · said · https://www.skillvue.ai/customers/customer-stories
- About: "Our Story" · "Meet Our Founders" · "People. Data. Performance. One engine for the future of work." · Italian "La nostra storia" · "Conosci i nostri fondatori" · "Persone. Dati. Performance. Un unico motore per il futuro del lavoro." · said · https://www.skillvue.ai/about
- Careers: "We hire the way we help enterprises hire" / "Selezioniamo come aiutiamo le aziende a selezionare" · "Ready to do the most important work in HR tech?" · said · https://www.skillvue.ai/careers
- Talent Pioneers: "We start from what matters the most to you in the day-to-day." · "We create the space to discuss your most pressing matters (and how to solve them)." · "The conversation continues on some of the largest HR stages in Europe." · said · https://www.skillvue.ai/customers/talent-pioneers

### Founders' and company-page one-liners
- Mission: "Make skills the most reliable data in every organization"; vision "A world where every talent decision, from hire to promotion to transformation is powered by objective intelligence. Where human potential is no longer left to chance. And organizational success is something you build, not hope for." · said · https://www.skillvue.ai/about
- Founders' quote on the About page: "We set out to make talent decisions as rigorous as every other business decision" (no name on the line) · said · https://www.skillvue.ai/about
- LinkedIn company page, 2026-05-22: "Meet Skillvue. The Skills Operating System for your organization." · said · https://www.linkedin.com/posts/skillvue_meet-skillvue-the-skills-operating-system-activity-7463541545271504896-TlDo
- Company page About text: "Skillvue is the Skills Operating System for your organization: the objective skills data layer that makes every talent decision, from hiring to succession, science-grounded and comparable across teams and countries." · reported · https://exa.ai/library/organization/4ng9sdhq4m3 (a copy of the LinkedIn page, undated, read 2026-11-28)

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md

What the sample holds: LinkedIn posts of Nicolò Mazzocchi, Simone Patera, the company page and four colleagues, 2024-09 to 2026-11, 35 posts found by search. The search returns only what its index holds, so counts are of the sample and not of the account. Grouped, by count:

- **P1, the problem.** Decisions on people rest on CVs, interviews and opinion: "Succession and workfce planning as we know it is dead. Or maybe it was never really there." (2026-09-28, Nicolò) · "HR leaders still make decisions about thousands of people based on guesswork." (2026-11-19, company) · "Most organizations already have a skills taxonomy, but few are actually able to use it." (2026-09-18, Nicolò) · "Che cosa resta a un leader, quando a controllare ci pensa una macchina?" (2026-11-18, Simone) · the pay transparency directive post (2025-11-11, Simone). About 7 of 35. · said · URLs in `## Sources`
- **P2, the offer.** The product with a customer in it: Map launch (2026-09-24, Nicolò and company), Assess launch (2026-11-19, company), Fidia (2026-09-18 Nicolò; 2026-11-11 Simone and company), Credem "Managing 30,000 applications a year..." (2026-09-09, company), the luxury-fashion carousel (2026-11-13, company), Douglas (2025-11-03, Nicolò), Europ Assistance (2025-02-06, Nicolò), the retail Store Manager use case (2024-09-18, Nicolò), the agents webinar (2026-02-06, Simone, reshared by the company). About 14 of 35. · said · URLs in `## Sources`
- **P3, the people and the company.** Funding and rename (2024-09-03 both founders; 2025-05-05 Simone), the LinkedIn Top Startups badge (2026-10-14 Simone, 2026-10-15 Nicolò), hiring posts (2025-06-12, 2025-12-12 Nicolò; 2026-01-23 Lara Torres; 2026-02-11 Gianmarco Savi; 2026-04-22 Gianluca Samblich), the Talent Pioneers community (2026-06-19, 2026-09-30, 2026-10-02 by three authors), the move abroad (2026-04-20 Lisbon, Nicolò). About 14 of 35. · said · URLs in `## Sources`

### Founder viewpoints (observed half)
- **Nicolò Mazzocchi**, CEO, 10,690 followers on a record of 2026-11-19 · reported · https://exa.ai/library/person/td48rtpy01x . He speaks for the company and as himself in the same post: a product launch with "Huge thanks to the team behind this", a sports image from his past as a sailor (Lisbon, 2026-04-20), the decision and its reason ("I've never been a big fan of rankings.", 2026-10-15), the market view with named consultancy figures (McKinsey HR Monitor 2026, BCG, Forbes Human Resources Council in 2026-09-18 and 2026-09-28). His own subjects: succession and the "Talent Operating System", and taking a company abroad. · said · his posts in `## Sources`
- **Simone Patera**, co-founder, 9,963 followers on a record of 2026-11-21 · reported · https://exa.ai/library/person/yd4b12rvcl8 . He writes in Italian, reports from events with the speakers named and the question put to the room: "“Chi ha le competenze performa di più?”" (2026-11-11), "Che cosa resta a un leader, quando a controllare ci pensa una macchina?" (2026-11-18), the Talent Pioneers recap with the one idea that stayed on the table (2026-10-02), webinar and Live Talk invitations with a time and speakers (2025-11-11, 2026-02-06). He also jokes: "Meglio arrivare ultimi tra i primi o primi tra gli ultimi? 🙃" (2026-10-14). His own subjects: L&D linked to business KPIs, leadership and AI, the legal frame (pay transparency, AI Act) and the events circuit. · said · his posts in `## Sources`
- **Other named people who post for the company**: Giacomo Camisassa (Head of Product: Map launch and hiring, 2025-10-22, 2026-09-24), Gianmarco Savi (Chief Revenue Officer: UK launch and open roles, 2026-02-11), Gianluca Samblich (growth: 2026-04-22 "Due mesi fa sono entrato in Skillvue dicendo ai founder: “per me non esistete.”" and "abbiamo un canale Slack “Build in Public” che è sempre in streak"), Lara Torres (Senior Account Executive: hiring, 2026-01-23). · reported · URLs in `## Sources`
- **Company page, writes or reshares.** It writes original posts (launch, customer story, event recap, carousel) and also reshares a founder's post with no added text (2026-02-06, "Skillvue reshared Simone Patera"). · said · https://www.linkedin.com/posts/skillvue_activity-7425528005474586625-GCwq

## 02-wiki/02-demand-generation/01-context/04-content/subtopics.md

Recurring arguments inside each group:
- P1: "gut feel and CVs predict nothing" (site: "Interviews predict nothing", "Stop gambling on hiring"; posts 2026-09-28, 2026-11-19); "a skills map nobody can use" (2026-09-18); "succession pipelines are fiction" (site and 2026-09-28); AI makes it worse ("AI made it worse", site; "AI only made it worse by producing generic, unproven data at scale", 2026-11-19); the EU rules as a reason (AI Act, pay transparency directive 2023/970, NIS2) · said · https://www.skillvue.ai/product/skillvue-assess , https://www.skillvue.ai/resources/insights
- P2: Map, Assess and Decide as one chain ("Objective skills flow from jobs, to measurement, to decisions."); the experts stay in control ("Keep your experts in the driving seat", "AI measures. Your people decide"); one named customer per post with a figure ("30,000 applications a year", "nearly 5,000 people", "1,200 stores", "130+ stores"); science and rigour ("psychometric-grade AI", "Skill assessment agentic") · said · https://www.skillvue.ai/customers/customer-stories
- P3: the round and the rename; the independent badge; the hiring push by function (Customer Success, Partnership, Legal, AI, UK Account Executive); Talent Pioneers as "a small, invite-only community" (2026-06-19) · said · URLs in `## Sources`
- Site-side topics, from the insights page: seasonal retail hiring, pay transparency in fashion retail, telecom NIS2 and AI Act, medical sales reps, beauty advice, the skills of future leaders, turnover in sales networks · said · https://www.skillvue.ai/resources/insights

## 02-wiki/02-demand-generation/01-context/04-content/funnel.md

### What they ask the reader to do, at the end
- Site, every page: "Book a Demo" (4 times on the home, the nav button, the closing band), plus "See the Science", "Calculate your ROI", "Find your number" (ROI calculator: "Pick a use case, enter two numbers, and see your own payback and ROI."), "Join 100+ global enterprises", "Explore", "Read more", "Get in touch with our team." Italian: "Prenota una Demo". · said · https://www.skillvue.ai/
- The demo promise is time-boxed: "See Skillvue working on a role from your competency framework, in 30 minutes." · said · https://www.skillvue.ai/
- One action under several verbs: "Book a Demo" in the nav, "Let's talk about your talent strategy." on the booking page, "Talk to our team" at the foot of the blog and "Get in touch with our team." on Talent Pioneers · said · https://www.skillvue.ai/blog , https://www.skillvue.ai/customers/talent-pioneers
- LinkedIn posts: a link to the product page or the customer story ("Discover Skillvue Map: https://lnkd.in/...", "Read the customer story here", "Full case study in the first comment", "Link to apply is in the first comment"), an event registration ("Registrati qui", "Iscriviti qui:"), or no ask ("Alla prossima.", "We're just getting started. 🚀"). · said · posts in `## Sources`

### What they give away
- The Talent ROI Calculator (https://www.skillvue.ai/resources/roi-calculator); research and one-pagers on /resources/insights (one-pagers "Skillvue for Luxury Fashion", "Skillvue for Supermarkets", "Skillvue for Financial Institutions" and the case "How a global luxury brand scaled hiring with skills data"; 11 research pieces); the monthly newsletter "The Skills Signal" and 9 articles; webinars and Live Talks (2025-11-26 pay transparency with a law firm; 2026-02-10 with the Politecnico di Milano observatory); the invite-only community Talent Pioneers (chapter one 2026-06, chapter two 2026-09-29) · said · https://www.skillvue.ai/resources/insights , https://www.skillvue.ai/blog
- Reviewer material: "Everything your reviewers need. In one pack." (DPIA and notice templates, security pack) · said · https://www.skillvue.ai/trust
- No free trial or free tier found; the only conversion path is the demo · observed · https://www.skillvue.ai/book-meeting

### The rhythm, dates as printed
- Newsletter "The Skills Signal": one issue a month, July to November 2026 (five issues listed) · observed · https://www.skillvue.ai/blog
- Blog articles: nine, all between 2026-02-12 and 2026-03-13 (nine in four weeks, nothing since on the list); definitional SEO topics ("What Is Accountability...", "Talent Acquisition: What It Is, How It Works, Why It Matters") · observed · https://www.skillvue.ai/blog
- Company page, in the sample: 2026-02-06 (reshare), 2026-05-22, 2026-09-09, 2026-09-24, 2026-09-30, 2026-11-11, 2026-11-13, 2026-11-19: four posts in the last 5 weeks, about weekly. A sample, not the whole feed. · observed · posts in `## Sources`
- Nicolò, in the sample: 2026-04-20, 2026-06-19, 2026-09-18, 2026-09-24, 2026-09-28, 2026-10-02, 2026-10-15: a cluster of five posts in four weeks from 2026-09-18 around the Map launch, quieter since. Simone: 2026-02-06, 2026-10-02, 2026-10-14, 2026-11-11, 2026-11-18: about one post a week since mid-October, each after an event. · observed · posts in `## Sources`
- Series: "Talent Pioneers" chapters (2026-06, 2026-09-29); customer-story posts (2026-09-09 Credem, 2026-09-18 Fidia, 2026-11-11 L&D, 2026-11-13 luxury carousel); event recaps with a thank-you list of names; hiring posts by role. A "Build in Public" Slack channel is described as always in streak (2026-04-22). · observed · posts in `## Sources`
- Formats: short-paragraph text posts, one image, a carousel ("Swipe through the carousel to see how it worked 👇"), emoji bullets (📌, ✅, 1️⃣), Unicode bold titles in Italian, bilingual posts with Italian first and "ENG version" after (2024-09-03, 2025-02-06). The link goes "in the first comment". · observed · posts in `## Sources`
- Openers, verbatim: "Today is a big day. We're launching Skillvue Map. 🚀" · "Most organizations already have a skills taxonomy, but few are actually able to use it." · "I've never been a big fan of rankings." · "HR leaders still make decisions about thousands of people based on guesswork." · "Storytelling is what sells luxury. It's also one of the hardest skills to hire for." · "Managing 30,000 applications a year means being able to go beyond the CV without losing the opportunity to truly listen to people." · "Yesterday, we brought the Skillvue Talent Pioneers community together..." · "“Chi ha le competenze performa di più?”" · "Che cosa resta a un leader, quando a controllare ci pensa una macchina?" · "Meglio arrivare ultimi tra i primi o primi tra gli ultimi? 🙃" · said · posts in `## Sources`
- Hook shapes seen: a one-line claim the reader can disagree with; a question; a confession of a view ("I've never been a big fan"); a dated event recap; a customer number first. · observed · posts above

Not found: a palette named by the company itself; a Pantone or CMYK reference; a brand page or media kit with logo files (the press page links only press releases and press articles); a dark-on-light logo file; the company page's own post count and cadence (the page was not rendered; search returns a sample); reaction counts for most posts.

## Press kit
- The press page lists two press releases hosted on Google Drive (behind a sign-in, so not read) and press and investor logos; there is no brand page, no logo download, no palette and no typeface list · observed · https://www.skillvue.ai/resources/press , https://www.skillvue.ai/it/resources/press
- Downloaded and read (3 of the 6 allowed, none a press kit): the share card `/opengraph-image` (PNG 1200x630), `/web-app-manifest-512x512.png` (PNG 512x512), `/logos/skillvue-map-logo.svg` · observed · https://www.skillvue.ai/

## Conflicts
- Team size: "50+ People across Europe" and "50+ people across Milan, Berlin & London" (https://www.skillvue.ai/about and /careers, undated) against "Skillvue employs 43 people" with a workforce "distributed across 6 countries (including Italy, Bulgaria, Canada, France, and United Kingdom)" (copy of the LinkedIn page, https://exa.ai/library/organization/4ng9sdhq4m3, undated, read 2026-11-28)
- Logo mark gradient: #4B4DF7, #FF6666, #FF8446 (https://www.skillvue.ai/logos/Skillvue_logo-on_dark.svg) against #6769FF, #FF6550, #FFB74B (https://www.skillvue.ai/logos/Skillvue_logo_solid_white.svg); the stylesheet brand token is #4B4DF7 and the orange token #FF5F24
- Italian keeps an English clause: "La tua prossima migliore assunzione potrebbe già work for you." (https://www.skillvue.ai/it/soluzioni/mobilita-interna) against English "Your next best hire might already work for you."
- Italian L&D card text runs two lines together: "Inserimenti di successo Le vacancy si coprono più velocemente..." (https://www.skillvue.ai/it/soluzioni/formazione-e-sviluppo)
- Both About `<h1>` lines are split into one word per element; plain text extraction runs them together ("Unlockhumanpotential..."), the visible line is the spaced one quoted above · observed · https://www.skillvue.ai/about

## Outside the checklist
- Positioning wording in two names: "Skills Operating System" (home, About) and "objective skills data layer" (home body, About, LinkedIn page) · said · https://www.skillvue.ai/ · taglines
- Product names Map, Assess, Decide; Decide has no page of its own, only the card "One skills language. Defensible talent decisions, made easy." · observed · https://www.skillvue.ai/product · narrative
- Proof figures printed on the site: "€9M+ Raised", "50+ People across Europe", "100+ Enterprise clients", "30+ Languages", "1M+ People empowered" (About, undated); "85%+ hiring success rate", "3x faster leadership pipeline", "90% promotion success rate", "6-9mo faster execution" (home, undated) · said · https://www.skillvue.ai/about , https://www.skillvue.ai/ · company, narrative
- Customer quotes on the home: Carrefour "Skills mapping was faster, more effective and fully data-driven." (Francesca, TA & EB Manager); Subdued "It not only improves the quality of my work, it makes us very attractive to candidates." (Valentina, HR Manager); In's Mercato "Having a consistent skills verification, from external hiring to internal growth, meant delivering concrete solutions to our real challenges." (Mirko, HR Director) · said · https://www.skillvue.ai/ · narrative
- Logo wall on the home: Avolta, Carrefour, Douglas, Europ Assistance, Fidia, Generali, Lagardere, Moncler, Nespresso, Novacoop, Tecnomat, Unicredit · observed · https://www.skillvue.ai/ · company
- Founder bios on the About page: Nicolò "A former pre-Olympic-level athlete turned entrepreneur"; Simone "launching an education company at 18" · said · https://www.skillvue.ai/about · company
- Claims on the home and Trust page: "100+ native integrations (Oracle, SAP, Workday, Greenhouse + more)", "Classified and assessed under the EU AI Act", "Certified ISMS", "Never used to train our model" · said · https://www.skillvue.ai/ , https://www.skillvue.ai/trust · company
- Assess FAQ facts: for enterprises of 1,000 to 100,000+ employees; "Five skills with four questions each take about 20 minutes"; "24 soft skills and 100+ behavioural indicators"; web, WhatsApp or Microsoft Teams; soft skills scored 1 to 5, hard skills 0 to 100%; no biometric scoring · said · https://www.skillvue.ai/product/skillvue-assess · company, narrative
- Home problem statement: "Talent represents 60-70% of your operating costs."; "Costing 3-4x salary each time" · said · https://www.skillvue.ai/ · audience, narrative
- Open roles named in posts: Customer Success Manager, Partnership Lead, Legal & Compliance (2025-12-12); Enterprise Account Executive UK, Financial Controller, Product Designer, People Scientist, Senior Machine Learning Engineer, Behavioral Assessment Rater (2026-02-11); Growth Intern, GTM Engineer (2026-04-22) · reported · https://www.linkedin.com/posts/gianmarco-savi_next-stop-uk-skillvue-ai-agents-are-activity-7427398477946515456-d692 · company
- International steps: Lisbon (2026-04), a UK team being built (2026-02-11), a Zurich event (newsletter of 2026-11) · said · LinkedIn posts in `## Sources` · company
- Exa record of the company page: 13,781 followers, 43 employees, last round "Seed" dated 2025-06-05 for 6,199,999 (vendor data, undated copy) · reported · https://exa.ai/library/organization/4ng9sdhq4m3 · company
- Investor commentary on Map: Italian Founders Fund 2026-09-29, "bespoke to each company's leadership model." · reported · https://www.linkedin.com/posts/italianfoundersfund_most-companies-say-talent-is-their-biggest-activity-7510609557665263617-7u0z · narrative
- Event circuit named in posts: Learning Forum 24 (2024-09), Radical HR Future of Work Trends 2025, eLearning & Salone della Formazione 2025, HRC Trends L&D at SACE (post of 2026-11-11), Talent Pioneers · said · LinkedIn posts in `## Sources` · narrative
- Google Tag Manager on every page, Iubenda for cookies, a Next.js build · observed · https://www.skillvue.ai/ · none

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://www.skillvue.ai/ and /it | curl | 85,333 and 87,108 raw | yes |
| https://www.skillvue.ai/llms.txt | curl | 14,287 | yes |
| https://www.skillvue.ai/_next/static/immutable/chunks/29ooxu1rioshc.css | curl | 132,496 | yes |
| https://www.skillvue.ai/logos/Skillvue_logo-on_dark.svg , Skillvue_logo_solid_white.svg , skillvue-map-logo.svg , /favicon.svg , /site.webmanifest | curl | small files | yes |
| https://www.skillvue.ai/opengraph-image , /web-app-manifest-512x512.png | curl, read as image | PNG | yes |
| English and Italian pairs of /product, /product/skillvue-map, /product/skillvue-assess, /science, /trust, five /solutions pages, /customers/customer-stories, /about, /careers, /customers/talent-pioneers, /customers/partners, /resources/insights, /blog, /book-meeting (Italian slugs listed under Website headlines) | curl | 48,676 to 325,376 raw each | yes |
| https://www.skillvue.ai/resources/press and /it/resources/press | curl | 65,941 and 78,074 raw | yes |
| Exa search "Nicolò Mazzocchi Skillvue LinkedIn post", LinkedIn only | Exa search | 15 results with highlights | yes |
| Exa search "Simone Patera Skillvue LinkedIn post", LinkedIn only | Exa search | 15 results with highlights | yes |
| Exa search "Skillvue company page post skills hiring", LinkedIn only | Exa search | 20 results with highlights | yes |
| LinkedIn posts quoted, all through the Exa searches above, as https://www.linkedin.com/posts/{slug}_activity-{id}: nicolo-mazzocchi-16a39215b ids 7508894858909052928, 7506625457925103617, 7510237867533725699, 7511722049166368768, 7516497720468004866, 7473665684430921728, 7405173155809411072, 7451891177701691392, 7391020060967952384, 7293208532512866306, 7338924398977904643, 7242157730138869760, 7236749159104471042; simone-patera 7325135738025529344, 7526293336534507521, 7528725573011972098, 7511718319582912512, 7516120171011334144, 7393965769673322496, 7380911206431109120, 7236677465065062402; skillvue company page 7463541545271504896, 7508887833491730432, 7511044551734730752, 7503445647451389952, 7526262702076403712, 7527007203459801089, 7529134383082143745, 7425528005474586625; staff 7386677686200426496, 7427398477946515456, 7420394806415339520, 7452663327039639552; Italian Founders Fund 7510609557665263617. The slug part of each URL is in the search results; ids are the exact post keys | Exa search | highlights | yes |
