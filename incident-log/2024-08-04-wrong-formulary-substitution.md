# M&M Case — Wrong-Formulary Substitution

**Date discussed:** August 7, 2024
**Chair:** Holloway
**Presenter:** PGY-2 Hospital Medicine resident

---

## Presenting

72-year-old patient on chronic warfarin, admitted for cellulitis. Home anticoagulant was substituted with apixaban on admission per "convenience" without proper conversion or INR monitoring. Patient developed a subdural hematoma after a fall on hospital day 4. Survived with neurosurgical evacuation.

## Chief complaint

Lower extremity cellulitis (admission); altered mental status (hospital day 4).

## History of present illness

- HD-1: admitted with cellulitis. Home medications include warfarin (for chronic atrial fibrillation, on for 6 years; INR target 2-3). On admission orders, the admitting team listed apixaban 5 mg BID instead of warfarin, citing "easier monitoring." No conversion calculation was done. Pharmacy reviewed the orders; the staff pharmacist on duty flagged it but the call was not returned by the admitting team for 14 hours.
- HD-2: warfarin discontinued; apixaban started.
- HD-3: patient appears stable; cellulitis improving on antibiotics.
- HD-4 0230: patient found on the floor next to the bed. Witnessed unwitnessed fall; head strike implied by location. Reported confusion. STAT head CT shows acute subdural hematoma.
- HD-4 0345: neurosurgery consult; OR.
- HD-4 0700: patient out of OR, ICU.

## Past history

- Atrial fibrillation, on warfarin x 6 years (well-controlled, no prior bleeds).
- HTN, controlled.
- Mild gait instability per outpatient PT note.

## Exam / objective findings

- Pre-admission INR: 2.4 (therapeutic).
- INR on admission: not checked (it was on the admission orders but cancelled when warfarin was held).
- No bridging considered or documented.
- Apixaban 5 mg BID started without renal-adjustment check (patient's CrCl was 38, which would call for dose adjustment in some indications — *not* this one, but the calculation was not performed).

## Assessment

This is a medication reconciliation failure with multiple contributing factors.

1. **Inappropriate substitution.** Switching from warfarin to apixaban on admission, for "convenience," was not clinically indicated. The standard practice is to continue the home regimen unless there is a clinical reason to change.
2. **No conversion plan.** Even when a switch is appropriate, there is a recommended washout/transition strategy. This was not followed.
3. **Pharmacy flag not honored.** Lisette Bouchard, the staff pharmacist on duty, identified the issue and called the admitting team. The call was returned 14 hours later, after the apixaban was already underway.
4. **No INR check.** Should have been baseline.
5. **No fall-risk re-assessment** after the anticoagulant change.

## Contributing factors

- The order set for "atrial fibrillation, anticoagulated" had apixaban listed as a default option in the EHR. Lakshmi Iyer has since changed this.
- Pharmacy interventions did not have a clear escalation pathway when the team did not respond.
- Admission medication reconciliation was being done by the admitting resident solo without pharmacy participation in real time.

## Plan (action items)

| # | Action | Owner | Status |
|---|---|---|---|
| 1 | Remove "default" anticoagulant suggestions from order sets | Iyer + Chen | Done (Aug 2024) |
| 2 | Establish a 4-hour escalation SLA for unresolved pharmacy interventions | Achebe | Done (Sept 2024) |
| 3 | Pilot pharmacy-led medication reconciliation on admission for high-risk meds (anticoagulants, insulin) | Achebe + Lemieux | Pilot completed; expanded house-wide Q2 2025 |
| 4 | Anticoagulation stewardship CME module added to onboarding | Foxworth + Achebe | Done |

## Discussion

Achebe (pharmacy): "The system was supposed to catch this, and it did. The pharmacist flagged it. The flag did not generate a response in time. The intervention exists. The escalation pathway did not. The escalation pathway exists now."

Holloway: "I want us to be honest about this — this was not 'oh, the resident made a mistake.' The system invited this mistake by suggesting apixaban as a default in an order set, by not requiring a co-signed conversion plan, and by allowing pharmacy interventions to wait. The resident's individual choice was the symptom; the order set was the cause."

What we would do the same: pharmacy's identification of the issue was correct and timely. The OR response after recognition was excellent. The patient survived.

---

## Software analog

Going around the formulary. Substituting an "approved" alternative for an established working solution because it seemed *more convenient*, without doing the conversion math. The flag from the safety system existed; it didn't have an escalation pathway; the change went through.

The engineering version: replacing a battle-tested library with a "newer/easier" alternative on the same PR that was supposed to be a small change, without checking that the conversion behavior was equivalent. The dependency-review automation flags it. The reviewer doesn't get back to the comment for two days. Production uses the new behavior in the meantime. Something subtle breaks.

Defense: order-set defaults removed (don't make the wrong choice default); escalation SLA on safety flags; pharmacy-led real-time reconciliation (independent verification at the point of change).
