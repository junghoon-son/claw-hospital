# SBAR Handoff

> *"Use SBAR. Every time. Even if you think you don't need it."* — **Holloway**

Handoff is the transfer of patient care responsibility from one provider to another. It is also, by analogy, the transfer of any work in progress from one engineer to another, or the recording of a complete state for someone else to pick up.

The single biggest source of preventable harm in hospital medicine is bad handoffs. We standardize on **SBAR**.

## SBAR

| Letter | Means | What goes here |
|---|---|---|
| **S** | Situation | Who, where, why now |
| **B** | Background | Relevant history; what's been done |
| **A** | Assessment | What you think is going on |
| **R** | Recommendation | What needs to happen next |

## Example (clinical)

> **S:** Mr. Donaldson, 87, on 3-East bed 12, here for a CHF exacerbation, hospital day 3.
>
> **B:** Past medical history of CHF (EF 35%), CKD stage 3, A-fib on apixaban. Was diuresed aggressively yesterday and today; net negative 3.5L. Creatinine bumped from 1.4 to 1.9. Earlier today became mildly hypotensive to systolic 95s, held home lisinopril.
>
> **A:** Likely over-diuresed; hypotension and AKI from volume depletion in the setting of underlying CKD. Stable now, mentating well.
>
> **R:** Hold further diuretics overnight, hold lisinopril, recheck BMP at 0500. Watch for hypotension. If MAP drops below 65, give 250 mL bolus and call me. Continue telemetry. We'll reassess in the morning.

## Example (software)

> **S:** Checkout API has been showing intermittent 500s since 14:00 UTC, affecting ~2% of orders.
>
> **B:** Started after this morning's deploy of v2.41 (added retry logic to the payment client). Errors are clustered in pods that have been running >2 hours. Memory profile shows growth in retry queue size.
>
> **A:** Likely memory leak in the new retry logic — the queue isn't draining when payment auth fails repeatedly.
>
> **R:** Don't roll forward. If the next 30 minutes show >5% error rate, roll back v2.41 (Helm release `checkout-2.41`). I've got a fix in branch `fix-retry-leak` that needs review before merging. Page me if it spikes.

## Rules

1. **Verbal + written.** SBAR is spoken; the chart / ticket has the same content. Don't rely on memory.
2. **Both parties present.** No drive-by handoffs. The receiver acknowledges with a teach-back.
3. **Time-bounded.** A handoff has a beginning and an end. Don't trickle information across the next two hours.
4. **No interruptions.** Schaeffer has tracked this; interrupted handoffs miss critical information.
5. **For high-acuity patients/cases, do it bedside / in the actual environment.** The information density is higher when you're looking at the system together.

## Handoff failures (real, anonymized, all in M&M files)

- "I forgot to mention the IVF was running, and the patient got 4L overnight."
- "The night team didn't realize the troponin had bumped because nobody walked through the labs."
- (software) "I forgot to mention I'd disabled the alert overnight."
- (software) "The receiver thought we were rolling forward; I thought we were holding."

Each one of these became an M&M case. Each one was preventable with disciplined SBAR.

---

*Always SBAR. Always written + verbal. Always teach-back.*
