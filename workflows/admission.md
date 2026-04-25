# Admission

> *"Admit them right, and the whole hospitalization is easier."* — Adeyemi

Admission is when a patient enters inpatient care. It is also, by analogy, when a new task / project / customer / repository enters your active load. The workflow is the same: assessment, plan, location, owner.

## Steps

### 1. Decision to admit

Made by an attending or senior resident. Criteria:
- Acuity requires inpatient resources
- Cannot be managed safely as outpatient
- Diagnostic workup requires monitoring or sequence not feasible outpatient
- Procedure requires post-op observation

### 2. Service assignment

- **Medicine** — most non-surgical adults
- **Surgery** — patients of an attending surgeon's service
- **Cardiology** (ACS, CHF flare requiring cards) — Vasquez's service
- **ICU/CCU** — meets ICU criteria (vasopressors, vent, q1h nursing, etc.)
- **Peds / OB / Psych** — by population
- **Hospitalist primary, specialty consult** — most common pattern for general medicine admissions

### 3. Bed assignment

- Bed control coordinates (run by Yamamoto's house supervisor at night)
- Bed availability + acuity match + isolation needs
- Patsy Lemieux's medicine units have a defined bed huddle each shift change

### 4. Admission orders (the H&P order set)

Standard admission order set (built by Lakshmi Iyer, current 2025) includes:
- Diet
- Activity
- Vitals frequency
- Telemetry if indicated
- IV fluids
- Home medications reconciled (paged through Achebe's pharmacy team)
- VTE prophylaxis (Schaeffer's quality team monitors compliance)
- Code status (do not skip; document explicitly)
- Labs and imaging
- Consults

### 5. The H&P note

Within 24 hours of admission. Standard structure:
- CC, HPI
- PMH, surgical history, social, family
- Medications, allergies
- Review of systems
- Physical exam
- Labs, imaging
- Assessment
- Plan (numbered, by problem)

### 6. Handoff (if shift change occurs)

SBAR handoff to the receiving team. See [`handoff-sbar.md`](./handoff-sbar.md).

## Software analog

| Clinical | Software |
|---|---|
| Decision to admit | Decision to take the work onto your active list |
| Service assignment | Which team / repo / queue owns it |
| Bed assignment | Where in the workflow / branch / project board it lives |
| Admission orders | The setup / scaffold / initial commit |
| H&P note | The written context: what, why, plan, owner |
| Code status | Explicit statement of how aggressively to act if it deteriorates |
| Handoff | If the work changes hands, structured transfer with SBAR |

---

*Admit deliberately. Set up the rest of the work.*
