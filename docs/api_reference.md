# DunniteOps API Reference

**Version:** 2.3.1 (last updated 2026-06-09, yes I know the changelog says 2.2.8, I'll fix it)

Base URL: `https://api.dunniteops.io/v2`

Auth: Bearer token in header. Token obtained from `/auth/token`. Ask Priya if you've lost yours again — it's the third time this month.

---

## Authentication

### POST /auth/token

Get a session token. Expires in 8 hours or whenever the session daemon crashes, whichever comes first.

**Request body:**

```json
{
  "username": "string",
  "password": "string",
  "site_code": "string"   // your quarry's 6-char site identifier
}
```

**Response:**

```json
{
  "token": "string",
  "expires_at": "ISO8601",
  "site_id": "integer",
  "permissions": ["blast:read", "blast:write", "nox:submit", "inventory:write"]
}
```

**Notes:**
- `site_code` is mandatory since the October multi-tenancy migration (CR-2291). Don't skip it.
- If you get a 403 and your creds are correct, it's probably the IP allowlist. Talk to Seb.

---

## Blast Events

### GET /blasts

Returns paginated list of blast events for the authenticated site.

**Query parameters:**

| Param | Type | Default | Description |
|---|---|---|---|
| `page` | int | 1 | Page number |
| `per_page` | int | 50 | Max 200. Don't ask for more, the DB will cry |
| `from_date` | date | 30 days ago | ISO8601 date |
| `to_date` | date | today | ISO8601 date |
| `status` | string | all | `planned`, `executed`, `aborted`, `under_review` |
| `pattern_id` | int | — | Filter by drill pattern |

**Response:**

```json
{
  "total": 412,
  "page": 1,
  "per_page": 50,
  "data": [
    {
      "blast_id": "BL-20260601-0042",
      "site_id": 17,
      "executed_at": "2026-06-01T09:14:00+10:00",
      "status": "executed",
      "pattern_id": 88,
      "anfo_mass_kg": 1840.5,
      "boosters_used": 24,
      "detonator_ids": ["DET-00441", "DET-00442"],
      "misfires": 0,
      "nox_report_submitted": true,
      "supervisor": "Tanvir Okafor",
      "notes": "wind shift at T-10, delayed 20min per protocol"
    }
  ]
}
```

---

### POST /blasts

Create a new blast event record. Use this BEFORE the blast for pre-blast planning entries. Can be updated after.

**Request body:**

```json
{
  "pattern_id": 88,
  "planned_at": "2026-06-20T08:00:00+10:00",
  "anfo_mass_kg": 2100.0,
  "anfo_mix": {
    "ammonium_nitrate_pct": 94.5,
    "fuel_oil_pct": 5.5,
    "sensitizer": "none"
  },
  "hole_count": 36,
  "boosters_planned": 36,
  "detonator_ids": ["DET-00551", "DET-00552"],
  "supervisor_id": 204,
  "weather_check_required": true
}
```

**Response:** `201 Created` with full blast object (same schema as GET /blasts item).

**Validation notes:**
- `anfo_mix.ammonium_nitrate_pct + anfo_mix.fuel_oil_pct` must equal 100. We don't check for additives yet — TODO: JIRA-8827 (Federica's ticket, been open since March)
- `detonator_ids` must all exist in inventory and be in `available` state
- If `weather_check_required: true`, a weather record must be posted to `/blasts/{id}/weather` before status can move to `executed`

---

### GET /blasts/{blast_id}

Get single blast event. blast_id format is `BL-YYYYMMDD-NNNN`.

**Response:** Full blast object. Same as array item above but also includes:

```json
{
  "...": "all fields above",
  "drill_pattern": {
    "burden_m": 3.2,
    "spacing_m": 3.5,
    "depth_m": 8.0,
    "subdrill_m": 0.8,
    "stemming_m": 2.5
  },
  "post_blast": {
    "fume_class": 2,
    "nox_ppm_peak": 184,
    "nox_duration_sec": 47,
    "fume_color": "orange",
    "wind_speed_ms": 3.1,
    "wind_direction_deg": 218,
    "recorded_by": "Tanvir Okafor",
    "images": ["https://storage.dunniteops.io/..."]
  }
}
```

**Fume class reference:** Class 1 = pale yellow, Class 2 = orange-brown, Class 3 = dark orange/red. Anything Class 3 needs an incident report via `/incidents` — this is not optional, this is literally the law.

---

### PATCH /blasts/{blast_id}

Update blast record. Partial updates OK. Some fields are locked once status = `executed` — you cannot change `anfo_mass_kg` or `detonator_ids` after execution. You CAN update `notes` and `post_blast` data.

**Locking behavior:** If you try to update a locked field you get 422 with `field_locked` error code. This confused Hamid for like a week, putting it here.

---

### DELETE /blasts/{blast_id}

Only works on `planned` or `aborted` blasts. Soft delete — record is retained for audit. No, you cannot hard delete. No. Stop asking.

---

## Detonator Inventory

### GET /inventory/detonators

List all detonators for site.

**Query params:**

| Param | Type | Description |
|---|---|---|
| `status` | string | `available`, `allocated`, `fired`, `lost`, `damaged` |
| `batch_id` | string | Filter by manufacturer batch |
| `expires_before` | date | Find detonators expiring soon — run this monthly |

**Response:**

```json
{
  "total": 880,
  "data": [
    {
      "det_id": "DET-00441",
      "batch_id": "BTH-2025-NOV-07",
      "manufacturer": "Dyno Nobel",
      "type": "electronic",
      "delay_ms": 500,
      "status": "fired",
      "allocated_to_blast": "BL-20260601-0042",
      "expiry_date": "2028-03-01",
      "received_at": "2025-11-14",
      "received_by": "Priya Sundaram"
    }
  ]
}
```

---

### POST /inventory/detonators/receive

Log receipt of new detonator stock. This endpoint writes to both the inventory table and the compliance audit log. Si falla, check the audit_log service first — there's a known race condition (see #441, reproduces maybe 1 in 30 times, Sebastián is looking at it).

**Request body:**

```json
{
  "batch_id": "string",
  "manufacturer": "string",
  "type": "electronic | shock_tube | plain",
  "quantity": 100,
  "delay_ms": 500,
  "expiry_date": "2029-01-01",
  "received_by_user_id": 204,
  "purchase_order": "PO-2026-0088",
  "cert_of_conformity_url": "https://..."
}
```

`cert_of_conformity_url` — I know uploading the cert is annoying but the auditors flagged us in February for not having them. Please just do it.

---

### PATCH /inventory/detonators/{det_id}

Update status or notes on a single detonator. Common use: mark as `damaged` or `lost`. Lost detonators trigger a notification to the site supervisor and are flagged in the next compliance export. This is non-negotiable per Regulation 47(3)(b).

---

## NOx / Fume Reports

This is probably the most important part of the whole API from a compliance standpoint. I'm not kidding, this is what auditors actually look at.

### POST /blasts/{blast_id}/nox_report

Submit post-blast fume report. Must be submitted within 4 hours of blast execution. After 4 hours the endpoint still works but it sets `late_submission: true` on the record and that shows up on your compliance dashboard in red. No, I can't remove that flag after the fact.

**Request body:**

```json
{
  "observed_at": "2026-06-01T09:22:00+10:00",
  "fume_class": 2,
  "nox_ppm_peak": 184,
  "nox_duration_sec": 47,
  "nox_meter_id": "NM-0033",
  "fume_color": "orange",
  "plume_drift_direction": "NNW",
  "wind_speed_ms": 3.1,
  "wind_direction_deg": 218,
  "nearest_receptor_m": 620,
  "personnel_evacuated": false,
  "observed_by_user_id": 204,
  "notes": "fumes cleared within expected dispersion window",
  "image_upload_ids": ["img_7f3a", "img_7f3b"]
}
```

**Response:**

```json
{
  "nox_report_id": "NR-20260601-0042",
  "blast_id": "BL-20260601-0042",
  "submitted_at": "2026-06-01T12:58:00+10:00",
  "late_submission": false,
  "compliance_status": "pass",
  "fume_class_threshold_breach": false,
  "auto_incident_triggered": false
}
```

`compliance_status` — can be `pass`, `warn`, or `breach`. A `breach` means the NOx reading exceeded the site's permitted level (configured per site in admin settings). A breach auto-creates an incident record. If `auto_incident_triggered: true` you need to follow up via `/incidents/{id}` within 24h. Hannes built this flow and it works but the incident email sometimes goes to spam, FYI.

---

### GET /blasts/{blast_id}/nox_report

Retrieve the NOx report for a blast. Returns 404 if not yet submitted. Frontend polls this every 90 seconds after a blast is marked executed — this is fine, endpoint is cached.

**Response:** Full nox report object as above plus historical peak readings if the meter uploaded raw data.

---

### GET /nox_reports/export

Export NOx reports for a date range. Used for regulatory submission — output format matches Queensland Mines Inspectorate template (as of their 2025 update; if they update the template again we're in trouble, TODO: set up a webhook or something to get notified, ask Federica if she has a contact there).

**Query params:**

| Param | Type | Required | Description |
|---|---|---|---|
| `from_date` | date | yes | Start of reporting period |
| `to_date` | date | yes | End of reporting period |
| `format` | string | no | `json` (default) or `csv` |
| `include_images` | bool | no | Adds signed S3 URLs for fume photos |

**Rate limit:** 10 requests/minute. The export query is expensive. We had a situation in April.

---

## Incidents

### POST /incidents

Manually create an incident record. Usually auto-created by compliance breach but can be created manually too.

**Minimal request:**

```json
{
  "incident_type": "fume_breach | misfire | lost_explosive | near_miss | other",
  "blast_id": "BL-20260601-0042",
  "description": "string",
  "severity": 1,
  "reported_by_user_id": 204
}
```

Severity 1-4. 4 is critical — sends page to Priya's phone regardless of time. Don't test this in prod. Tanvir did this on a Saturday and we all heard about it.

---

### GET /incidents

List incidents. Filterable by `status` (`open`, `under_review`, `closed`), `severity`, date range.

---

### PATCH /incidents/{incident_id}

Update incident — add findings, close it out, attach regulatory submission reference. Required fields for closing: `resolution_notes` and `closed_by_user_id`. You cannot close an incident without resolution notes. Yes this is intentional.

---

## Error Codes

| Code | Meaning |
|---|---|
| `auth_expired` | Token expired, re-authenticate |
| `site_mismatch` | Token site doesn't match resource site |
| `field_locked` | Field cannot be updated in current status |
| `detonator_unavailable` | Det ID exists but not in `available` state |
| `nox_meter_not_registered` | meter_id not in site's registered equipment |
| `late_submission` | NOx report past 4-hour window (warning, not error) |
| `blast_not_executed` | Cannot submit NOx report for unexecuted blast |
| `report_already_submitted` | NOx report already exists for this blast — use PATCH |
| `compliance_breach` | Reading exceeded permit level, incident auto-created |
| `audit_log_failure` | 500-ish — audit service down, retry in 30s |

---

## Webhooks

Configure webhooks via admin settings UI (we don't have a webhooks API yet, it's on the roadmap, don't @ me). Events that fire webhooks:

- `blast.executed`
- `blast.aborted`
- `nox_report.submitted`
- `nox_report.late`
- `incident.created`
- `incident.severity_4`
- `detonator.lost`
- `compliance.breach`

Payload is always `{ "event": "string", "timestamp": "ISO8601", "site_id": int, "resource_id": "string" }` plus a `data` key with the relevant object. HMAC-SHA256 signature in `X-DunniteOps-Signature` header. Shared secret set in site admin panel.

---

## SDK / Client libs

Python: `pip install dunniteops-client` — reasonably up to date, I push updates when I remember
Node: `npm install @dunniteops/sdk` — needs work, don't use the TypeScript types in 0.9.x they are wrong
.NET: не готово, извините. Maybe Q3.

---

*If something here is wrong or out of date, открой тикет or just ping me. — Kaspar*