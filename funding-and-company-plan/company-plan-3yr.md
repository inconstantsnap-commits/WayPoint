# WayPoint — Three-Year Company Plan (NSF STTR Scenario, UAMS Partner)

Compiled 2026-11-14. Planning basis: NSF America's Seed Fund (solicitation NSF 26-510) —
Phase I up to $305,000, Phase II up to $1,250,000 — with UAMS as the STTR research
institution. All budgets are planning allocations (estimates), not quotes.

**How this plan connects to `grants-50.md` — Phase 0.** The small-grants stack is the
run-up that makes this plan possible: the free Arkansas services (Lab2Launch, Science
Venture Studio, ARise) build the proposal; the cloud/POC credits (AWS, Microsoft,
Cloudflare) carry the demo stack at $0 cash; TTAG-scale state money pays for proposal and
IP help; I-Corps buys the customer-discovery evidence the STTR commercialization section
is graded on; and the ownership-gated cash (Amber, Verizon, veteran programs) bridges
founder costs the federal grant is forbidden to pay — marketing and business development
among them. Phase 0 is measured in months and thousands; Years 1–2 below are the STTR
itself. Nothing in Phase 0 substitutes for the two decisions the whole structure hangs
on: the founders' agreement, and the PI structure.

**The NSF tension, stated plainly because it shapes everything:** the general STTR rule
lets the PI sit at the research institution — but NSF is the exception. NSF requires the
PI to be **more than 50% employed by the small business** for the duration of an SBIR
*or* STTR project, and NSF STTR proposals specifically require the PI to be employed by
the small business plus **one co-PI who leads the subaward at the research institution**
(official eligibility: https://seedfund.nsf.gov/solicitation-eligibility/). So on today's
facts — Zac full-time in a security/DoD-side job plus Guard duty, Kalyani full-time at
UAMS — **neither founder can be the NSF PI as-is.** The plan only works if, before award
acceptance, one of three things is true: (a) Zac restructures his employment so he is
>50% employed by WayPoint and serves as PI (high personal risk, and his PI credibility is
business/product, not research); (b) the company hires a company-employed PI
(learning-science/ML/product-research profile) with Kalyani as UAMS co-PI — **the
structure this plan assumes**; or (c) NSF grants a written deviation (the solicitation
contemplates rare written deviations; do **not** build the plan on getting one).
Kalyani's correct NSF role is **co-PI / Research Lead on the UAMS subaward**, not PI. If
the team instead wants Kalyani as PI from her UAMS chair, the honest route is a non-NSF
STTR (NIH/DoD rules differ) — not this plan.

**Entity recommendation up front:** form a **Delaware C Corp** with principal place of
business in Little Rock, AR, foreign-qualified in Arkansas. Reasons are exit- and
license-driven (Section 5): clean stock sale, standard investor/license diligence, QSBS
clock starts (note: post-July-2025 QSBS tiers are 50%/75%/100% exclusion at 3/4/5 years,
so a Year-3 sale captures at most the 50% tier — still better than an LLC asset sale
with member consents). An Arkansas LLC is the cheaper honest tool only if the founders
abandon the raise/sell path and run it as a grant shop. Keep HQ, payroll, bank, and ≥51%
of any AEDC match spend in Arkansas either way.

---

## 1. Org structure by role

Design principle for a two-founder, grant-first company: **founders wear strategy hats,
fractional professionals own compliance surfaces, and no role that a funder, buyer, or
auditor will inspect is left as "we'll figure it out."** Headcount stays at 2 founders +
1 hired PI + fractional support through Phase I; real hiring waits for Phase II.

### CEO — Zachary Furr (founder-worn, all 3 years)
Owns: company narrative, fundraising/grants strategy, customer and partner relationships
(employers, workforce boards, Guard/veteran networks), final decisions on pricing,
hiring, and exit. Sets the quarterly objectives and is the named business lead to NSF,
AEDC, UAMS, and BioVentures. Must personally own the commercialization plan — NSF Phase
II review and every buyer will test whether the CEO can sell, not just build.
Monthly prompts:
1. "Which three named customers moved one step closer to paid this month — and what documentary evidence (email, LOI, PO) proves it?"
2. "What did I do this month that only the CEO can do, and what founder task am I still hoarding that belongs to a hire or a fractional?"
3. "If NSF money stopped in 90 days, what is our cash runway and our revenue-only survival plan?"
4. "What did my Guard/employer obligations cost the company this month, and is my availability still honest against the milestone calendar?"

### COO — hired part-time/fractional in Phase I → full-time hire early Phase II (founder-covered by Zac until then)
Owns: operating cadence (weekly standup, monthly milestone review), vendor and
subcontractor management, the UAMS subaward relationship on the business side, hiring
pipelines, delivery dates. Converts the grant's statement of work into a tracked plan
with owners and dates; runs the risk register (Section 4) as a living document.
Monthly prompts:
1. "Which milestone is most likely to slip next month, and what do we move *now* to protect the NSF reporting date?"
2. "Is the work split still ≥40% company / ≥30% UAMS in actual effort and spend — not just on paper?"
3. "Which single dependency (person, approval, dataset, contract) can halt the whole project, and what's its backup?"
4. "What process did we do by hand for the third time that should become a system, a template, or a hire?"

### CFO — fractional (startup-savvy CPA firm or fractional CFO, engaged from award month 1; ~4–8 hrs/month Phase I, weekly touch in Phase II)
Owns: financial model, grant budget-vs-actuals, indirect cost method, cash-flow forecast
(13-week rolling), pricing economics, Phase II budget, and the exit model in Section 3.
Approves any single spend above a set threshold (suggest $2,500 Phase I).
Monthly prompts:
1. "Burn multiple: for every $1 of grant/revenue consumed, how much durable asset (IP, ARR, validated evidence) did we create?"
2. "Are we within 10% of budget in every cost category, and if not, is the variance a timing issue or a scope issue?"
3. "What is our fully loaded cost to acquire and serve one paying organization, and does the price still clear a 75%+ gross margin?"
4. "If a buyer audited our books tomorrow, which number could I not defend?"

### Fractional accountant/bookkeeper — engaged before the first drawdown, never founder-DIY
Owns: QuickBooks (or equivalent) configured for grant accounting — separate
classes/projects per award, timekeeping system with daily entry and supervisor approval
(DCAA-style discipline even though NSF is a grant: segregated labor charges, allowable
vs. unallowable cost buckets, receipts for everything), payroll, sales-tax nexus
tracking, monthly close by business day 10, and the paper trail for the AEDC match.
Monthly prompts:
1. "Is every hour in the timekeeping system charged to the right project, approved, and consistent with what we told NSF people would do?"
2. "Any unallowable costs (marketing, entertainment, patent filing, business development) accidentally sitting in grant accounts?"
3. "Are SAM.gov registration, payroll filings, and state reports all current — nothing expiring in the next 60 days?"

### Corporate/startup lawyer — Arkansas startup counsel + IP counsel via BioVentures where UAMS IP is involved (engaged at formation, on-call)
Owns: incorporation and founder documents (restricted stock, **83(b) elections filed
within 30 days — non-negotiable deadline**), the Zac–Kalyani founders' agreement, IP
assignment chain, the BioVentures license/option and its change-of-control and
assignment clauses, the STTR cooperative/IP-allocation agreement with UAMS, customer
contracts/MSAs, privacy terms, and employment/contractor agreements with invention
assignment.
Monthly prompts:
1. "What did anyone build, write, or promise this month that is not yet covered by a signed assignment or agreement?"
2. "Does anything we are about to sign limit a future sale — assignment consent, exclusivity, most-favored pricing, IP escrow?"
3. "Are Kalyani's UAMS conflict-of-interest disclosures and Zac's employer/Guard outside-activity clearances still accurate after this month's changes?"
4. "What is the next deadline that, if missed, cannot be fixed later?" (83(b)s, patent grace period ≈ July 2027 on the July 2026 public repo disclosure, license option windows.)

### CMO / marketing lead — founder-worn (Zac) in Phase I → part-time growth hire or agency in Phase II
Owns: positioning ("redeploy your skills, not your life" — evidence-backed translation +
learning that measurably sticks), the buyer-facing proof story (learning-gain data, not
engagement vanity metrics), content for workforce/employer channels, competition entries
(see `competitions.md`), and the LOI/pilot pipeline jointly with the CEO. Explicitly
does **not** own grant funds — SBIR/STTR money cannot pay for marketing; marketing is
funded from revenue, prize money, or founder capital, and the bookkeeper's cost
segregation must prove it.
Monthly prompts:
1. "How many buyer conversations did the content produce, and which claim in our messaging did a prospect actually repeat back to us?"
2. "What proof asset (pilot result, testimonial, dataset) did we ship this month that a competitor using free tools cannot copy?"
3. "Are we describing outcomes we have measured, or outcomes we hope for? Strike every unmeasured claim."
4. "Which competition or showcase in the next 90 days is worth founder time, and which is a distraction we're entering for vanity?"

### Product/Engineering Lead — first technical hire or senior contractor in Phase I → full-time by Phase II
Owns: the platform roadmap, the adaptive engine build (knowledge-tracing-lite —
BKT/IRT-class models — plus retrieval-practice and spacing schedulers layered on the
existing deterministic translator), data pipelines, security engineering, and technical
debt discipline. Owns the demo-to-product gap: accounts, persistence, analytics
instrumentation, accessibility (WCAG), and uptime.
Monthly prompts:
1. "What did we instrument this month that lets the research team measure learning gain without asking engineering for a custom pull?"
2. "Where is user data flowing that is not in the data map — and would we survive a customer's security questionnaire today?"
3. "What did we build for the demo that we are pretending is product? Name it and schedule its real version or its deletion."
4. "If our ML approach underperforms the deterministic baseline in the study, what is the fallback product we can still sell?"

### Research Lead (UAMS side) — Kalyani Dhusia, co-PI on the UAMS subaward
Owns: the research design and its integrity — pre-registered hypotheses, IRB protocol,
SME gold-standard skill-translation labels, study recruitment through UAMS/community
channels, analysis, and publications. Owns the BioVentures interface: invention
disclosures, the P&CC process, and keeping the license story coherent. Her employment
stays UAMS; her company-side involvement (any equity, advisory role) runs through UAMS
COI approval and a management plan.
Monthly prompts:
1. "Are we still optimizing the objective we promised — learning gain, retention, time-to-competency — or drifting toward engagement metrics because they're easier to move?"
2. "Is the study still powered and recruited to answer the Phase II question, or are we collecting data that will be 'interesting' but not decision-grade?"
3. "What result this month would make us change the product, and have we told the engineering lead in writing?"
4. "Is every invention, dataset, and manuscript correctly disclosed to BioVentures/UAMS *before* any public release?"

### Compliance / Grants Administrator — fractional grants consultant in Phase I → dedicated hire (can combine with COO office) in Phase II
Owns: the compliance calendar — NSF reports (interim/final, invention disclosures via
iEdison-style reporting as applicable), Research.gov/SAM.gov/USAspending hygiene,
subaward monitoring of UAMS, research-security disclosures (foreign support/
affiliations, malign foreign talent program prohibitions under the 2026
reauthorization environment), export-control screening, records retention, and the AEDC
match file.
Monthly prompts:
1. "What is due to any government body in the next 60 days, who owns it, and what is its draft status today — not the week it's due?"
2. "Does the subaward file show UAMS delivering what the cooperative agreement says, invoiced against actual effort?"
3. "Has anyone's outside activities, foreign collaborations, or funding sources changed in a way that must be disclosed?"
4. "Could we produce, within one business day, the complete file for this award: proposal, budget, amendments, reports, invoices, timecards?"

---

## 2. Years 1–2 under the NSF STTR

### Phase I — Year 1 (assumed $305,000; 12 months within NSF's 6–18-month window)

**Budget allocation (planning estimate; totals include indirect costs/fees as NSF
budgets them):**

| Bucket | Share | Amount | What it buys |
|---|---|---|---|
| WayPoint (company) | ~46% | **$140,000** | Company PI effort (~$52K), ML/product engineering (~$48K), UX/data instrumentation (~$18K), cloud/data infrastructure (~$8K), accounting/compliance support (~$8K), customer-discovery travel (~$6K) |
| UAMS (subaward) | ~34% | **$104,000** | Co-PI/Research Lead effort, learning scientist, graduate RA, IRB and biostatistics support, participant incentives |
| Flex (≤30% cap) | ~20% | **$61,000** | Independent evaluator (~$20K), SME gold-standard labeling panel (~$15K), security/privacy review (~$12K), cloud architecture support (~$8K), IP/license legal (~$6K) |

Floors respected with headroom: company ≥40% ($122,000), UAMS ≥30% ($91,500), flex ≤30%
($91,500).

**What the research must prove (pre-register these before spending):**
1. **Learning:** the adaptive engine beats the existing deterministic translator/pathway on *delayed* retention (7- and 30-day post-tests) and transfer tasks — target effect: a statistically credible improvement (plan for detecting ~15–25% relative gain) in a pilot of ~60–100 transitioning-service-member/Guard/veteran learners.
2. **Translation quality:** skill-translation precision/recall (F1) against an SME-adjudicated gold standard across at least 4–5 MOS families, with confidence calibration reported — no hiding weak occupations behind averages.
3. **No-harm constraints:** cognitive load (e.g., NASA-TLX) not significantly worse than baseline; gains must not concentrate in one education/rank subgroup (fairness slices reported).
4. **The negative result plan:** if adaptivity doesn't beat the baseline, Phase I still produces a sellable artifact — validated translation + spaced-retrieval scheduling — and the Phase II proposal is rewritten around what *did* work. Deciding this in advance is what separates a research company from a grant bonfire.

**Milestones:** M0–1 award compliance setup (accounting, timekeeping, subaward + IP
allocation agreement executed, IRB submitted). M2–3 gold-standard dataset + instrumented
prototype v1. M4–8 study build and recruitment. M9–11 data collection + independent
evaluation. M12 final report, Phase II proposal, invention disclosures.

**Commercialization in parallel (funded outside the grant's restricted scope where
required):** 8–10 buyer interviews/month in H1 tapering to structured pilots; target by
M12: **3 paid pilot agreements or signed LOIs with conversion criteria**, a pricing page
tested against real procurement officers, and at least one workforce-board or employer
letter for the Phase II proposal. NSF Phase II review weighs commercialization heavily —
a technically perfect Phase I with no customer paper is a known failure mode.

**AEDC match (Arkansas):** after the federal award, apply to the AEDC Division of
Science and Technology SBIR/STTR Matching Grant Program — discretionary, up to 50% of
the federal award, capped at **$50,000 (Phase I)** / **$100,000 (Phase II)**; company
must be registered/in good standing with principal place of business in Arkansas, ≥51%
of the match spent in Arkansas, and principally engaged in a targeted activity —
WayPoint fits "information technology" (program overview:
https://aedc-arkansasedc.azurewebsites.net/business-resources/small-business-entrepreneurship-development/small-business-incentives).
**Flag:** AEDC's public page still uses "SBIR" language in places while the 2025 statute
(Act 440) extended the match to STTR — confirm STTR treatment with AEDC in writing at
application time; treat the Phase I match as a $50K upside, never as budgeted cash. (See
`grants-50.md` entry 7.)

**Registrations/compliance stack:** SAM.gov active registration + UEI (renew annually;
lapses freeze payments), NSF Research.gov accounts, segregated grant accounting with
daily timekeeping and documented indirect-cost method, subaward monitoring file on UAMS,
research-security and foreign-support disclosures current for all senior personnel,
data-management plan (veteran learner data minimized, de-identified for research, no
VA/DoD system data), SBIR data-rights legends applied to deliverables.

### Phase II — Years 2–3 (assumed $1,250,000 over 24 months; Year 2 is the first half)

Because Phase II runs 24 months, **Year 2 below is months 13–24 of the company (Phase
II months 1–12)**; the exit year (Year 3) is Phase II's back half run in parallel with
the sale process (Section 5).

**Full Phase II budget allocation (planning estimate):**

| Bucket | Share | Amount | What it buys |
|---|---|---|---|
| WayPoint | 56% | **$700,000** | Product hardening (accounts, integrations, analytics, accessibility, security), ML engineering, pilot delivery/customer success, Phase II PI and engineering salaries |
| UAMS | 30% | **$375,000** | Larger efficacy study (multi-site, n≈300+), longitudinal retention follow-up, fairness analysis, publications, IRB/biostat |
| Flex | 14% | **$175,000** | Independent summative evaluation, SOC 2 readiness/security audit, external SME labeling refresh, legal/IP maintenance, channel-partner pilots |

Year-2 spend at a level burn ≈ **$625,000** (≈ $350K company / $187.5K UAMS / $87.5K
flex).

**Year-2 milestones:** production platform live with paying-pilot cohorts by month 15;
integration story buyers ask for (SSO, CSV/API learner import, LMS/xAPI export); efficacy
readout #1 by month 20 (the sales asset, not just a paper); SOC 2 Type I observation
window started; first annual-license renewals — the single most important commercial
event of the year. **Hiring:** +1 product/ML engineer, +1 customer-success/pilot
manager, grants administrator to dedicated (can sit under COO), fractional CFO steps up;
total team ≈ 6–8. **Commercialization:** convert pilots to annual licenses (Section 3
targets), sign 1 anchor public-sector contract, apply for the **$100,000 AEDC Phase II
match**, and keep a live data room from month 18 onward so an exit in Year 3 is an
execution task, not an archaeology project.

---

## 3. Customer math — what $1M at end of Year 3 actually requires

**Which valuation logic applies.** For a company this size, two lenses:
- **ARR multiple (2–5×):** used by strategic/software buyers when revenue is truly recurring, gross margin ≥75%, growth ≥40–50% YoY, and net revenue retention (NRR) ≥100%. Realistic planning band for a tiny, niche, grant-adjacent SaaS: **2.5–3.5× ARR**. The 4–5× end requires growth and retention WayPoint must *prove*, not assert.
- **SDE multiple (2–3.5× seller's discretionary earnings):** used for tiny, founder-dependent businesses sold to individuals/small operators. **This lens mostly does not apply** — grant-funded R&D with salaried founders produces little clean SDE, and strategic buyers will price the ARR/IP/contracts, not the founders' add-backs. Don't model the exit on SDE.

**Target:** plan on **$300,000 ARR at ~3.3× ≈ $1.0M**, with a conservative floor of
**$400,000 ARR at 2.5× = $1.0M**. Anything below ~$250K ARR almost certainly prices
under $1M unless a buyer is paying for IP/contracts strategically.

**Three pricing scenarios to reach $300K ARR (the planning target):**

| Scenario | Price assumption | Customers needed for $300K ARR | For $400K ARR | Reality check |
|---|---|---|---|---|
| A. Organization licenses (employers, workforce boards, training providers) | $12,000/yr average per org | **25 orgs** | 34 orgs | At 15% annual logo churn, you must *close* ~29–30 orgs in the final year to *end* with 25. At a $25K enterprise ACV: 12 orgs ($300K) / 16 orgs ($400K) |
| B. Per-seat (B2B2C through orgs; direct-to-veteran is not the model) | $15/user/mo = $180/yr | **1,667 active paid seats** | 2,222 seats | At $25/user/mo ($300/yr): 1,000 seats. Consumer-grade monthly churn (3%+) destroys this; seats must ride on annual org contracts |
| C. B2G anchor contracts (state workforce agency, Guard/state programs, prime-contractor subcontracts) | $75K–$150K/yr per contract | **2–4 contracts** | 3–5 contracts | Procurement cycles run 6–18 months; buyers discount revenue that is one contract or >30% concentrated; a single $300K contract ≠ $300K of quality ARR |

**Recommended mix (the plan's actual target):** 1 anchor B2G contract at **$120K** + 10
organization licenses averaging **$12K = $120K** + seat add-ons/expansions of **$60K**
(≈ 333 seats at $180/yr) = **$300K ARR**, no customer >40% of revenue, three different
buyer types. Stretch to $400K by adding a second anchor or 8 more org licenses.

**Retention assumptions baked in:** B2B logo churn ≤10–15%/yr, NRR ≥100% via seat
expansion, gross margin ≥80% (hosting + support are cheap at this scale; services-heavy
delivery is what kills margin — cap onboarding services at <20% of revenue).

**Evidence a buyer will demand (LOIs are the weakest currency):** ≥2 renewal cycles on
the earliest cohort; paid-pilot→license conversion ≥40%; churn and NRR by cohort, not
blended; customer concentration table; pipeline ≥3× next year's target with named
stages; contracts assignable on change of control; security/privacy documentation; the
UAMS efficacy results as a defensibility asset. A folder of conference LOIs and
competition trophies moves price by approximately $0.

---

## 4. Risk mitigation register — top 12

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| 1 | **NSF PI employment rule** — PI must be >50% company-employed even on STTR; neither founder qualifies today | High (certain unless fixed) | Fatal to the NSF award | Decide the PI structure *before* award acceptance: hired company PI with Kalyani as UAMS co-PI, or Zac employment restructure. Get NSF program officer guidance in writing. Never sign the award hoping to sort it later |
| 2 | **IP ownership / UAMS claim scope** — if WayPoint touches Kalyani's UAMS duties, facilities, or funds, UAMS may claim title; ambiguity poisons diligence | Medium | Severe | Early BioVentures disclosure to force a written determination; founders' agreement + invention assignments before disclosure; if UAMS claims, negotiate the license/option (royalty stack, milestones, change-of-control consent) before Phase I spending starts |
| 3 | **Patent clock** — public GitHub repo since July 18, 2026; US inventor grace period runs to ~July 2027, most foreign rights already gone | High | Medium–High | BioVentures/IP-counsel evaluation completed by ~Q1 2027; no new public disclosures of improvements pre-filing; do not over-invest — protection stack is likely copyright + trademark + trade secrets + SBIR data rights, given software-patent (Alice) weakness |
| 4 | **Founder time** — Zac's full-time job + Guard drill/possible activation; Kalyani's UAMS load | High | High | Written availability budgets per founder per quarter; COO owns a continuity plan (research continuity sits with UAMS team; business ops documented so a 30-day Guard absence doesn't stall payroll/reports); no milestone may depend on one founder's unshareable knowledge |
| 5 | **Single-grant dependency** — Phase I→II gap or a Phase II decline starves the company | Medium–High | Severe | Revenue work starts in Phase I, not after; AEDC match + competition/prize income as bridges (see `grants-50.md` Phase 0); keep fixed costs grant-shaped (contractors before FTEs until Phase II); parallel non-NSF tracks (DoD open topics, ED/IES watch) kept warm at low effort |
| 6 | **University negotiation speed** — license + cooperative agreement + subaward paperwork eats the award window | High | Medium | Start BioVentures/UAMS sponsored-programs talks 6+ months before the target cycle; use template STTR IP-allocation language; escalate through ASBTDC/Science Venture Studio relationships; build schedule slack into Year-1 milestones |
| 7 | **COI / outside-activity approvals** — Kalyani (UAMS) and Zac (employer/Guard) approvals denied or conditioned | Medium | High | File disclosures early, accept management plans, zero employer time/equipment/information in the company, document everything; if Kalyani's company equity is restricted, restructure her role (advisory vs. equity) with counsel — don't improvise |
| 8 | **Veteran-user data & privacy** — learner records, service history, and assessment data are sensitive; a breach or sloppy consent kills trust and contracts | Medium | Severe | Data minimization by design, de-identified research datasets, encryption in transit/at rest, role-based access, IRB-grade consent language in product, vendor DPAs, incident-response plan, SOC 2 path in Phase II; never ingest VA/DoD systems data |
| 9 | **Free competition** — O*NET, SkillBridge, CareerOneStop, LinkedIn Learning, Coursera, and every state's free tools set the price anchor at $0 | High | High | Sell what free tools don't do: validated translation for *this* employer's roles, measured learning gain, cohort analytics for workforce boards, and human-services integration. Compete on measured outcomes and B2B reporting, never on "we have a course catalog" |
| 10 | **Research null result** — adaptive engine fails to beat the deterministic baseline | Medium | High | Pre-registered fallback (Section 2): sell validated translation + retrieval scheduling; design Phase I so the gold-standard dataset and evaluation harness are durable assets regardless of outcome; report honestly — NSF Phase II panels punish hidden nulls worse than nulls |
| 11 | **Compliance failure** — timekeeping, cost segregation (marketing on grant funds), SAM lapse, subaward monitoring gaps | Medium | High | Bookkeeper + grants administrator from month 1 (Section 1); monthly compliance prompts; annual outside review of grant books before NSF reporting; marketing spend visibly fenced to non-grant funds |
| 12 | **Customer concentration / procurement stall** — one anchor contract = the company; public buyers slip quarters routinely | Medium–High | High | The Section-3 mix caps any customer at 40% of ARR; maintain 3 buyer categories in parallel; contract terms with paid pilots and auto-renewal language; never hire ahead of a government signature |

---

## 5. Exit strategy — $1M by end of Year 3

**Who buys companies like this (categories; examples are illustrative of the buyer
universe, not expressions of interest):**
- **Workforce-system vendors** — firms selling case-management/career platforms to state workforce agencies and local boards; they buy a differentiated front door (skills translation + learning pathways) and your board relationships.
- **Staffing and talent firms** (national/regional staffing, veteran-focused recruiting firms) — they buy a pipeline-qualification asset: pre-assessed, upskilled veteran candidates with evidence attached.
- **Edtech / workforce-learning platforms** (enterprise learning, apprenticeship and upskilling platforms, LMS ecosystems) — they buy the translation engine, the gold-standard dataset, and the efficacy evidence as a feature moat.
- **Defense and training contractors** (primes and mid-tiers with transition/training contracts) — they buy past performance, a differentiated technical approach for bids, and cleared-adjacent domain credibility (Zac's background is a bid asset; manage the ethics wall scrupulously).
- **Veteran-service platforms and nonprofits with product arms** — they buy mission reach plus contracts; expect lower multiples and longer courtships.

**What they actually pay for, in order:** (1) recurring, renewing ARR with defensible
retention; (2) assignable contracts, especially public-sector anchors; (3) clean,
exclusively owned-or-licensed IP with a documented chain (repo history, assignments,
the UAMS license surviving change of control); (4) proprietary data assets — the SME
gold-standard translation dataset and learning-gain evidence; (5) the team, only if the
founders stay for a transition (expect an earn-out or 6–18-month retention component in
a deal this size — model the $1M as part cash at close, part earn-out, and negotiate
accordingly).

**Acquirable from day 1:** Delaware C Corp (stock sale simplicity; keep the AR
principal-place footprint for AEDC), founders' agreement + IP assignments signed before
any disclosure, BioVentures license with **change-of-control and assignment language
negotiated at signing** (a license that dies or re-prices on acquisition can zero the
exit), trademark filings on the brand, monthly financial close and a standing data room
from month 18, metrics hygiene (one definition each for ARR, churn, NRR, cohort — never
restated retroactively), and no friends-and-family SAFEs or side letters with weird
consents.

**Honest probability note.** $1M at end of Year 3 is **plausible but a stretch — call it
a 15–25% outcome on this plan executed well**, and under ~5% if the company reaches
month 18 without paying customers. It is not fantasy: $1M is a small tuck-in/asset-sale
number, and niche IP + one anchor contract + $300K ARR genuinely clears it with the
right buyer. But three things must *all* go right: (1) Phase II lands and the efficacy
data is real and positive; (2) commercial work starts during Phase I so renewals exist
by Year 3 — a company whose first sale is in Year 3 sells for its IP, not $1M; (3) the
UAMS license and IP chain are clean enough that diligence takes weeks, not quarters. If
any leg fails, the realistic fallback exits are a smaller asset sale ($150K–$500K) or a
durable lifestyle business — both respectable, neither should be dressed up as the plan.

---

*Assumptions flagged once, globally: award amounts ($305K / $1.25M) and STTR budget
floors (≥40% company / ≥30% institution) are from NSF's current published
solicitation/eligibility pages; all internal budget splits, prices, churn rates,
multiples, customer counts, and probabilities are planning estimates built for this fact
pattern, not quotations or predictions. The competition analysis that accompanied this
plan in research lives in `competitions.md`, with UNVERIFIED items flagged for
re-checking before any entry fee or founder time is committed.*
