# WayPoint — Beta Plan

Prepared 2026-12-02 by Charlie (Zac's Muse), at Zac's request. Companion to
`company-plan-3yr.md` — the beta is the customer-discovery engine that plan's Phase I
commercialization track assumes. Nothing in this plan has been launched, deployed, or
recruited for; it is a plan, and the gates below say what needs whose go-ahead.

## 0. The gate at the top

**WayPoint is not deployed.** Both GitHub Pages addresses return 404, and the README,
pitch deck, and QR code point at Kalyani's account copies, not Zac's. A beta cannot start
until the site is live under one account with the links fixed. That step has been offered
and is awaiting Zac's explicit go — it is gate zero for everything below, and this plan
does not authorize it.

## 1. What the beta tests — and what it does not

The beta tests **the product that exists**: the deterministic Career Agent (`/`) and the
six-stage Companion (`/companion`), used by real transitioning service members, Guard and
Reserve members, and recent veterans bringing their own profiles.

It does **not** test the adaptive research engine from `docs/` — that does not exist yet.
The beta's job is threefold:

1. **Product validation** — do real users get translations they trust and a plan they use?
2. **Customer discovery** — the exact gaps Kalyani named on 2026-11-14: market research,
   customer discovery, price point, financial decisions with risk mitigation.
3. **Preliminary data for funding** — translation-accuracy ratings and engagement signals
   that strengthen an NSF Project Pitch and an I-Corps application, and feed the Phase I
   study design in `company-plan-3yr.md`.

## 2. Hypotheses and pass thresholds

| # | Hypothesis | Measure | Pass |
|---|---|---|---|
| H1 | Skill translations are accurate enough to trust | % of a user's translated skills they approve without edit; SME rating of a 5-profile gold-standard subset | ≥70% approved unedited; SME agreement reported, target F1 ≥0.8 |
| H2 | Invited users activate | % of invitees who complete profile → translated skills → 30-day plan in their first session | ≥60% |
| H3 | The companion flow holds people | % of Wave 1 users finishing all six stages within 14 days | ≥40% |
| H4 | Users find it genuinely useful | Exit survey: SUS score; "would you recommend this to another transitioning member?" | SUS ≥68; ≥50% yes |
| H5 | Someone will pay, at some price | Structured interviews: ≥10 users + ≥3 organizational contacts, price-point laddering | A stated price range from a majority of org contacts — any number is a pass; silence is the fail |

A hypothesis that fails is still a successful beta if the failure is measured and
explained — that is what the Phase I fallback in the company plan is built on.

## 3. Cohorts and recruiting

- **Wave 0 — internal (week 1):** the founders plus 3–5 friendly testers. Purpose is
  breakage, not evidence.
- **Wave 1 — closed beta (weeks 2–4):** 15–25 users. Recruited personally, onboarded in
  two sub-waves so support load stays sane.
- **Wave 2 — expanded closed beta (weeks 6–8):** 50–100 users, only if H2–H4 are trending
  to pass in Wave 1.

**Eligibility:** active duty within 12 months of separation, Guard/Reserve at any stage,
or veterans within ~3 years of transition; 18+; US-based.

**Channels:** Zac's Guard and veteran networks (personal invitation, off-duty, voluntary —
no command involvement and no implied endorsement), Little Rock–area veteran service
organizations, ASBTDC / VOSBA veteran-founder networks. Kalyani's INBRE students are
**not** the target user; they can serve as Wave 0 usability pre-testers only, and their
data is never pooled with the real cohort.

## 4. Readiness checklist (before Wave 1 invites)

- [ ] **Gate zero:** deploy under one account; fix README / pitch / QR links; verify the
      live URL on a phone.
- [ ] Beta banner on the site: "Beta — courses and mentors shown are illustrative samples;
      WayPoint does not submit applications for you."
- [ ] Feedback loop: a short Google Form linked from the app (per-stage comments + bug
      reports), plus a monitored support email.
- [ ] Instrumentation decision — the honest gap: today the app stores progress only in
      the user's own browser (localStorage), so H2/H3 cannot be measured server-side.
      Two options: (a) add lightweight, privacy-respecting flow analytics (a small code
      change, est. days not weeks), or (b) run Wave 1 on structured self-report (check-in
      forms at days 1, 7, 14). Option (a) is recommended before Wave 2; (b) is acceptable
      for Wave 1 and keeps the beta honest about its own limits.
- [ ] Mobile + accessibility pass (most testers will be on phones).
- [ ] Known-limitations note shown to testers: mentor requests save on their device only;
      the interview Record button is disabled; no listing is verified open.
- [ ] GitHub Issues opened with a `beta` label as the single bug log.

## 5. Instruments

1. **Intake form** (Google Form): branch/MOS, months to separation or time since,
   target civilian field, one-line goal. No sensitive documents — **never collect DD214s,
   SSNs, or service records; a hard rule, stated to testers up front.**
2. **Translation review:** users already approve/edit/reject each translated skill inside
   the product; the exit survey samples their reasons. Separately, 5 anonymized profiles
   get SME-rated (Kalyani coordinates raters) as the gold-standard subset for H1.
3. **Check-ins** at days 1, 7, 14 (form or message): stage reached, biggest friction,
   one thing missing.
4. **Exit survey:** SUS (10 standard items), usefulness, recommend intent, open text.
5. **Interviews:** 30 minutes each — 8–12 users and 3–5 organizational contacts (unit
   transition coordinators, veteran nonprofits, employers) for the H5 price-point work.
6. **Beta report:** results vs. the H1–H5 thresholds, top friction themes, fix list,
   and a go/no-go recommendation for paid pilots.

## 6. Timeline (8 weeks from gate zero)

| Week | Work |
|---|---|
| 0 | Deploy + readiness checklist + instruments built |
| 1 | Wave 0 internal; fix breakage |
| 2–4 | Wave 1: recruit, onboard, check-ins, interviews begin |
| 5 | Wave 1 analysis; fixes; Wave 2 go/no-go against H2–H4 trend |
| 6–8 | Wave 2 (if go); remaining interviews; beta report |

## 7. Roles

- **Zac:** recruiting through Guard/veteran networks, tester communications, the
  organizational/buyer interviews.
- **Kalyani:** instruments and analysis, SME-rating coordination — her research-lead role.
  Her beta work is company-side; it stays off UAMS time and resources unless her
  outside-activity approvals cover it, and her PI-waiver question is separate from this.
- **Charlie:** readiness fix list, survey/check-in builds, issue triage, analysis support,
  the beta report.

## 8. Risks and mitigations

- **Dead links (highest):** gate zero exists because of this; no invite goes out until
  the live URL is verified on a phone.
- **Synthetic data mistaken for real:** banner + limitations note; courses/mentors are
  labeled samples everywhere they appear.
- **Unmeasurable metrics:** the instrumentation gap is named in §4, not papered over.
- **Low completion:** small cohort, personal onboarding, three scheduled check-ins,
  no guilt mechanics — the research agenda's ethics floor applies to the beta too.
- **Privacy:** no accounts, profile data stays in the tester's browser, surveys collect
  only what the tester volunteers. The DD214/SSN rule is absolute.
- **Guard optics:** voluntary, off-duty, personally invited; no unit channels, no
  command endorsement implied or sought.
- **Scope creep:** the adaptive engine, real mentor matching, and application submission
  are out of scope for this beta, however often testers ask.

## 9. Budget

Effectively $0: GitHub Pages and Google Forms are free. Optional: a ~$10 thank-you gift
card per Wave 1 tester (~$250 total, from non-grant funds — grant money cannot pay for
this), and an optional custom domain (~$15/yr). Gift cards are Zac's call.

## 10. What the beta feeds

- **Company plan:** Wave 1/2 evidence is the on-ramp to its "3 paid pilots or LOIs by
  Phase I month 12" milestone; H5 interviews produce the first real price point.
- **NSF Project Pitch:** H1 translation accuracy + H3 engagement are the preliminary-data
  paragraphs the pitch currently lacks.
- **I-Corps:** the interview set doubles as the regional I-Corps application evidence —
  and customer discovery is the program's core requirement.
- **Kill/pivot value:** if H1 or H4 fails clearly, that is learned in 8 weeks for ~$250
  instead of in a Phase I year for $305k.

## Decisions needed from Zac

1. **Gate zero:** authorize deployment + link fixes (standing offer since 2026-11-13).
2. Cohort size and which recruiting channels he is comfortable using personally.
3. Gift cards for Wave 1 testers, or not.
4. Run the beta under the founders' own names pre-entity (recommended — no sales, no
   payments collected, keeps the entity decision on its own track), or wait for formation.
