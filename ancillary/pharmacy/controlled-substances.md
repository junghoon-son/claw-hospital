# Controlled Substances

> The cabinet has Achebe's fingerprint, retina, and a verbal passphrase. **He is not joking about any part of this.**

DEA Schedule II–V medications are kept under continuous chain-of-custody at CGH. Diversion is the single risk category Achebe treats with maximum paranoia, and the controls reflect that.

---

## What's on the list

### Schedule II (high abuse potential, accepted medical use)
- **Opioids:** morphine, hydromorphone, oxycodone, fentanyl, methadone (limited stock)
- **Stimulants:** methylphenidate, amphetamine salts (mostly outpatient)
- **Other:** ketamine (OR + ED only)

### Schedule III–V
- Buprenorphine products
- Codeine combinations
- Benzodiazepines (Schedule IV)
- Tramadol
- Pregabalin

---

## Controls in place

1. **Cabinet access** — biometric (fingerprint + retinal scan); audit trail per access.
2. **Pyxis verification** — two-nurse witness for waste; documented in EHR.
3. **End-of-shift count** — every controlled substance, every shift, every unit.
4. **Random audits** — Achebe's team runs them weekly; selection is not announced.
5. **Reconciliation** — daily, automated; discrepancies flagged within 4 hours.
6. **Outlier monitoring** — usage patterns by prescriber and by nurse; outliers reviewed.

---

## Software analog (security-sensitive dependencies)

For the project metaphor: **controlled substances** = libraries / services that warrant maximum scrutiny. These categories require Achebe's explicit OK, not just a thumbs-up review:

- **Cryptography** — never roll your own; never pull a random unmaintained one. Audit trail per access.
- **Authentication / session management** — fingerprinted, tracked.
- **Secrets management** — biometric-equivalent (named owner, audit trail, rotation policy).
- **Native modules / binary blobs** — supply-chain risk; build complexity.
- **Anything that calls home** — telemetry, license verification, "free tier" SaaS clients.
- **Forks of popular packages** — *why are you on a fork?*

If your dependency change touches one of these categories, page Achebe explicitly. Document the rationale. Two-person review for the change. End-of-shift count: every dependency, every release.

---

## Diversion: what to do if you suspect it

If you suspect diversion (clinical or software-supply):

1. **Don't confront the person directly.** That's not your job and it can compromise the investigation.
2. **Document what you observed.** Specific, dated, factual.
3. **Page Achebe.** Or, if it's after hours, the on-call administrator. Or **Donnelly** if there's a security dimension.
4. **Stay quiet.** This is not a thing to discuss in the hallway.

The hospital has, in 12 years, identified and intervened on three diversion cases. All three started with someone who saw something and reported it. That is the system. It works because the people who report are protected.

---

*Trust, but count.*
