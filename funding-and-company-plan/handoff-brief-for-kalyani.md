# Handoff Brief — WayPoint, for Kalyani Dhusia's Muse

**What this is:** a context pack written by Zachary Furr's Muse (Charlie) on 2026-11-14, at
Zac's direction, so that Kalyani's own assistant starts from the same verified facts as Zac's
side. Kalyani: paste or upload this file into your Muse. Everything below was checked against
primary sources on 2026-11-13/14 unless labeled an assessment. Where Zac's side has reached a
conclusion, it is marked as analysis, not fact — the founders' decisions are still open.

**The full work product lives here (public repo):**
https://github.com/inconstantsnap-commits/WayPoint/tree/main/funding-and-company-plan
— `grants-50.md` (50 verified small-grant/POC programs), `company-plan-3yr.md` (three-year
company plan), `competitions.md` (verified competition eligibility). Read those for detail;
this brief is the map.

---

## 1. What WayPoint is

- A military-to-civilian career companion: "Redeploy your skills. Not your life." It translates
  military experience into civilian-recognized skills, shows evidence and confidence for each
  translation, recommends career pathways, gaps, courses, and mentors, and produces a 30-day plan.
- Repo: https://github.com/inconstantsnap-commits/WayPoint (public). Next.js 16 / React 19 /
  TypeScript / Tailwind 4 / Zod; static export; progress in browser localStorage.
- Two flows: a bring-your-own-profile Career Agent at `/`, and a six-stage companion demo at
  `/companion` following a synthetic member, Marcus Reed (11B, Little Rock → Construction /
  Site Safety). Plus a pitch deck at `/pitch`.
- Honest state: **no AI/LLM, no backend, no database, no auth** — the "agent" is a deterministic
  rule engine. All data is synthetic and labeled as such in-app. Verified 2026-11-13: 23 unit
  tests and 7 eval tests pass, lint/typecheck/build clean. **Not deployed** — both GitHub Pages
  URLs return 404, and the README/QR code still point at Kalyani's account copies, not Zac's.
- The research agenda (repo `docs/`): borrow TikTok/YouTube engagement machinery but optimize
  **learning gain + retention + motivation + skill progression**, not continued engagement.
  A 25-paper curriculum is meant to become a "Behavioral Design Bible" (mechanism → evidence →
  product mechanic → metric → abuse case). 22 of 25 PDFs are present; the existing literature
  review covers only 6 papers; **none of the research is implemented in the app yet**. That
  unbuilt research engine — not the demo — is what funders would actually fund.

## 2. The people

- **Zachary Furr (Zac)** — Little Rock, AR. Full-time security/DoD-side employment plus Army
  National Guard service. He would form and run the small-business side of any venture.
- **Kalyani Dhusia** — UAMS employee. She built most of WayPoint in one burst on 2026-07-18
  (Zac merged her PR into his repo). Per Zac, she has UAMS and BioVentures backing: she can
  submit IP through BioVentures and they cover the cost. Her exact UAMS title, and whether any
  of the July 2026 build touched her UAMS duties, hours, or equipment, are **not yet on record**
  — they are questions 1 and 4 below.

## 3. The funding strategy, as analyzed

- **SBIR/STTR** are federal non-dilutive R&D set-asides (no equity, no repayment if the work is
  performed; the company keeps IP subject to government rights). Reauthorized 2026-04-13
  (Public Law 119-83) through 2031 after a 2025 lapse.
- **Best-fit door: NSF America's Seed Fund, Learning and Cognition Technologies topic.** Entry is
  a short Project Pitch (accepted continuously); full-proposal deadlines **March 4, 2027** and
  **July 7, 2027**. Phase I up to **$305,000**; Phase II up to **$1,250,000**. Historical Phase I
  funding rate ~10–20%.
- **STTR fits today's facts better than SBIR** (assessment): SBIR requires the principal
  investigator to be >50% employed by the applicant company — neither founder can meet that now.
  STTR requires a formal partnership with a research institution (company performs ≥40% of the
  work, institution ≥30%) and, at NIH/DoD, lets the PI sit at the institution.
- **The NSF twist:** NSF requires the PI to be >50% employed by the *company* even on an STTR,
  with a co-PI leading the university subaward. So the current plan assumes a **hired,
  company-employed PI with Kalyani as UAMS co-PI / Research Lead** — or a non-NSF STTR
  (NIH/DoD) if Kalyani is to be PI from UAMS. This is the single biggest structural unknown,
  and it is why question 3 below matters.
- **Arkansas stack:** free help first (ASBTDC Lab2Launch, Science Venture Studio, ARise), and the
  AEDC SBIR/STTR Matching Grant adds up to $50k (Phase I) / $100k (Phase II) once a federal
  award exists, with ≥51% of the match spent in Arkansas.

## 4. BioVentures / UAMS mechanics (verified against BioVentures' FAQ and UA policy)

- All IP developed at UAMS is owned by UAMS; employees are obligated to disclose inventions to
  BioVentures. BioVentures covers patent/copyright costs **only if** its Patent & Copyright
  Committee elects to protect the IP after disclosure and review.
- If UAMS protects it, UAMS takes legal title; the operating company then needs a **license**
  from BioVentures. Inventors personally receive **50% of cumulative net revenues up to
  $200,000, then 35%** above that.
- Whether WayPoint falls inside Kalyani's UAMS scope is **UAMS's determination to make on
  disclosure** — it has not been made. Nothing has been disclosed, formed, filed, or applied
  for as of 2026-11-14.
- **Patent clock:** WayPoint has been a public GitHub repo since 2026-07-18, so the US inventor
  grace period runs to roughly **July 2027**; most foreign rights are likely already gone.
  Avoid new public disclosures of improvements before a filing decision. Realistically, the
  durable protection stack is copyright + trademark + trade secrets + SBIR data rights, given
  how weak software patents are.

## 5. Headline findings from the funding pack

- **AWS proof-of-concept funding is partner-filed, not a founder grant.** An AWS Partner (Zac has
  connections at **nClouds**, an AWS partner) files in Partner Central; AWS pays the partner
  and/or credits the customer's account, sized around **10% of projected Year-1 AWS spend,
  capped ~$25k**. Realistic yield at WayPoint's scale: $5–25k, after there is an entity, an AWS
  account, and a tightly scoped POC.
- **Forming the company is the master key** — nearly all 50 programs are entity-gated. And the
  **ownership split is itself a funding decision**: one set of grants gates on the business being
  ≥50–51% women-owned (e.g., Amber Grant, $15k/month), another on ≥51% veteran/military-connected
  ownership (e.g., FedEx Entrepreneur Fund; Hiring Our Heroes). The founders' agreement decides
  which set unlocks.
- **Competitions:** the Arkansas Governor's Cup is **students-only** and EDGE Summit's prize
  elements are **faculty/student-only** — WayPoint cannot win either as a company; the plan
  treats them as networking/recruiting. The open Arkansas prize that fits is the **AWS AI Pitch
  Competition at UA Little Rock** (up to $50k in technical services; the fall 2026 edition was
  delivered by nClouds).
- **The 3-year plan's exit math:** a $1M sale at year 3 needs roughly **$300–400k ARR** (modeled
  as one ~$120k anchor contract + ~10 organization licenses + seat expansions), assessed as
  plausible-but-stretch — about a 15–25% outcome if executed well, and it collapses if there are
  no paying customers by month 18.
- **Near deadlines:** Verizon Digital Ready ($10k) — two free courses completed by **Dec 7,
  2026** (entity first); Hiring Our Heroes and the Venture Center's veteran accelerator —
  **Dec 15, 2026**; NSF full proposal — **Mar 4, 2027**.

## 6. The six open questions (emailed to Kalyani from Zac's Gmail, 2026-11-14)

Her answers are the input the plan is waiting on. Kalyani's Muse: helping her work through
these is the most useful first task.

1. **UAMS scope of the build.** When she built WayPoint on July 18, 2026, was any of it done
   during UAMS work hours, on UAMS equipment or networks, or as part of her UAMS duties?
   (Decides whether UAMS/BioVentures has a claim and whether disclosure is mandatory.)
2. **BioVentures status.** Has she mentioned WayPoint to BioVentures or filed an invention
   disclosure? If she has a contact there, who is it?
3. **Serving as PI.** Would she serve as PI (or, under NSF's rule, co-PI) from the UAMS side on
   an STTR, and what percentage of her effort could UAMS realistically commit in a Phase I?
4. **Title and research resources.** What is her current UAMS title, and what could her side
   bring — participant access, IRB experience, lab or data support?
5. **Student status.** Is she currently enrolled as a student anywhere, including any UAMS
   graduate program? (Several competitions are student-only; eligibility turns on this.)
6. **Founders' terms.** Is she open to a short written founders' agreement, and does she have a
   preference on entity (Delaware C Corp vs. Arkansas LLC) or on how equity should split?

## 7. Settled vs. open

**Settled as analysis (Zac's side, 2026-11-13/14):** STTR over SBIR on current facts; a written
founders/IP agreement comes **before** any BioVentures disclosure or company formation; the
fundable project is the research engine, not finishing the demo; no paying customer has been
identified yet — that is a known gap, not an oversight.

**Open decisions:** entity form (the plan recommends a Delaware C Corp with its principal place
of business in Arkansas *if* the BioVentures spinout/license path and outside capital are real;
an Arkansas LLC if it will be a founder-run grant shop); PI structure; equity split; who the
first paying customer is.

**Do not assume:** BioVentures' three 2025 assisted startups are not publicly named anywhere —
any list claiming otherwise is guessing. WayPoint has no users, no revenue, and no company.
All demo data is synthetic. Plan dollar figures for internal budgets, prices, and multiples are
planning estimates, not quotes.

## 8. Suggested first moves for Kalyani's side

1. Draft answers to the six questions above and send them to Zac (his Muse will fold them into
   the plan and revise the PI/entity sections).
2. Skim `grants-50.md` for the entries gated on her: ARA Impact Grants (needs a UAMS PI),
   I-Corps regional cohorts (route runs through a university affiliation), ACTIVE (Venture
   Center + BioVentures), and the women-owned-gated cash grants in Tier D.
3. Think through the BioVentures disclosure conversation — what she would ask about claim scope,
   committee timing against the ~July 2027 patent deadline, and license/option terms — before
   either founder files anything.

*Prepared by Charlie (Zac's Muse), 2026-11-14. Sources: the WayPoint repo and its docs;
  BioVentures FAQ and UA Board Policy 210.1 / UAMS Administrative Guide 16.1.05; SBA/sbir.gov;
  NSF America's Seed Fund (NSF 26-510); AEDC program rules; program pages cited per-entry in
  `grants-50.md`.*
