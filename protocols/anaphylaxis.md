# Anaphylaxis

> *"Epi first. Talk later."* — every emergency medicine attending, ever

Anaphylaxis is the acute, systemic, IgE-mediated allergic reaction. It can kill within minutes. The first drug is **epinephrine.** Diphenhydramine and steroids do not stop anaphylaxis on their own.

## Recognition

Highly likely when ANY of the following:

1. **Acute onset** (minutes to hours) involving skin/mucosa AND respiratory or cardiovascular involvement
2. **Two or more** of the following after exposure to a likely allergen:
   - Skin/mucosal (rash, itching, angioedema)
   - Respiratory (wheeze, stridor, hypoxia)
   - Cardiovascular (hypotension, syncope)
   - GI (vomiting, severe pain)
3. **Hypotension** after exposure to a known allergen for that patient

## Immediate management

1. **Epinephrine 0.3–0.5 mg IM** in the lateral thigh. Adult dose. Pediatric is 0.01 mg/kg.
2. Repeat every 5–15 min as needed.
3. Position: supine with legs up unless respiratory distress requires sitting.
4. Oxygen, IV access, monitors.
5. Fluid bolus if hypotensive.

## Adjuncts (after epi, not instead of)

- H1 blocker (diphenhydramine 25–50 mg IV)
- H2 blocker (famotidine 20 mg IV)
- Corticosteroid (methylprednisolone 125 mg IV)
- Bronchodilators (albuterol nebulizer if wheezing)
- Glucagon if on beta-blocker and refractory

## Refractory anaphylaxis

- Epi infusion (0.1 mcg/kg/min, titrate)
- ICU admission
- Anesthesia for airway if angioedema progressing
- Vasopressors if hypotension persists despite epi + fluids

## Disposition

- **All patients** observed for biphasic reaction (typically 4–8 hours minimum, 24 hours if severe)
- **Discharge** with epi auto-injector prescription, allergy referral, education
- **Inpatient** for severe / refractory cases

## Software analog

The "instant escalation, talk later" protocol. Some failures need an immediate intervention before any analysis: certificate just expired, secret just rotated wrong, deploy went out broken to 100%. The first drug is the rollback. Talk later.

| Clinical | Software |
|---|---|
| Epi first | Rollback first |
| Don't wait for the second-tier drugs | Don't wait for "more data" before reversing |
| Refractory → infusion + ICU | Doesn't recover → declare incident, scale up response |
| Biphasic reaction observation | Watch for re-occurrence after the rollback; don't assume done |

---

*Epinephrine. Now. Talk later.*
