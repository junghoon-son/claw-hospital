# Sepsis Bundle (CGH protocol)

> *"Time is everything in sepsis. Same as ACS. Same as stroke."* — **Mwangi**

This is the CGH sepsis pathway. It is based on Surviving Sepsis Campaign + CMS SEP-1 with local refinements. **El-Tayeb**, **Mwangi**, and **Eberhardt** are the protocol's medical leads.

---

## When to call it

A patient meets sepsis criteria when:
- **Suspected or confirmed infection** AND
- **2+ SIRS criteria** (T >38.0 or <36.0; HR >90; RR >20; WBC >12k or <4k or >10% bands)

Severe sepsis = sepsis + organ dysfunction. Septic shock = sepsis + lactate >2 + persistent hypotension despite adequate fluid resuscitation.

---

## The 1-hour bundle

Within **1 hour** of recognition:

- [ ] Lactate level
- [ ] Blood cultures × 2 (before antibiotics if possible, but do not delay antibiotics significantly)
- [ ] Broad-spectrum antibiotics (per **El-Tayeb's** stewardship guidelines; default piperacillin-tazobactam + vancomycin for unknown source, adjust per source)
- [ ] 30 mL/kg IV crystalloid bolus if hypotensive (MAP <65) or lactate >4
- [ ] Vasopressors if MAP <65 after fluid bolus (norepinephrine first-line)

## The 6-hour bundle (re-assessment)

- [ ] Repeat lactate if initial >2
- [ ] Re-assess volume status and tissue perfusion
- [ ] Document all of the above

---

## Source control

- **Imaging guided by clinical** — usually CT (Quentin's team gets it fast)
- **Surgical source** — page Petrov / on-call surgery early
- **Procedural source** — drainage as appropriate (IR, GI, urology)
- **Indwelling line as source** — pull it; no exceptions

---

## Software analog (for the project metaphor)

Think of this as the **cascading-failure protocol**: you've found a contained problem that's threatening to take down adjacent systems.

| Clinical step | Software analog |
|---|---|
| **Recognize sepsis** | Pattern-match cascading failure (one thing failing, more about to fail) |
| **Lactate / cultures / antibiotics in 1 hour** | Snapshot logs/metrics + start the broad mitigation (rate-limit, circuit-break) inside one window |
| **30 mL/kg fluids** | Resource-throw at the problem to stabilize: scale, restart, route around |
| **Vasopressors if shock** | Drastic stabilization: shed load, fail closed, reduce surface area |
| **Source control** | Find the actual root cause and isolate it; don't keep treating symptoms |
| **Re-assess at 6 hours** | After stabilization, verify recovery with hard metrics; don't declare victory early |

---

## Documentation

- SEP-1 bundle is CMS-tracked; missing elements show up on dashboards (**Schaeffer's** dashboards).
- Use the order set "CGH SEPSIS BUNDLE" — built by **Lakshmi Iyer**; current as of 2025.

---

*Recognize. Resuscitate. Find the source. Re-assess.*
