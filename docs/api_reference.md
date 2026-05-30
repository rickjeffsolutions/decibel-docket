# DecibelDocket API Reference

> **⚠️ WARNING**: This doc was last regenerated against build `v0.9.1-rc2` which... does not exist anymore. Yusuf pushed the breaking refactor on Tuesday and I haven't had time to fully update this. Most of it is still accurate. Probably. The violation export section is definitely wrong, see note inline.

**Base URL**: `https://api.decibel-docket.city/v1`  
**Auth**: Bearer token in `Authorization` header. Get tokens from `/auth/issue` (not documented here yet — ask Fatima, she owns that service)  
**Rate limit**: 120 req/min per token. If you're hitting this you're doing something wrong.

---

## Sensor Ingestion

### POST `/ingest/reading`

Accepts a raw dB reading from a registered field sensor. This is the hot path, do NOT add middleware here, I'm looking at you Marcus (#CR-2291).

**Request body**:
```json
{
  "sensor_id": "string",
  "timestamp_utc": "ISO8601",
  "db_level": "float",
  "frequency_hz": "float | null",
  "location_override": "GeoJSON Point | null"
}
```

**Notes**:
- `db_level` should be A-weighted. If you send Z-weighted values everything downstream breaks and we get paged at 3am. Yes this has happened.
- `location_override` only accepted if sensor was registered with `allow_drift: true`. Otherwise 422.
- Timestamps more than 90 seconds in the past are accepted but flagged. More than 10 minutes stale → silently dropped. TODO: make this configurable, JIRA-8812

**Response** `202 Accepted`:
```json
{
  "reading_id": "uuid",
  "ingested_at": "ISO8601",
  "above_threshold": true,
  "applicable_zone": "string | null"
}
```

**Errors**:
- `400` — malformed body
- `401` — bad/expired token
- `404` — sensor_id not registered. Register it first via admin panel, there's no API for that yet lol
- `422` — validation failed (location_override rejected, db_level out of range [0,194], etc.)
- `503` — Kafka is down again

---

### GET `/ingest/sensors`

Returns list of all registered sensors. Paginated. Extremely boring endpoint, does what it says.

**Query params**:
| param | type | default | notes |
|---|---|---|---|
| `page` | int | 1 | |
| `per_page` | int | 50 | max 200, don't ask for more |
| `zone_id` | string | — | filter by zone |
| `active_only` | bool | true | |

**Response** `200 OK`:
```json
{
  "sensors": [...],
  "total": 412,
  "page": 1,
  "per_page": 50
}
```

Individual sensor objects have `last_heartbeat` which I'm honestly not sure is reliable right now. See #441. Dmitri was supposed to look at this.

---

## Permit Sync

### POST `/permits/sync`

Pulls current noise permit data from the city's permit system and reconciles against our local cache. Should be called by the cron job, not by you. But the cron job is broken on staging so we're calling it manually. C'est la vie.

**Request body**: empty (or `{}`, both work, don't ask why)

**Response** `200 OK`:
```json
{
  "synced_at": "ISO8601",
  "permits_updated": 14,
  "permits_added": 2,
  "permits_expired": 1,
  "conflicts": []
}
```

`conflicts` is populated if we got data from the city that contradicts what we have locally. This should never happen but it does happen. If you get conflicts, uh, email permits@[city]. Good luck.

**Notes**:
- This hits an undocumented city API. The endpoint changes every 3-4 months when they "upgrade" their system. Last breakage: 2026-03-07. We have no SLA with them.
- Timeout is 45s. If the city system is slow (common on Mondays for some reason???) you'll get a 504 from us.
- Das ist kein idempotenter Endpunkt. Don't hammer it.

---

### GET `/permits/{permit_id}`

**Path param**: `permit_id` — the city-assigned permit number, e.g. `NP-2026-00441`

**Response** `200 OK`:
```json
{
  "permit_id": "NP-2026-00441",
  "holder_name": "string",
  "address": "string",
  "zone_id": "string",
  "valid_from": "ISO8601",
  "valid_until": "ISO8601",
  "max_db_daytime": 85.0,
  "max_db_nighttime": 70.0,
  "conditions": ["string"],
  "active": true
}
```

`conditions` is free text from the city clerk. I've seen values like "No bass after 11pm" and "Complainant is known nuisance, see file." Not our data, not our problem.

---

## Complaint Intake

### POST `/complaints/submit`

Public-facing endpoint. This is what the mobile app hits. Auth is different here — uses `X-App-Token` header with the public app token, not the bearer scheme. Yes they're different. No I'm not refactoring it right now.

> public app token for dev env: `dd_pub_dev_9xK2mT8vP3wL5yN7qB0rJ4uA6cD1fG`  
> **TODO move this to env before launch** — Fatima said this is fine for testing but I keep forgetting

**Request body**:
```json
{
  "reporter_contact": "string | null",
  "location": "GeoJSON Point",
  "description": "string",
  "estimated_db": "float | null",
  "source_type": "construction | music | machinery | other",
  "evidence_urls": ["string"],
  "anonymous": "bool"
}
```

`reporter_contact` is required if `anonymous: false`. Required to be null if `anonymous: true`. The validation error message for getting this wrong is terrible, I know, ticket is open (JIRA-9103).

`evidence_urls` should be pre-signed S3 URLs from our upload service (`/upload/evidence`). Max 5. We don't validate that these actually point to our bucket, which is a problem I've been meaning to fix since blocked since March 14.

**Response** `201 Created`:
```json
{
  "complaint_id": "uuid",
  "submitted_at": "ISO8601",
  "case_number": "string",
  "nearest_sensor_id": "string | null",
  "auto_corroborated": false
}
```

`auto_corroborated: true` means we found a sensor reading within 200m within the last 15 minutes that was above threshold. When this is true the complaint goes straight to the officer queue. When false it goes into the "needs review" pile which, uh, doesn't have great SLA currently.

---

### GET `/complaints/{complaint_id}/status`

Public status check. Returns the minimum viable info so complainants can see if their report went anywhere.

```json
{
  "complaint_id": "uuid",
  "case_number": "string",
  "status": "received | under_review | corroborated | dismissed | actioned",
  "last_updated": "ISO8601",
  "public_notes": "string | null"
}
```

`public_notes` is manually written by whoever handles the case. Usually null. Occasionally contains something useful.

---

## Violation Export

### GET `/violations/export`

⚠️ **THIS SECTION IS WRONG.** The response format changed completely in v0.9.3 after Reza's refactor. What's documented below is the v0.9.1 format. I'll update this when I've had sleep. The new format has a `penalty_schedule` nested object that didn't exist before and the `officer_id` field was removed for GDPR reasons (or so I'm told).

~~**Query params**:~~
| param | type | notes |
|---|---|---|
| `from` | ISO8601 date | required |
| `to` | ISO8601 date | required, max range 90 days |
| `zone_id` | string | optional |
| `status` | `open\|closed\|all` | default `all` |
| `format` | `json\|csv` | default `json` |

~~**Response** `200 OK` (JSON format, OLD FORMAT, do not trust):~~
```json
{
  "export_id": "uuid",
  "generated_at": "ISO8601",
  "violations": [
    {
      "violation_id": "uuid",
      "complaint_id": "uuid | null",
      "sensor_reading_ids": ["uuid"],
      "location": "GeoJSON Point",
      "db_peak": 94.2,
      "zone_limit": 75.0,
      "excess_db": 19.2,
      "occurred_at": "ISO8601",
      "officer_id": "string",
      "status": "open",
      "fine_amount_usd": 250.00
    }
  ],
  "total": 7
}
```

CSV format still works and hasn't changed, that's what the city auditor's office actually uses. JSON is the broken one.

**Headers on response**:
- `X-Export-Token`: use this if you need to re-download the same export within 24h
- `X-Record-Count`: total violations in export before pagination

pagination: this endpoint is NOT paginated, it dumps everything. For 90-day exports this can be... a lot. The city legal team asked for this and I wasn't going to argue with city legal.

---

## Errors

All errors follow:
```json
{
  "error": "string",
  "code": "SNAKE_CASE_CODE",
  "detail": "string | null",
  "request_id": "uuid"
}
```

Keep the `request_id` if you need to file a bug. Otherwise I can't find anything in the logs.

---

## Appendix: Zone IDs

Zone IDs are assigned by the city and look like `Z-NW-04`. There's no API to list them. There's a spreadsheet. Ask Marcus for the spreadsheet. He doesn't want to give you the spreadsheet but he will if you ask twice.

---

*последний раз нормально обновлялось в январе, остальное — примерно правда*