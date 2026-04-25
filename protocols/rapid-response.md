# Rapid Response

> *"The patient is deteriorating but not arrested. We get there first."*

The Rapid Response Team (RRT) exists to intervene early — before a patient codes. It is, in many ways, the most important and most underutilized resource in the building.

## Who calls

**Anyone.** Including the patient. Including the family. Including a nurse who has a feeling. Including a charge nurse who has watched someone for an hour and *thinks something's off.*

**Especially** the nurse who has a feeling. Half of CGH's most-prevented codes started with a nurse calling RRT on a hunch. The data on this is good. Okonkwo has the data.

## Activation criteria (any one)

- Heart rate <40 or >130
- SBP <90 or >200
- RR <8 or >30
- Acute mental status change
- New chest pain
- Unrelieved acute pain
- Concern for sepsis (SIRS + suspected infection)
- "Worried about the patient" — yes, that's a real criterion

## The team

- ICU RN (Polizois's team has dedicated RRT shifts)
- RT (Vinciguerra's people)
- Hospitalist or ICU attending (depends on time of day)
- Pharmacist on-call
- ICU charge nurse (Beaulieu when on)

## What happens

- 5-minute response target.
- Bedside assessment.
- Labs, imaging, interventions as needed.
- Decision: stay on the floor with new orders, transfer to higher level of care, or escalate to Code Blue.

## After

- Note in the chart documenting the call, the assessment, and the disposition.
- The calling nurse is **never** second-guessed for calling. This is policy. Okonkwo and Holloway are aligned and emphatic.

## Software analog

This is the **rapid response to a degrading metric** — the call you make *before* it becomes a Code Blue. Error rate creeping up. Latency degrading. Memory growing. A user reporting weird behavior they can't quite explain.

The activation criteria translate directly:
- A metric crosses an early-warning threshold
- A pattern looks wrong (even pre-page)
- "Worried about the system" — a real signal

The team in software: on-call engineer, plus whoever owns the affected service. Same 5-minute response. Same disposition tree:
- **Stay on the floor** — keep monitoring with fresh eyes
- **Transfer to higher level** — escalate to senior or page additional team
- **Escalate to Code Blue** — declare incident, run `/code-blue`

The crucial cultural rule: **the person who called RRT is never second-guessed.** Calling early is the behavior we want. Punishing false alarms produces silence, and silence is how patients die.

---

*Earlier is better. Anyone can call. The hunch is data.*
