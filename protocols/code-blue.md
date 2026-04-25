# Code Blue (cardiac arrest) — CGH protocol

> *"Calm hands. Loud monitor. Quiet voices."* — Eberhardt

This is the clinical Code Blue protocol. The skill `/code-blue` references this for the software/incident analog. They share the same structure intentionally.

---

## Activation

- Push the wall code button OR call x5555 OR shout "Code Blue, [room]" loud enough to summon the unit's response.
- Overhead page goes out: *"Code Blue, [location]. Code Blue, [location]."*
- Code team responds: ICU attending or hospitalist (leader), critical care RN, RT (Vinciguerra's team), pharmacist on call (Achebe's team), chaplain (Sister Mary Margaret or on-call), recorder.

## Roles (assigned by leader at arrival)

| Role | Function |
|---|---|
| **Code Leader** | Calls the shots; does not do compressions; eyes on the monitor |
| **Compressor** | Chest compressions, rotated every 2 min |
| **Backup compressor** | Standby; rotates in |
| **Airway** | RT manages bag/mask, intubation prep |
| **IV/access** | One peripheral, then IO if needed |
| **Med pusher** | Pulls and gives medications per leader |
| **Recorder** | Timestamps everything |
| **Runner** | Pulls supplies, communicates outside the room |
| **Family liaison / chaplain** | If family present, with chaplain when possible |

## The loop (ACLS-aligned)

**Every 2 minutes:**
1. Pulse check (≤10 sec)
2. Rhythm interpretation
3. Defibrillation if shockable (VF, pulseless VT)
4. Continue compressions
5. Medications per algorithm (epi q3-5min; amiodarone after 3rd shock for shockable rhythms)
6. Reversible causes (Hs and Ts) — leader walks through

## Reversible causes (Hs and Ts)

| Hs | Ts |
|---|---|
| Hypovolemia | Toxins |
| Hypoxia | Tamponade (cardiac) |
| Hydrogen ion (acidosis) | Tension pneumothorax |
| Hyper/hypokalemia | Thrombosis (coronary or pulmonary) |
| Hypothermia | Trauma |

## ROSC

Return of spontaneous circulation. After ROSC:
- **Stabilize** in the room briefly; do not transfer chaos
- **Targeted temperature management** if comatose
- **12-lead EKG**; activate cath lab if STEMI
- **ICU transfer** for post-arrest care
- **Family meeting** with the chaplain present

## Calling the code

If, after appropriate ACLS efforts and absent reversible cause, ROSC has not been achieved:
- Discuss with team
- Discuss with family
- Call time of death; document; chaplaincy supports

## After every code

- Recorder's log → goes verbatim into the incident log (medical: M&M; software analog: incident-log)
- Debrief with the team within 24 hours; M&M scheduled within 72 hours
- The code cart is restocked by pharmacy/EVS within 1 hour
- **Maria Gutiérrez** lights a battery candle if it was a death (ICU and 5th floor; not in the policy; in the practice)

---

## Software analog (incident response)

The skill `/code-blue` runs the software-incident version. Same loop, same roles, same reversible-first rule:
1. **Feature flag off** (instant, reversible)
2. **Rollback** (fast, reversible)
3. **Scale up / restart** (medium)
4. **Hotfix forward** (slow; last resort during the code itself)

The "Hs and Ts" become a checklist of common causes: bad deploy, bad config, dependency outage, traffic surge, capacity exhaustion, certificate expiry, DNS, secrets/auth.

After ROSC: stabilize, hand off, M&M within 72 hours.

---

*Calm hands. Loud monitor. Quiet voices.*
