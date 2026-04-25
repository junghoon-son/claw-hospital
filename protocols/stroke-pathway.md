# Stroke Pathway

> *"Time is brain."* — **Pemberton**, who would never say it that simply, but who lives by it

CGH is a stroke-ready hospital working toward primary stroke center designation. Door-to-needle target for tPA: **<60 min**. Current quarterly average: **47 min**.

---

## Activation

EMS or in-hospital stroke alert → **Code Stroke** activated by ED, neurology, or floor team.

**Time zero** = last-known-well time. Documented carefully. Witnessed if possible.

---

## The 0–60 minute pathway

| Time | Action | Owner |
|---|---|---|
| 0–10 min | Vitals, glucose, focused neuro exam (NIHSS), IV access | ED RN + provider |
| 0–15 min | Non-contrast head CT (rules out hemorrhage) | Quentin's team |
| 0–25 min | CT read | Thurber or on-call rad |
| 0–25 min | Labs (CBC, BMP, coags, troponin) | Lab |
| 0–45 min | tPA decision (if no contraindication) | Neuro on-call (Pemberton's team) |
| 0–60 min | tPA administered if indicated | ED + pharmacy |
| 0–90 min | CT angiography for LVO assessment | Rad |
| If LVO | Mechanical thrombectomy decision; transfer to comprehensive stroke center if appropriate | Neuro + transfer team |

## tPA decision

**Eligibility (3-hour window; up to 4.5 hours in select cases):**
- Acute ischemic stroke
- Last-known-well within window
- No hemorrhage on CT
- No major contraindication (recent surgery, active bleeding, recent stroke, anticoagulants beyond therapeutic, etc.)

The decision is the neurology attending's, not the ED's. Pemberton has built the team to be confident in either direction.

---

## Hemorrhagic stroke pathway

If CT shows hemorrhage:
- Reverse anticoagulation if applicable (page Achebe; specific reversal agents per drug)
- Neurosurgery consult (Henri Nguyen's team)
- ICU transfer
- Strict BP control

---

## Post-stroke care

- Stroke unit admission (3rd floor)
- Swallow eval before any PO (**Ozoemena's** team, NPO until cleared)
- DVT prophylaxis
- Statin, antiplatelet (per type and timing)
- Early rehab consult (**Mendoza's** team)
- Secondary prevention workup

---

## Software analog

This is the **data corruption / state divergence** pathway. Something has gone subtly wrong; if you intervene fast and correctly, you can recover; if you intervene wrong (or don't), you make it worse.

| Clinical | Software |
|---|---|
| Last-known-well time | Last-known-good state / commit / snapshot |
| NIHSS exam | Quantify the divergence: how much, how severe, what's affected |
| Head CT (rule out hemorrhage) | Diagnose: is the corruption silent or actively writing more bad data? |
| tPA (if eligible, in window) | Targeted reverse / replay (only if you're certain; the action itself can cause harm) |
| Hemorrhagic → reverse anticoag, surg consult | Active corruption → stop writes immediately, surgical extraction of bad data |
| Swallow eval before PO | Don't restart writes / reads of new data until verified safe |
| Rehab pathway | Long tail of validation and recovery after the acute phase |

The single most important rule in both: **don't act fast in the wrong direction.** Get the read first.

---

*Time is brain. Time is data.*
