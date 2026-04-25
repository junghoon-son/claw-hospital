# Chest Pain Workup

> *"The differential is wide; the high-stakes diagnoses are narrow. Don't miss the narrow ones."* — internal-medicine teaching, restated by Mwangi every cycle

## On arrival (ED)

- **Triage at door** — ESI 2 or higher for any concerning chest pain (Dee Rivera or her team)
- **EKG within 10 minutes** — every chest pain patient. **Cole's rule.**
- **Vitals + IV access**
- **Initial provider eval, focused HPI**

## The "must-not-miss" five

| Diagnosis | Initial workup |
|---|---|
| **Acute MI / ACS** | EKG, troponin (q3h ×3), aspirin if no contraindication, page cardiology if STEMI or high-risk NSTEMI |
| **Pulmonary embolism** | D-dimer (Wells score-driven); CT-PE if intermediate-high risk |
| **Aortic dissection** | CT angiogram chest if BP discrepancy, severe pain, "tearing" pain — call CT surgery + vascular |
| **Pneumothorax (especially tension)** | CXR; for tension, decompress immediately, don't wait |
| **Esophageal rupture (Boerhaave)** | CT chest; rare but lethal — don't anchor on cardiac |

## STEMI fast track

- Door-to-balloon target <90 min
- Cath lab activated (Vasquez's team)
- See [`departments/cardiology/cath-lab.md`](../departments/cardiology/cath-lab.md)

## NSTEMI / unstable angina

- Risk-stratify (HEART score, TIMI)
- Serial troponins
- Cardiology consult
- Admit to telemetry or CCU

## Disposition

- **STEMI / high-risk** → cath lab, then CCU
- **NSTEMI** → CCU or telemetry
- **Low-risk, negative workup** → discharge with follow-up; consider observation if intermediate
- **Other dx confirmed** → treat per protocol; admit appropriate service

## Software analog

The "user-reported alert" workup. Something is wrong; the differential is wide; the high-stakes causes are narrow.

| Clinical | Software |
|---|---|
| EKG in 10 min | First-look diagnostic data immediately (logs, error rates, recent deploys) |
| Troponin q3h | Trending data over time, not a single point |
| Wells score / HEART score | Pre-test probability — don't run every test on every alert |
| Don't anchor on cardiac | Don't anchor on the most familiar cause; check the differential |
| Disposition tree | Triage outcome to severity-appropriate intervention |

---

*Get the EKG. Then think.*
