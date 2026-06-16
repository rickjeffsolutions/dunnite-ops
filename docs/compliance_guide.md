# MSHA Part 57 Compliance Guide — DunniteOps

> last updated: 2026-01-09 by rourke (me)
> **TODO: get Vasquez to review the Part 57.22227 section before we send this to the client in Elko**
> related: JIRA-4401, internal ticket CR-1182

---

## ⚠️ IMPORTANT DISCLAIMER

this is NOT legal advice. this is me writing down what i've learned from three audit cycles and two near-misses. if your compliance officer disagrees with something here, they're probably right and i'm probably sleep-deprived. that said — i've seen quarries fail audits on stuff that's genuinely in this doc so read it.

---

## What is MSHA Part 57?

Title 30 CFR Part 57 covers Safety and Health Standards for Underground Metal and Nonmetal Mines, but the subparts relevant to surface quarry blasting operations — especially §57.6000 through §57.6500 — apply to most ANFO operations. DunniteOps tracks exactly the records MSHA inspectors ask for first.

if you're a surface-only operation you also want Part 56, not just 57. i'll add a Part 56 section eventually. // TODO: Part 56 addendum, blocked since February

---

## The Four Things Inspectors Actually Care About

look i've been through enough of these to know what they beeline for:

1. **Blaster certification records** — current, not expired, matches the individual who signed the blast log
2. **ANFO mix ratios on file** — actual as-batched ratios, not just "we followed the label"
3. **Post-blast fume monitoring logs** — timestamped, with instrument serial numbers
4. **Misfire records** — *especially* misfires. if you had one and can't produce the report, pray.

DunniteOps automates 1, 2, and 3. Misfire reports you still fill out manually (see section: Misfire Logging below).

---

## DunniteOps Audit Preparation Checklist

work through this before an announced audit. for unannounced — good luck, but if you've been logging everything in DunniteOps you're probably fine.

### 30 days out (announced audits only)

- [ ] Run the **Compliance Export** from the DunniteOps dashboard → *Reports* → *MSHA Part 57 Package*
- [ ] Verify blaster cert expiry dates — DunniteOps flags these but double-check manually because the cert scanner OCR is still kind of bad (voir: issue #338, Dmitri is working on it)
- [ ] Pull all post-blast fume reports for the audit period. confirm NO gaps in dates. a gap will get flagged even if nothing went wrong.
- [ ] Cross-reference instrument calibration logs against fume report serial numbers. **these must match.** i cannot stress this enough.
- [ ] Confirm ANFO batch logs have supervisor sign-off. unsigned batches = automatic finding.

### 7 days out

- [ ] Print the MSHA Package PDF (or save to the audit thumb drive — some regional offices still won't accept digital-only)
- [ ] Prepare a summary sheet: blast count by month, total ANFO tonnage, fume incidents (if any)
- [ ] If you had any fume exceedances, prepare the corrective action documentation. do not let an inspector find an exceedance in the logs that you don't have a CA doc for. seriously.
- [ ] Brief your blasters. they will be interviewed. they should know where records are kept and who to call. (us. they should call us.)

### Day of audit

- [ ] Have the DunniteOps compliance package open on a laptop or tablet
- [ ] Designate ONE person to accompany the inspector — not everyone, not no one
- [ ] Do not volunteer information beyond what's asked. (not legal advice. just common sense.)
- [ ] Log everything the inspector asks for in the audit notes field. we added this field specifically because of the Reno situation in 2024.

---

## Part 57 Subparts That Bite People

### §57.6001 — Blaster Certification

every individual who fires a blast must hold a valid MSHA blaster certification for the appropriate category. DunniteOps ties each blast log entry to a blaster ID and will warn you if the cert is expired or missing. **do not dismiss these warnings.** a $70k penalty for an uncertified blast is not hypothetical.

note: some states layer their own certification requirements on top of federal — Nevada, Arizona, Colorado all have quirks. DunniteOps doesn't track state-level certs yet. // TODO: state cert overlay, CR-2291

### §57.6002 — Qualifications of Blasters

adjacent to 6001 but specifically covers training records and competency documentation. MSHA inspectors will sometimes ask for training records even when cert is current. keep these in DunniteOps under the blaster profile → *Training Docs* tab.

### §57.22227 — Diesel Particulate Matter (DPM) / Fume Monitoring

okay this is the one that trips everyone up on post-blast fumes. the regulation itself is written in a way that i find genuinely confusing — Vasquez has a better handle on the exact language than i do, hence the TODO at the top of this doc.

the practical requirement: after a blast, if workers re-enter the blast area, you need documented fume clearance. DunniteOps generates a re-entry authorization record from the post-blast fume log once readings fall below threshold. **print or export this before workers re-enter. do not do it retroactively.**

thresholds (as of my last check — verify against current CFR):
- CO: 25 ppm TWA, 200 ppm ceiling
- NO₂: 1 ppm TWA (this one's tight — ANFO-heavy operations watch out)
- NO: 25 ppm TWA

if you're consistently bumping up against NO₂ limits, look at your fuel-to-oxidizer ratio and your stemming length. or call someone who actually knows explosives chemistry. i write software, pas de la chimie.

### §57.6131 — Misfire Procedures

every misfire must be reported and handled per a written procedure. DunniteOps has a misfire incident form under *Blast Logs* → *Incidents* → *Misfire*. fill it out the same day. **do not wait.**

fields required by the form (and by MSHA):
- Date and time of misfire
- Blast ID (links to original blast log)
- Blaster on duty (with cert number)
- Description of circumstances
- Disposition method (how it was eventually handled)
- Sign-off from site supervisor AND safety officer

i know the form is annoying. the alternative is a citation. fill out the form.

---

## Post-Blast Fume Reports — Detailed Walkthrough

this is the thing that trips people up most consistently so i'm going to over-explain it.

### Required Fields in DunniteOps Fume Report

| Field | Why it matters |
|---|---|
| Blast ID | links fume report to blast log — must exist before fume report is created |
| Instrument Serial # | inspector will compare to calibration records |
| Calibration Date | must be within 12 months (some inspectors say 6 — check your instrument manufacturer) |
| Reading Time | timestamped by the app. do not edit manually. |
| CO Reading (ppm) | |
| NO₂ Reading (ppm) | |
| NO Reading (ppm) | |
| Wind Speed & Direction | yes this is required. yes people forget it. |
| Re-entry Authorized By | name + cert or title |
| Re-entry Time | must be AFTER readings fall below threshold |

### Common Mistakes

**Mistake 1**: creating the fume report after re-entry has already happened. DunniteOps allows this but flags it red. an inspector will ask about any red-flagged report. have your answer ready.

**Mistake 2**: instrument serial number doesn't match calibration records. this means someone grabbed a different instrument than usual or the calibration log wasn't updated. DunniteOps will warn you but it won't stop you from submitting. fix it.

**Mistake 3**: wind speed blank. look i know the anemometer is across the site. go get the reading. or put a cheap weather station at the blast area. this is a $40 fix.

**Mistake 4**: re-entry time before final reading time. this is physically impossible and MSHA knows it. DunniteOps will actually block this submission but if you're importing from a CSV or legacy system double-check manually.

---

## ANFO Mix Log Requirements

per §57.6200-series, mix ratios must be documented at time of batching. the "we always use 94/6" answer is not sufficient if your batch log doesn't say it.

DunniteOps batch logs capture:
- Ammonium nitrate lot number and supplier
- Fuel oil source and batch number
- Target ratio and actual batched ratio (by weight)
- Batch size (kg or lbs — set in your site config, don't mix units mid-audit)
- Batching operator name
- Supervisor sign-off

### Sensitization Additives

if you're using gassing agents or sensitization additives — especially in wet hole applications — these need to be logged separately. DunniteOps has an *Additives* section on the batch log that most people ignore until they get a finding. use it.

---

## MSDS / SDS Compliance

every explosive product and chemical in use needs a current SDS on file and accessible to workers. DunniteOps has a document vault for this. i know nobody reads this section but: **keep your SDS files updated.** the fine for an outdated SDS is embarrassingly avoidable.

---

## DunniteOps Compliance Export — What's Included

when you run *Reports* → *MSHA Part 57 Package*, you get:

1. Blast log summary (all blasts in date range, with blaster cert status)
2. Post-blast fume reports (all, with flagged exceptions highlighted)
3. ANFO batch logs
4. Misfire incident reports (if any)
5. Blaster certification status table
6. Instrument calibration summary

what's NOT included automatically:
- Training records (export separately from blaster profiles)
- SDS vault contents (linked but not embedded in PDF — print separately)
- State-level permits (not in scope for DunniteOps v1.x)

---

## Quick Reference — Key Contacts When Things Go Wrong

> **TODO: update this — half these numbers are from the old org chart. Priya left in October.**

- MSHA hotline (general): 1-800-746-1553
- DunniteOps support: support@dunniteops.io (or just ping the Slack)
- Legal/compliance escalation: whoever your company has on retainer — not us. seriously not us.

---

## Version History

| Date | Change | Who |
|---|---|---|
| 2026-01-09 | initial draft, pulled from internal wiki | rourke |
| 2025-11-03 | added fume report field table | rourke |
| 2025-08-17 | rewrote §57.22227 section after the Elko audit | rourke + vasquez |

---

*si vous avez des questions, posez-les dans le canal #compliance — ne m'envoyez pas de DM à 2h du matin. je vais quand même répondre mais je serai grincheux.*