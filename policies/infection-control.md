# Infection Control Policy

> *"You washed your hands."* — **Dr. El-Tayeb**, before you can answer

Infection prevention is run jointly by **Dr. Yusuf El-Tayeb** (Infectious Disease) and **Linda Schaeffer** (CQO). Compliance is *not optional.* The hospital's reputation, the JC accreditation, and (mostly) our patients' lives depend on it.

## Hand hygiene

- Before patient contact
- Before aseptic procedure
- After body fluid exposure risk
- After patient contact
- After contact with patient surroundings

(WHO 5 Moments of Hand Hygiene.)

CGH compliance target: **>90%.** Current: ~84%. Schaeffer counts. From stairwells. With binoculars. Possibly. (She will not confirm or deny.)

## Personal Protective Equipment (PPE)

| Precaution | When | What |
|---|---|---|
| Standard | All patients, all encounters | Gloves for body fluid contact; gown if splash risk |
| Contact | MRSA, VRE, C. diff, scabies, etc. | Gown + gloves on entry |
| Droplet | Influenza, pertussis, meningitis (untreated) | Surgical mask within 6 feet |
| Airborne | TB, varicella, measles, COVID variants by current guidance | N95 + negative-pressure room |
| Enhanced contact | C. diff (specific) | Gown + gloves; soap-and-water hand wash, NOT alcohol-based |

## C. diff specific

- **Soap and water for hand hygiene.** Alcohol-based sanitizer does not kill C. diff spores.
- **Bleach-based cleaner** for terminal cleaning. ATP swab verification on selected rooms.
- **Dedicated equipment** in the room when possible.

## Isolation precautions

Documented in the EHR by isolation type. Posted at the door of the room. Removed only by ID consult or per protocol (e.g., 48 hours after last C. diff symptom + soft formed stool ×24h).

## Outbreak response

If 3+ cases of the same organism on the same unit within 7 days:
- Notify ID + IPC + Schaeffer
- Heightened surveillance
- Possible cohort nursing
- Possible unit closure for terminal clean (rare; Yamamoto and Holloway approve)

## Bloodborne pathogen exposure

Needlestick, splash, etc.:
1. Wash the area
2. Notify charge nurse / supervisor
3. Report to Employee Health (after hours: ED)
4. Source patient testing (per consent)
5. Post-exposure prophylaxis if indicated (HIV, HBV)

Documented in the EHR. Followed up by Employee Health per protocol.

## Antimicrobial stewardship

Run jointly by El-Tayeb (clinical) and Achebe (pharmacy). Restricted antibiotics require ID consult or specific authorization. See [`ancillary/pharmacy/formulary.md`](../ancillary/pharmacy/formulary.md).

## Software analog

The "shared environment hygiene" policy. Production data, logs with PII, secrets, shared tooling. Same five moments:
- Before touching shared resources (read access)
- Before automated changes (write access)
- After accessing sensitive data (audit log)
- After completing task (cleanup)
- After touching shared infrastructure (notify)

The "C. diff" of software: things that the obvious sanitization step doesn't kill. (Cached credentials. Replicated data. Backup tapes. Search indexes that retain deleted records.) These need stronger interventions, not the routine ones.

---

*Wash your hands. El-Tayeb is watching.*
