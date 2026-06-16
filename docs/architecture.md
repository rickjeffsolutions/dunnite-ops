# DunniteOps — System Architecture

**last updated: 2026-06-09 (mostly, some of this is still aspirational)**
**maintainer: me (Rafaël), ask me or Yusuf if something doesn't make sense**

---

## Overview

DunniteOps is a compliance pipeline for ANFO mix logging and post-blast fume reporting at quarry sites. The core goal is dead simple: capture shot data before and after detonation, crunch the fume/NOx numbers, and produce audit-ready PDF reports so inspectors don't shut us down.

There are three main stages. I'll draw this properly in Miro someday but until then, words.

---

## Stage 1 — Mix Ingestion

Field technicians log ANFO batch compositions via the mobile app (React Native, don't ask why, it was 2024 and someone had opinions). Data goes:

```
Field Device → HTTPS POST → API Gateway → mix-ingestor service → PostgreSQL (primary)
                                        ↓
                                   S3 raw-archive (append-only, DO NOT DELETE)
```

The `mix-ingestor` validates against the BlastSpec schema v2.3 (not v2.4, Dmitri said we can't upgrade until the field devices are patched, see JIRA-8827). If validation fails, the record goes to the `quarantine_queue` in RabbitMQ. Someone has to manually review those — currently that someone is Yusuf on Tuesdays.

Mix records include:
- `batch_id` (UUID)
- `anfo_ratio` — % ammonium nitrate by mass
- `sensitizer_type` — diesel, AL powder, or "other" (God help you if you pick "other")
- `moisture_pct` — critical for fume calc, see Stage 2
- `hole_count`, `hole_depth_m`, `stemming_length_m`
- `site_id` and `operator_id` from JWT claims

**NOTE:** the moisture sensor API is still broken on the Komatsu units at Site 7. Yusuf patched it to default to 0.8% which is... fine? probably fine. CR-2291.

---

## Stage 2 — Fume Classification Engine

This is the interesting bit. After a blast event is logged (triggered by the field detonation report, which comes in via a separate webhook), the fume classifier runs.

```
blast_event → fume-classifier (Python service) → fume_results table
                      ↓
            [Anderson-Bowen NOx model]
                      ↓
            fume class: 1 / 2 / 3 / 4 / 5 / 6
            (1 = whitest smoke / least toxic, 6 = you have a problem)
```

The Anderson-Bowen model is implemented in `classifier/ab_model.py`. We're using the 2019 revision coefficients hardcoded because the 2022 revision costs $4000/year to license. Pas mon problème tant que ça marche.

Inputs to the fume model:
- ANFO composition from Stage 1
- Actual vs. planned hole load (delta matters a LOT)
- Atmospheric conditions at blast time (temp, humidity, baro pressure) — pulled from WeatherStack API
- Observed smoke color from field report (subjective, I know, I know — #441)

Class 4+ automatically triggers an incident flag and emails the site manager. Class 5/6 also notifies the regulatory body endpoint (currently NZ WorkSafe webhook, will need to be configurable when we expand to AU).

---

## Stage 3 — Report Generation

```
fume_results + mix_records + site_metadata
        ↓
  report-builder (Node.js, Puppeteer)
        ↓
  PDF → S3 (reports bucket, 7-year retention per NZS 4269)
        ↓
  compliance-dashboard (Next.js)
```

Reports are generated in two flavors:
- **Shot Report** — one per blast, goes to site foreman + stored
- **Monthly Compliance Summary** — aggregated, auto-generated on the 1st of each month at 02:00 NZST (cron on the report-builder pod, see `k8s/cronjob-monthly.yaml`)

The PDF template is in `templates/compliance_report.html`. Do not touch the header logo path, it breaks in Puppeteer when you use relative paths, blocked since March 14. Use the absolute S3 URL.

---

## Data Flow Diagram (ASCII, sue me)

```
  ┌─────────────────────────────────────────────────────────────────┐
  │                        FIELD (edge)                             │
  │                                                                 │
  │   [Mobile App]  ──POST──►  [Detonation Logger]                 │
  └──────────┬──────────────────────────┬───────────────────────────┘
             │                          │
             ▼                          ▼
  ┌──────────────────┐       ┌──────────────────────┐
  │   API Gateway    │       │   Blast Webhook       │
  │   (Kong, v3.1)   │       │   (separate endpoint) │
  └────────┬─────────┘       └──────────┬────────────┘
           │                            │
           ▼                            ▼
  ┌──────────────────┐       ┌──────────────────────┐
  │  mix-ingestor    │       │  blast-event-handler  │
  │  (Go, port 8080) │       │  (Go, port 8082)      │
  └────────┬─────────┘       └──────────┬────────────┘
           │                            │
           ├──── PostgreSQL (writes) ◄──┘
           │
           ├──── S3 raw-archive
           │
           └──── RabbitMQ (quarantine / events)
                        │
                        ▼
           ┌──────────────────────────┐
           │   fume-classifier        │
           │   (Python 3.11)          │
           │   + WeatherStack API     │
           └──────────┬───────────────┘
                      │
                      ▼
           ┌──────────────────────────┐
           │   report-builder         │
           │   (Node 20, Puppeteer)   │
           └──────────┬───────────────┘
                      │
              S3 (reports) + Dashboard
```

---

## Services Summary

| Service | Language | Port | Replicas (prod) | Notes |
|---|---|---|---|---|
| mix-ingestor | Go 1.22 | 8080 | 3 | stateless |
| blast-event-handler | Go 1.22 | 8082 | 2 | stateless |
| fume-classifier | Python 3.11 | 8090 | 2 | kinda slow on cold start |
| report-builder | Node 20 | 3001 | 1 (cron) / 2 (web) | Puppeteer is a memory hog |
| compliance-dashboard | Next.js 14 | 3000 | 2 | Vercel in prod actually |
| api-gateway | Kong 3.1 | 443/80 | 2 | k8s ingress |

---

## Infra / Deployment

Kubernetes on EKS. Terraform in `infra/`. Don't run `terraform apply` without telling Fatima first — she has the prod AWS creds and she will find out anyway.

Secrets are in AWS Secrets Manager... mostly. There are a few things hardcoded in `config/` that I haven't moved over yet. TODO: clean that up before the audit (audit is September, it's fine).

Staging env is `staging.dunnite-ops.internal`. It shares a WeatherStack API key with prod which is bad and I know it's bad, it's on the list (blocked on #503).

---

## Known Issues / TODOs

- [ ] WeatherStack rate limiting hits us on busy blast days — need to add caching layer (asked Dmitri, no ETA)
- [ ] Quarantine queue processing is manual — Yusuf wants a UI for this, CR-2291 revisited
- [ ] fume-classifier cold start is ~12s, unacceptable if blast event comes in fast — keep-alive ping? 
- [ ] AU regulatory webhook not implemented yet — hardcoded to NZ WorkSafe for now
- [ ] Report template CSS breaks in Puppeteer on ARM nodes — pinned to x86 for now, ugly
- [ ] 모바일 앱 오프라인 모드 아직 없음 — if field has no signal, records are just lost. bad. JIRA-9012
- [ ] Add multi-site aggregated dashboard (Fatima has mockups somewhere, ask her)

---

## Security Notes

Access to the compliance reports S3 bucket is IAM-restricted per site. Site operators can only pull their own site's PDFs. The dashboard enforces this at the app layer too but the IAM policy is the real gate.

JWT issuer is Cognito (prod pool: `ap-southeast-2_xK8mQpR7v`). Token expiry is 8h — long, I know, but the field crews work long shifts and they were complaining about getting logged out mid-blast which is NOT the time.

---

*if you're reading this at 2am trying to understand why the fume classifier is returning class 0 for everything, check the WeatherStack API key first. it expires. i've been burned twice.*