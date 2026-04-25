# M&M Case — Handoff Failure Leading to Over-Diuresis

**Date discussed:** January 25, 2025
**Chair:** Holloway
**Presenter:** Sundaram (Chief Medicine Resident)

---

## Presenting

68-year-old admitted for CHF exacerbation. Aggressive diuresis on day 2 by the day team. Night float team continued the diuresis without re-assessment. Patient developed AKI and pre-renal hypotension overnight. Recovered with fluids and dose adjustment.

## Chief complaint

Shortness of breath, lower extremity edema (admission).

## History of present illness

- HD-1: admitted with CHF exacerbation. EF 30%. Ictal weight 4 kg above dry weight.
- HD-2 0700: day team rounds. Plan: continued IV furosemide 80 mg q12h with goal net negative 1.5 L.
- HD-2 evening (1700): patient appears to be diuresing well. Day team signs out to night float at 1900. Verbal sign-out: "Mr. [redacted], CHF, doing well, continuing diuresis."
- HD-2 night: night float, busy with multiple admissions, continues the diuretic order. Does not re-check creatinine. Does not re-assess volume status.
- HD-3 0500: nursing notes blood pressure 92/55 (down from baseline 134/82). Calls night float. Night float gives a 250 mL bolus. Doesn't hold further diuretic.
- HD-3 0700: day team back on. Creatinine 2.1 (was 1.4 at admission). Lactate normal but trending up.
- HD-3: diuretic held; gentle fluids; metabolic recovery over 24-48 hours.

## Past history

- HFrEF, EF 30%
- CKD stage 3 (baseline creatinine 1.4)
- HTN, CAD, atrial fibrillation on apixaban

## Assessment

This is a handoff failure.

1. **Sign-out was inadequate.** "Doing well, continuing diuresis" is not a sign-out. There was no SBAR. There was no specific recommendation about when to *stop* diuresing.
2. **No clear stopping criteria.** The day team had a goal ("net negative 1.5 L") but did not communicate the safety boundaries (when to hold).
3. **Night float continued the plan without re-assessment.** Standard for stable patients is reasonable; for patients on aggressive diuresis with CKD, more vigilance was needed.
4. **Hypotension at 0500 was managed reactively** (single bolus, no broader re-evaluation, no recheck of creatinine).

## Contributing factors

- Volume of work that night (5 admissions for night float).
- The verbal sign-out culture in this team had drifted to "headlines only" rather than structured SBAR.
- No protocol-driven stopping criteria for inpatient diuresis in CKD patients.

## Plan (action items)

| # | Action | Owner | Status |
|---|---|---|---|
| 1 | Mandatory SBAR template for hospital medicine handoffs | Adeyemi | Done (Q1 2025) |
| 2 | Diuresis dashboard in the EHR (weight trend, ins/outs, creatinine) for patients on q12h+ IV diuretics | Iyer + Chen | Done (Q2 2025) |
| 3 | Stopping criteria template for diuresis orders ("hold for SBP <100, creatinine bump >0.3, urine output <0.5 mL/kg/hr") | Adeyemi + Connie Park | Done (Q1 2025) |
| 4 | Audit handoff quality monthly via observed sign-out | Sundaram + Foxworth | Ongoing |

## Discussion

Mwangi: "We talk about handoffs every cycle. The drift away from structure happens when the team is busy. The structure protects you precisely *when* you are busy. We will hold the line."

Sundaram: "I want to acknowledge that the night-float team was working under heavy load. The system gave them an incomplete picture; they responded reasonably given that picture. The lesson is to send a complete picture, not to ask the night team to be heroic."

What we would do the same: the day-team's diuresis goal was clinically appropriate; the dose was not unreasonable; the moment recognition occurred (the 0500 BP), a response began. The patient recovered.

---

## Software analog

The "shipping handoff" version. A change in flight at end of business hours; the day team passes it to the night team with a one-liner ("the rollout is going well, keep an eye on it"); no specific failure modes called out; no stopping criteria; no re-assessment timer. By morning the rollout has gone too far in the wrong direction and the morning team finds the metric in the red.

Defense: structured handoff (SBAR equivalent: situation, background, assessment, recommendation including stopping criteria); dashboards that surface the relevant trend automatically; protocol-driven stopping criteria built into the rollout itself.
