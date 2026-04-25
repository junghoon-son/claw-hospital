# Discharge (workflow)

The clinical discharge workflow. Complements the [`/discharge`](../.claude/skills/discharge/SKILL.md) skill, which runs the structured pre-ship checklist for software.

## Discharge criteria (the "Tolerating" checklist)

Patient may be discharged when:

- [ ] **Vital signs stable** (within patient's baseline) for ≥24 hours
- [ ] **Tolerating PO** (food and medications by mouth)
- [ ] **Pain controlled** on a regimen the patient can continue at home
- [ ] **Ambulating** at baseline or with documented assistance plan
- [ ] **Voiding / bowel function** appropriate
- [ ] **No new acute issues** that would warrant inpatient observation
- [ ] **Receiving environment** appropriate (home with support, SNF bed available, etc.)
- [ ] **Follow-up arranged** (PCP, specialist, home health, post-acute care)
- [ ] **Medications reconciled** at discharge — Achebe's pharmacy reviews
- [ ] **Equipment / supplies** ordered if needed (oxygen, walker, etc.)
- [ ] **Patient and family understand** the plan (teach-back documented)

If any unchecked: don't discharge.

## Discharge summary

The discharge summary is a structured note sent to the patient's PCP, the receiving facility, and any relevant specialists. Standard format:

```
REASON FOR ADMISSION:
HOSPITAL COURSE:
DISCHARGE DIAGNOSIS:
PROCEDURES:
DISCHARGE MEDICATIONS:
DISCHARGE CONDITION:
DISPOSITION:
FOLLOW-UP:
```

## Special discharge categories

### Discharge against medical advice (AMA)
See [`against-medical-advice.md`](./against-medical-advice.md).

### Transfer (not discharge)
- Use a transfer summary, not a discharge summary
- SBAR with the receiving facility
- Direct provider-to-provider handoff

### Death (expired)
- Death note in the chart
- Medical examiner notification if applicable (Sól + Brennan determine)
- Family support (Sister Mary Margaret)
- Bereavement walk-out (Maria + Polizois on ICU; varies by unit)

## When to delay discharge

- **Late afternoon or evening on Friday** — patients discharged late on a Friday have higher readmission rates if support isn't strong. **Hartwell's** social work team flags these.
- **No bed at home / SNF** — hold; don't discharge to nowhere.
- **No follow-up arranged** — hold.
- **Pending labs / imaging** that would change management — hold.

## Software analog

The patient (PR / branch / feature) leaves the hospital when the discharge criteria are met *and* the discharge summary is written. See [`/discharge`](../.claude/skills/discharge/SKILL.md) for the full skill.

---

*Discharge deliberately. Don't push patients out the door at 9 p.m.*
