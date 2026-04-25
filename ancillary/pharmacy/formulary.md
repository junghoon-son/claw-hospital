# The Formulary

> *"If it goes in the patient, it goes through Pharmacy."* — Achebe

This is the canonical list of medications stocked at Claw General. It is also, by analogy, **the list of approved dependencies, libraries, and external services for hospital projects.** Both lists work the same way: the formulary exists so that we don't have to re-evaluate the safety of every choice from scratch.

**Pharmacy and Therapeutics (P&T) Committee** meets Tuesday mornings; chaired by [Achebe](../../staff/ancillary/pharmacy-achebe.md) with [Holloway](../../staff/administration/c-suite/cmo.md) and a rotating group of attendings.

---

## How the formulary works

A medication is on the formulary if:

1. **It has a clear indication** in our patient population.
2. **There's evidence** at least roughly proportional to how aggressive its action is.
3. **It's available** reliably (no chronic shortages).
4. **The cost** is justified vs. alternatives.
5. **The risk profile** is well-characterized.

Same applies to libraries / dependencies / SaaS:
1. Solves a real problem in our domain.
2. Is justified by evidence (track record, maintenance, adoption).
3. Is reliably available (active maintainer, mirror, vendor SLA).
4. Cost is justified (license, hosting, ops burden).
5. Risk is understood (security, license, abandonment).

If your need is not met by the formulary, **don't go around it.** Page Achebe with a written rationale. He may add it to the formulary; he may suggest an existing alternative; he may not approve.

---

## Tier 1 — Stocked, used routinely

These are reached for daily. No special approval needed; standard charting and indication suffice.

| Class | On formulary | Notes |
|---|---|---|
| **Antibiotics, narrow-spectrum** | amoxicillin, cefazolin, doxycycline, metronidazole, TMP-SMX | El-Tayeb's first-line list |
| **Antibiotics, broad-spectrum** | piperacillin-tazobactam, ceftriaxone, vancomycin, meropenem | Stewardship-tracked; Achebe + El-Tayeb watch usage |
| **Anticoagulants** | heparin, enoxaparin, warfarin, apixaban, rivaroxaban | DOACs added 2018 after thorough P&T review |
| **Analgesics, non-opioid** | acetaminophen, ibuprofen, ketorolac (5-day max) | First-line pain |
| **Analgesics, opioid** | morphine, hydromorphone, oxycodone, fentanyl | Schedule II controls (see [`controlled-substances.md`](./controlled-substances.md)) |
| **Antihypertensives** | lisinopril, losartan, amlodipine, metoprolol, hydrochlorothiazide | Standard inpatient |
| **Diuretics** | furosemide, bumetanide, spironolactone | |
| **Antiemetics** | ondansetron, prochlorperazine, metoclopramide | |
| **Bronchodilators** | albuterol, ipratropium, levalbuterol | |
| **Insulins** | regular, lispro, glargine, NPH | Glargine pens added in 2021 |
| **Statins** | atorvastatin, rosuvastatin, simvastatin | |
| **PPIs** | omeprazole, pantoprazole | Tedeschi has thoughts; the formulary respects them |

## Tier 2 — Stocked, restricted

Available but require an indication note in the chart and, for some, a specialist consult.

| Drug | Restriction |
|---|---|
| **Vasopressors (norepi, vasopressin, epi infusion)** | ICU/ED only; intensivist or ED attending order |
| **Cardiac antiarrhythmics (amiodarone, lidocaine drips)** | ICU/CCU/ED only |
| **Heparin drip** | nomogram-driven; nursing-validated |
| **TPN** | dietitian + pharmacy review; not started before 0800 |
| **Linezolid** | ID consult required |
| **Daptomycin** | ID consult required |
| **Voriconazole** | ID consult required |
| **Tacrolimus, cyclosporine** | transplant patients; tertiary center co-management |

## Tier 3 — Non-formulary, case-by-case

Off-formulary requests require a written rationale and Achebe's approval. Examples that have come through:

- **Brand-name drug when generic exists** — almost always denied unless documented allergy/intolerance to filler
- **Newly approved agent** — usually delayed at least 6 months for real-world data
- **Drug for off-label indication** — accepted with documented rationale and informed consent

## Drug shortages (current)

> *Updated when shortages change. Last updated: April 2026.*

| Drug | Status | Substitute | Expected return |
|---|---|---|---|
| *(none significant at this time)* | | | |

---

## Dependency analog (for software in this repo)

If this repo represents a hospital, then "the formulary" is the list of approved tools for doing work here:

| Approved | Notes |
|---|---|
| **Markdown** | Universal documentation format. No alternatives stocked. |
| **Plain text** | The ur-formulary item. |
| **Standard CommonMark + GFM** | Compatible with Claude rendering; no extensions added. |
| **YAML frontmatter** | Used for skill metadata only. Not for general docs. |

Off-formulary for this project: HTML, JSX, exotic markdown extensions, generated diagrams, anything that requires a build step. If you need one of these, page Achebe with a rationale.

---

*The formulary changes through P&T, not through pull requests in the hallway.*
