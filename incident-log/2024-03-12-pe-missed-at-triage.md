# M&M Case — Pulmonary Embolism Missed at Triage

**Date discussed:** March 13, 2024
**Chair:** Holloway
**Presenter:** Sundaram (then PGY-2)

---

## Presenting

55-year-old patient with known anxiety disorder, presenting to the ED with chest pain and dyspnea, initially triaged as ESI Level 4 ("anxiety attack"). Re-triaged to Level 2 forty minutes later when SpO2 was checked and found to be 84%. Diagnosed with extensive bilateral PE; survived with anticoagulation and no thrombectomy.

## Chief complaint

Chest pain, shortness of breath.

## History of present illness

- 1430: arrives by self-conveyance to triage. Reports chest pain (sharp, sudden onset 2 hours ago), shortness of breath. Triage RN performs initial assessment. PMH: anxiety disorder, on SSRI. The history of "panic attacks" is documented prominently.
- 1432: triage RN assigns ESI Level 4. Vitals: HR 108, BP 134/82, RR 22, T afebrile, SpO2 — *not documented at triage.*
- 1450: patient placed in fast-track hallway treatment area.
- 1505: hallway nurse checks vitals, gets SpO2 of 87%. Recheck on a different probe: 84%.
- 1510: patient moved to bed. ESI re-triaged to Level 2. Provider eval.
- 1530: D-dimer ordered, returns markedly elevated.
- 1545: CT-PE shows extensive bilateral PE.
- 1555: heparin drip initiated.
- 1620: patient transferred to ICU; survived.

## Past history

- Anxiety disorder, chronic; SSRI for 6 years.
- No history of thromboembolism.
- Not on oral contraceptives or HRT.
- BMI 29.

## Exam / objective findings

At triage: tachycardic but otherwise unremarkable to a casual look. Anxious-appearing.

Critical missing element: **SpO2 was not measured at triage.**

## Assessment

This is a triage anchoring case.

- The triage nurse anchored on the documented anxiety history.
- The presentation (acute chest pain + dyspnea + tachycardia in a 55-year-old) should have generated a higher initial suspicion regardless of psychiatric history.
- The Wells score, calculated retrospectively, was 4.5 (intermediate-high probability).
- The single most important missing data point — SpO2 — was not obtained.

## Contributing factors

1. **Anchoring on psychiatric history.** Patients with anxiety disorder also get pulmonary emboli.
2. **Incomplete triage vitals.** SpO2 was not part of the standard triage measurement at that time.
3. **Distraction at triage.** Triage was busy that afternoon; the next patient was already at the door.
4. **No re-triage trigger.** ESI 4 patients placed in fast-track did not have a structured re-assessment timer.

## Plan (action items)

| # | Action | Owner | Status |
|---|---|---|---|
| 1 | Add SpO2 to mandatory triage vital signs | McCallister + Cole | Done (April 2024) |
| 2 | Build a Wells score reminder into the EHR for any patient with chest pain + dyspnea | Lakshmi Iyer + Chen | Done (May 2024) |
| 3 | Implement a 30-min re-assessment timer for fast-track patients | McCallister | Done (June 2024) |
| 4 | Annual triage refresher specifically addressing anchoring | Foxworth + Habib (sim) | Done (Sept 2024) |

## Discussion

Holloway: "We did not lose this patient. We came close. The system did most of what it should — the hallway nurse got the SpO2; she re-triaged appropriately; the patient survived. The lesson is that the system would have failed if the hallway nurse had not been thorough. We do not want to depend on individual thoroughness for fundamental safety."

Re-iterated: a system failure, with a process gap (no SpO2 at triage; no structured re-triage timer), and a judgment context (anchoring on the prominent psych history). Not a clinician failure.

What we would do the same: the response after recognition (re-triage, escalate, treat) was textbook.

---

## Software analog

This is the "the alert was suppressed because we'd seen it before" case. The triage step had a pattern-match that anchored on a familiar non-acute label. The system needed a structural defense against anchoring (mandatory data collection that doesn't depend on clinical impression), not better clinical impression.

Engineering version: an alert categorized as "noise" because the team had seen it firing on flaky tests; the underlying issue this time was real. Defense: don't let "noise" categorization suppress underlying telemetry; require an affirmative re-look on a regular cadence; require a complete data set (not "we usually skip the SpO2 if they look anxious") before any disposition.
