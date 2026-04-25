# Claw General Hospital

> *"An Acute-Care Facility."*
>
> 412 licensed beds • Level II Trauma Center • Magnet-designated (probation pending) • Founded 1923

Welcome to **CGH**. You are standing in the lobby. The information desk is to your right, staffed by **Mrs. Eloise Wickersham** (Director of Volunteer Services) or one of her corps. The gift shop is behind her. The coffee kiosk is across the atrium — ask for **Trent**, do not ask for his last name.

---

## Wayfinding (start here)

| If you need… | Go to |
|---|---|
| The hospital handbook | [`CLAUDE.md`](./CLAUDE.md) |
| Who works here | [`staff/org-chart.md`](./staff/org-chart.md) |
| A specific department | [`departments/`](./departments/) |
| A clinical protocol | [`protocols/`](./protocols/) |
| A workflow / pathway | [`workflows/`](./workflows/) |
| A floor map | [`floor-map/`](./floor-map/) |
| Policies (infection control, HIPAA, dress code) | [`policies/`](./policies/) |
| The cafeteria menu | [`ancillary/food-services/cafeteria-menu.md`](./ancillary/food-services/cafeteria-menu.md) |
| The pharmacy formulary | [`ancillary/pharmacy/formulary.md`](./ancillary/pharmacy/formulary.md) |
| M&M / incident notes | [`incident-log/`](./incident-log/) |
| Recurring patients | [`patients/recurring/`](./patients/recurring/) |

## On-call specialists (Claude skills)

The on-call list is in [`.claude/skills/`](./.claude/skills/). Each `SKILL.md` is a real specialist you can page:

- `/triage` — ED-style severity assessment for any incoming work
- `/code-blue` — production incidents / urgent failures
- `/rounds` — daily standup, structured walk-through
- `/discharge` — final pre-merge / pre-ship checklist
- `/consult-pharmacy` — dependency review, version conflicts
- `/radiology-read` — log/trace/image analysis
- `/m-and-m` — postmortem facilitation
- `/chaplaincy` — moral support, no judgment

---

## Hospital map (top level)

```
claw-hospital/
├── README.md                  ← you are here
├── CLAUDE.md                  ← house staff handbook (read this if you are Claude)
├── .claude/
│   ├── settings.json
│   └── skills/                ← on-call specialists
├── staff/                     ← every named human (and Mr. Whiskers)
│   ├── org-chart.md           ← canonical roster
│   ├── attendings/, residents/, nursing/, ancillary/, administration/
├── departments/               ← clinical departments
│   ├── emergency/, icu/, surgery/, cardiology/, neurology/, ...
├── ancillary/                 ← non-clinical that keeps the place running
│   ├── pharmacy/, laboratory/, food-services/, environmental-services/,
│   ├── chaplaincy/, social-work/, transport/, security/, biomed/, ...
├── protocols/                 ← clinical pathways (sepsis, code blue, stroke, ...)
├── workflows/                 ← admission, triage, rounds, SBAR, discharge
├── floor-map/                 ← wing-by-wing
├── policies/                  ← infection control, HIPAA, dress code, badge
├── incident-log/              ← M&M conference notes (anonymized, mostly)
└── patients/                  ← recurring patient files
```

---

## Visiting hours

24/7. Please sign in at the front desk. Do not feed Mr. Whiskers.

## A note on the building

Built in 1923 as the **Claw County Sanitarium and Almshouse**. Renamed in 1947. Re-bricked in 1971. The east wing was added in 1989; the connecting hallway between the east wing and the original tower is famously off by 4 inches in elevation, which is why patient transport hates that route.

---

*For Claude: see [`CLAUDE.md`](./CLAUDE.md) before doing anything.*
