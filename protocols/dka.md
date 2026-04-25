# Diabetic Ketoacidosis (DKA)

> *"Fluids. Insulin. Potassium. In that order. Don't mess up the order."* — endocrinology aphorism

Acute hyperglycemic emergency in known or new-onset diabetes (typically Type 1, but can occur in Type 2 under stress).

## Diagnostic criteria

- Hyperglycemia (typically glucose >250)
- Anion gap metabolic acidosis (pH <7.3, HCO3 <18)
- Ketosis (urine or serum ketones)

## Severity

- **Mild:** pH 7.25–7.30, HCO3 15–18
- **Moderate:** pH 7.0–7.24, HCO3 10–15
- **Severe:** pH <7.0, HCO3 <10 — ICU

## Initial management (the order matters)

1. **Fluids first.** Isotonic saline bolus 15–20 mL/kg over 1 hour. Most DKA patients are profoundly volume-depleted.
2. **Check potassium.** *Before insulin.*
   - K <3.3 → hold insulin, replace K first
   - K 3.3–5.2 → start insulin, replace K in fluids
   - K >5.2 → start insulin, no K in fluids initially
3. **Insulin** — regular insulin infusion 0.1 U/kg/hr (some protocols skip the bolus). Do not use SQ insulin until anion gap closes.
4. **Glucose-containing fluids** when glucose <200 (D5 + saline). Don't stop insulin; you need to clear ketones, not just glucose.

## Monitoring

- Glucose every hour
- Electrolytes (K, Mg, P, BMP) every 2–4 hours
- VBG to track resolution of acidosis
- Mental status, vitals continuously

## Resolution

DKA is resolved when:
- pH >7.3
- HCO3 >18
- Anion gap <12
- Glucose <200

At that point, transition to SQ insulin (overlap by 1–2 hours so the patient is never without insulin).

## Pitfalls

- Stopping insulin when glucose drops without correcting the underlying ketosis — causes rebound DKA
- Forgetting to replace potassium — can be lethal
- Bicarb administration except in severe acidosis (pH <6.9) — generally not helpful
- Missing the precipitant (infection, MI, medication non-adherence, pregnancy)

## Disposition

- Mild → may be managed in ED observation or step-down with endocrine input
- Moderate to severe → ICU
- Pediatric DKA → ICU, watch for cerebral edema

## Software analog

The "rebalancing under load while still serving traffic" protocol. The system is in metabolic disarray. You can't just shut it down; you have to restore equilibrium while it's still running.

| Clinical | Software |
|---|---|
| Fluids first | Restore baseline capacity / resources before any tuning |
| Check K before insulin | Check the second-order constraint before applying the primary intervention |
| Insulin infusion (slow, continuous) | Apply correction gradually, not in a single jolt |
| D5 once glucose <200 | When the primary metric recovers, don't stop the intervention; you need to clear the actual underlying problem (ketones), not just the symptom (glucose) |
| Watch for rebound | Don't declare resolution at the first improvement |

---

*Fluids. Potassium. Insulin. Patience.*
