# Partner API Overview

**Audience:** External partner engineering teams integrating CRM and lead flows  
**Status:** Shareable externally  
**Version:** 1.6

This document is the standalone overview for the Installio/Breengy Partner API. It covers environments, authentication, endpoint selection, usage guidance, rate limiting, webhook events, and error handling.

**Related docs**

| Doc | Use when |
| --- | -------- |
| [Partner Lead Submit](./Partner-Lead-Submit-API.md) | Create heat or solar leads (`POST /partnerLeadSubmit`) |
| [Partner Estimate Submit](./partnerEstimateSubmit.md) | Estimate only, no Spruce job (`POST /partnerEstimateSubmit`) |
| [Update Lead Customer](./updateLeadCustomer.md) | Patch customer / callback / `outreachAllowed` on an existing lead (`PATCH /updateLeadCustomer`) |
| [Get Leads](./partnerGetLeads.md) | List or fetch leads and current `sales_status` / `sales_phase` (`GET /leads`) |
| [Get Jobs](./partnerGetJobs.md) | List or fetch jobs for a lead or property (`GET /jobs`) |
| [Update lead proposal](./updateLeadProposal.md) | Mark a lead `proposal_accepted` or `closed_lost` (`POST /updateLeadProposal`) |
| [Webhook subscriptions](./partnerWebhookSubscriptions.md) | Set the destination URL and read the signing secret (`/partnerWebhookSubscriptions`) |

Webhooks (`lead_created`, `job.created`, `job.status_changed`, `sales.status_changed`, `job.scheduled`, `job.rescheduled`, `job.unscheduled`) are documented in §4–§5 below. Use [Get Leads](./partnerGetLeads.md) to pull/reconcile a lead, and [Get Jobs](./partnerGetJobs.md) to pull/reconcile a job, if a webhook was missed.

### Changelog

#### 1.6 — Jobs, lead outcome, and webhook delivery

- New docs: [Get Jobs](./partnerGetJobs.md) (`GET /jobs`) and [Update lead proposal](./updateLeadProposal.md) (`POST /updateLeadProposal`).
- `POST /updateLeadProposal`: a repeat returns `idempotent: true` with the lead's current `sales_status` and `sales_phase`. A `409` returns the current partner-facing `sales_status`.
- Webhook subscriptions: omitting `eventTypes` means every event, including events added later. An unknown event name now returns `400` instead of being saved.
- Webhook delivery is clarified: each event is sent once and is not retried. Reconcile with GET `/leads` and GET `/jobs`.
- GET `/leads` and GET `/jobs`: a filtered page can be empty while `next_cursor` is set. Keep reading until `next_cursor` is `null`.

#### 1.5 — `job.created`

**Breaking for partners who treated create-with-date as `job.scheduled` or create as `job.status_changed`.**

- New event: `job.created` once when any job is created (install, survey, remedial, and every other path).
- A job created with a date already set no longer sends `job.scheduled`. Read that date from `schedule` on `job.created`.
- Creation no longer sends `job.status_changed`. The initial status is `status` on `job.created`.
- **Migration:** subscribe to `job.created`. Use it for jobs (including surveys) that arrive already booked. Keep listening to `job.scheduled` only for dates added later to an existing job.

---

## 1. Base URLs and environments

All endpoints are deployed as Google Cloud Functions in `europe-west2`.

- **Development (example):**  
  `https://europe-west2-co-pilot-dev-f762b.cloudfunctions.net`
- **Production (example):**  
  `https://europe-west2-co-pilot-b7f8e.cloudfunctions.net`
- **Local emulator (example):**  
  `http://127.0.0.1:5001/<project-id>/europe-west2`

Confirm exact URLs with your platform administrator before go-live.

---

## 2. Authentication

Every Partner API endpoint uses a partner API key in the `Authorization` header.

Recommended format:

```http
Authorization: Bearer <partner-api-key>
```

Also accepted:

```http
Authorization: ApiKey <partner-api-key>
Authorization: api-key <partner-api-key>
Authorization: <partner-api-key>
```

Behavior:

- Missing/invalid key -> `401`
- Disabled key -> `401`
- Valid key attributes each request to one `partnerId`

---

## 3. Endpoint catalog

| Endpoint                 | Method(s)       | Purpose                                                                                                              | Details                                                        |
| ------------------------ | --------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| `/partnerLeadSubmit`     | `POST`          | Full lead flow: heat (`leadType=heat`, default if omitted) or solar (`leadType=solar`)                                | [Partner-Lead-Submit-API.md](./Partner-Lead-Submit-API.md)     |
| `/updateLeadCustomer`    | `PATCH`         | Update customer contact, `callbackRequest`, and/or `outreachAllowed` on an existing lead                             | [updateLeadCustomer.md](./updateLeadCustomer.md)               |
| `/leads`                 | `GET`           | List/fetch partner-scoped leads with Installio `sales_status` / `sales_phase`                                        | [partnerGetLeads.md](./partnerGetLeads.md)                     |
| `/jobs`                  | `GET`           | List/fetch partner-scoped jobs, including surveys and remedials on a property                                        | [partnerGetJobs.md](./partnerGetJobs.md)                       |
| `/updateLeadProposal`    | `POST`          | Mark a partner lead `proposal_accepted` or `closed_lost`                                                             | [updateLeadProposal.md](./updateLeadProposal.md)               |
| `/partnerWebhookSubscriptions` | `GET`, `POST`, `PUT` | Set the HTTPS URL that receives partner webhooks, and read or rotate the signing secret                    | [partnerWebhookSubscriptions.md](./partnerWebhookSubscriptions.md) |
| `/partnerEstimateSubmit` | `POST`          | Heat pump estimate only (no Spruce job)                                                                              | [partnerEstimateSubmit.md](./partnerEstimateSubmit.md)         |
| Lead created webhook     | Partner webhook | OMS → Partner                                                                                                        | Sends `lead_created` when a lead is created, to partner `webhookUrl` |
| Job created webhook      | Partner webhook | OMS → Partner                                                                                                        | Sends `job.created` once when a job is created                  |
| Job status webhook       | Partner webhook | OMS → Partner                                                                                                        | Sends `job.status_changed` updates to partner `webhookUrl`     |
| Sales status webhook     | Partner webhook | OMS → Partner                                                                                                        | Sends `sales.status_changed` updates to partner `webhookUrl`   |
| Job scheduled webhook    | Partner webhook | OMS → Partner                                                                                                        | Sends `job.scheduled` when a job schedule is confirmed          |
| Job rescheduled webhook  | Partner webhook | OMS → Partner                                                                                                        | Sends `job.rescheduled` when a confirmed schedule changes      |
| Job unscheduled webhook  | Partner webhook | OMS → Partner                                                                                                        | Sends `job.unscheduled` when a confirmed schedule is withdrawn  |

---

## 4. Usage guide

## 4.0 Lead created webhook flow

When a lead is created in Leads OMS, OMS may send a webhook to your configured `webhookUrl`.

This covers every create route that writes an OMS lead, including partner API and portal submissions, the estimate widget, leads created manually in OMS, and leads created through other Installio intake channels (including inbound email). A later update to that lead does not send `lead_created` again.

Trigger behavior:

- Sends `lead_created` once, when the lead document is created.
- Delivery is partner-scoped (only for leads belonging to your partner).
- Payload includes contact details, address, Installio pipeline position (`sales_status` / `sales_phase`), identifiers, and `partner_reference` when the lead has one.
- ECS integration fields and quote or price amounts are not included.
- Uses the same delivery rules (HTTPS POST, 8s timeout, `2xx` success, best-effort logging on failure).

## 4.0.1 Job created webhook flow

When an Installio job is created for a partner's lead or property, OMS may send a webhook to your configured `webhookUrl`.

This covers every way a job is created, including an install created when a proposal is accepted, a survey, and a remedial. A later update to that job does not send `job.created` again.

Trigger behavior:

- Sends `job.created` once, when the job document is created, for every job type.
- Delivery is partner-scoped (only for jobs belonging to your partner).
- Payload includes `job_id`, `job_ref`, `job_type`, `status`, `lead_id`, `project_id`, `property_id`, and the schedule if a date or time was already set.
- A job created with a date already set does not also send `job.scheduled`. Read that date from `schedule` on `job.created`. `job.scheduled` is sent only when a date is added later to an existing job.
- Creation does not send `job.status_changed`. The initial status is `status` on `job.created`.
- Uses the same delivery rules (HTTPS POST, 8s timeout, `2xx` success, best-effort logging on failure).

## 4.1 Job status webhook flow

When an Installio job/project status changes, OMS may send a webhook to your configured `webhookUrl`.

Trigger behavior:

- Sends `job.status_changed` only when a later update changes the job status. Creation does not send it. The initial status is `status` on `job.created`.
- Delivery is partner-scoped (only for jobs belonging to your partner).
- `job_id` is included when available.

Delivery to partner `webhookUrl`:

- Method: `POST`
- Header: `Content-Type: application/json`
- User agent: `Installio-Partner-Webhook/1.0`
- Header: `X-Installio-Timestamp` — unix seconds
- Header: `X-Installio-Signature` — `t=<timestamp>,v1=<hex>`. `v1` is HMAC-SHA256 of `${timestamp}.${rawBody}` using the subscription `signingSecret`. Verify the exact request body. Reject timestamps older than 5 minutes.
- The signing secret is not sent as a query parameter.
- Timeout: 8 seconds
- Success criteria: any `2xx` response from partner endpoint
- Non-`2xx` or timeout/network errors are logged as delivery failures
- Set the URL and read the secret with [webhook subscriptions](./partnerWebhookSubscriptions.md). There is no OMS field and the URL is not set when a lead is created.

## 4.1.1 Sales status webhook flow

When a lead’s Installio `sales_status` changes, OMS may send a webhook to the same partner `webhookUrl`.

Trigger behavior:

- Reads fine-grain `sales_status` and coarse `sales_phase` (Installio snake_case).
- Sends webhook only when `old_sales_status !== new_sales_status`.
- Delivery is partner-scoped via the same webhook subscription(s) as job status events.
- Uses the same delivery rules (HTTPS POST, 8s timeout, `2xx` success, best-effort logging on failure).
- If status advances several steps in one update, you receive a single event with the previous and new values (intermediate statuses may be skipped). Rapid successive updates produce one event per change.

## 4.1.2 Job schedule webhook flow

When any Installio job is scheduled, rescheduled, or unscheduled, OMS may send a webhook to the same partner `webhookUrl`. This covers every job type, including surveys.

These events fire at the same moments as the partner schedule emails. They are not gated by the partner’s email settings.

Trigger behavior:

- `job.scheduled` when an existing job gains a confirmed start date and is not cancelled. A job created with a date already set does not send `job.scheduled`; that date is on `job.created`. A job confirmed again after it was unscheduled sends `job.scheduled`, not `job.rescheduled`.
- `job.rescheduled` when a confirmed schedule changes.
  - Fixed-duration jobs (`survey`, `service`, `callOut`): the start date or start time changes. A change to the end date alone does not send an event.
  - Date-range jobs (`install`, `firstFix`, `remedial`, `other`): the start date, end date, or start time changes.
- `job.unscheduled` when a confirmed schedule is withdrawn.
  - `reason` is `cancelled` when the job status becomes `cancelled`.
  - `reason` is `unscheduled` when the start date is cleared without a cancellation.
  - `schedule` is the schedule that was withdrawn.
- Delivery is partner-scoped via the same webhook subscription(s) as job status events (only jobs belonging to your partner).
- Uses the same delivery rules (HTTPS POST, 8s timeout, `2xx` success, best-effort logging on failure).

Schedule instants are ISO-8601 UTC. `timezone` is always `Europe/London`. Format `start_at`, `end_at`, and `start_time` in that zone. Do not treat the UTC clock as the wall clock: the UK observes Greenwich Mean Time (UTC+0) and British Summer Time (UTC+1), including the clock-change weekends.

## 4.2 Lead submission endpoint

- Use `partnerLeadSubmit` when you need the full lead pipeline (Spruce job submission and downstream processing for **heat**, or OpenSolar when `leadType`/`projectType` is `solar`).
- **`leadType` is optional** until ECS starts sending it. Omitted / empty values default to **heat**. Pass `solar` (or `pv`) for solar leads. Invalid values return HTTP 400.
- This endpoint requires partner API key auth.
- It supports direct or wrapped payload (`data`) formats.
- It applies the same partner rate limits.
- EPC identifier note: use certificate number/RRN (`epcData.epcCertificateNumber`) for heat leads.
- OpenSolar URLs may be supplied on solar leads but are **not** returned in the API response.
- Full payload and response spec: [Partner-Lead-Submit-API.md](./Partner-Lead-Submit-API.md)

## 4.2.1 Lead contact update endpoint

- Use `updateLeadCustomer` when you already have a `leadId` and need to change **customer** name, email, phone, **callback** preferences, and/or **`outreachAllowed`**.
- **Method:** `PATCH` only.
- Requires the same partner API key; the lead must belong to the authenticated partner.
- Updates customer details on the lead.
- Full spec: [updateLeadCustomer.md](./updateLeadCustomer.md)

## 4.2.2 Update lead proposal

- Use **POST `/updateLeadProposal`** when the partner owns the proposal stage and needs to mark their lead `proposal_accepted` or `closed_lost`.
- `proposal_accepted` marks the lead accepted. The response does not include a job. A heat-trial lead waits for Sales Handover; the partner then receives `job.created`.
- Solar `proposal_accepted` updates the lead only. The install job still waits for Design Validated.
- `closed_lost` closes the lead and does not create a job.
- Full spec: [updateLeadProposal.md](./updateLeadProposal.md)

## 4.2.3 Discover / reconcile leads

- Use **GET `/leads`** to list or fetch partner-scoped leads and read Installio `sales_status` / `sales_phase`.
- Full spec: [partnerGetLeads.md](./partnerGetLeads.md)

## 4.2.4 Discover / reconcile jobs

- Use **GET `/jobs`** to list or fetch partner-scoped jobs.
- `lead_id` returns jobs linked to that lead. It does not add other jobs on the same property.
- `property_id` returns every job linked to that property, including a survey or remedial on a different lead.
- Each job includes `job_url`, the same URL for the partner portal and OMS.
- Full spec: [partnerGetJobs.md](./partnerGetJobs.md)

## 4.3 Set partner `webhookUrl`

The destination URL is set with the partner API, using the same API key as lead submit. It is not a field in OMS, and it is not part of creating a lead.

```http
POST /partnerWebhookSubscriptions
Authorization: Bearer <partner-api-key>
Content-Type: application/json

{
  "webhookUrl": "https://partner.example.com/installio/webhooks"
}
```

`webhookUrl` must be a public `https://` URL. The response includes `signingSecret` (`whsec_…`). Store that value on your server and use it to verify `X-Installio-Signature` on every delivery. `GET /partnerWebhookSubscriptions` returns the secret again. `PUT` with `rotateSigningSecret: true` replaces it.

Full request, response, and verification steps: [partnerWebhookSubscriptions.md](./partnerWebhookSubscriptions.md).

We send `POST` requests with a JSON body when a lead is created, when a job is created, when a job is scheduled, rescheduled, or unscheduled, and whenever OMS detects a job status or sales status change. Distinguish events with `event_type`. Your endpoint should return HTTP `2xx` within 8 seconds.

---

## 5. Payload sent to partner `webhookUrl`

Event types currently emitted:

- `lead_created`
- `job.created`
- `job.status_changed`
- `sales.status_changed`
- `job.scheduled`
- `job.rescheduled`
- `job.unscheduled`

### 5.0.1 `job.created`

```json
{
  "event_type": "job.created",
  "event_id": "uuid",
  "occurred_at": "2026-06-01T09:00:00.000Z",
  "job_id": "project-id",
  "job_ref": "INS-100",
  "job_type": "survey",
  "status": "inPlanning",
  "lead_id": "lead-id",
  "project_id": "project-id",
  "property_id": null,
  "timezone": "Europe/London",
  "schedule": {
    "start_at": "2026-06-14T08:00:00.000Z",
    "end_at": null,
    "start_time": "2026-06-14T08:00:00.000Z"
  },
  "created_at": "2026-06-01T09:00:00.000Z"
}
```

`job_type` is `survey`, `install`, `firstFix`, `remedial`, `service`, `callOut`, or `other`. `schedule.start_at`, `schedule.end_at`, and `schedule.start_time` are null when that value was not set at creation. `timezone` is always `Europe/London`.

### 5.1 `job.status_changed`

```json
{
  "event_type": "job.status_changed",
  "event_id": "uuid",
  "occurred_at": "2026-05-05T08:00:00.000Z",
  "job_id": "string-or-null",
  "old_status": "string-or-null",
  "new_status": "string-or-null",
  "lead_id": "optional-string",
  "project_id": "optional-string"
}
```

### 5.2 `sales.status_changed`

```json
{
  "event_type": "sales.status_changed",
  "event_id": "uuid",
  "occurred_at": "2026-05-05T08:00:00.000Z",
  "lead_id": "string",
  "sales_status": "survey_booked",
  "sales_phase": "survey",
  "old_sales_status": "new",
  "new_sales_status": "survey_booked",
  "old_sales_phase": "new",
  "new_sales_phase": "survey",
  "old_status": "new",
  "new_status": "survey_booked",
  "project_id": "optional-string"
}
```

Supported `sales_status` values (fine-grain): `new`, `attempted_contact`, `contacted`, `consultation_booked`, `consultation_completed`, `survey_required`, `survey_booked`, `survey_in_progress`, `survey_completed`, `quote_in_progress`, `proposal_sent`, `proposal_accepted`, `validation_survey_booked`, `validation_survey_completed`, `validation_in_progress`, `validation_completed`, `won`, `closed_lost`.

Supported `sales_phase` values (coarse / partner default): `new`, `qualifying`, `survey`, `quote`, `validation`, `won`, `lost`.

Sales Handover is internal. A heat-trial lead stays `proposal_accepted` / `won` for partners when it reaches Sales Handover, and `sales.status_changed` is not sent for that step. The install job arrives as `job.created`.

### 5.3 `job.scheduled`

```json
{
  "event_type": "job.scheduled",
  "event_id": "uuid",
  "occurred_at": "2026-06-14T09:00:00.000Z",
  "job_id": "string-or-null",
  "project_id": "optional-string",
  "lead_id": "optional-string",
  "job_type": "survey",
  "timezone": "Europe/London",
  "schedule": {
    "start_at": "2026-06-14T08:00:00.000Z",
    "start_time": "2026-06-14T08:00:00.000Z"
  }
}
```

`job_type` is the Installio job type: `survey`, `install`, `firstFix`, `remedial`, `service`, `callOut`, or `other`.

`schedule.start_at` is the confirmed start. `schedule.start_time` is the confirmed clock time when one is set, otherwise `null`. Date-range jobs also include `schedule.end_at`. Fixed-duration jobs (`survey`, `service`, `callOut`) omit `end_at`.

### 5.4 `job.rescheduled`

```json
{
  "event_type": "job.rescheduled",
  "event_id": "uuid",
  "occurred_at": "2026-06-15T09:00:00.000Z",
  "job_id": "string-or-null",
  "project_id": "optional-string",
  "lead_id": "optional-string",
  "job_type": "install",
  "timezone": "Europe/London",
  "schedule": {
    "start_at": "2026-06-18T08:00:00.000Z",
    "end_at": "2026-06-19T16:00:00.000Z",
    "start_time": "2026-06-18T08:00:00.000Z"
  },
  "previous_schedule": {
    "start_at": "2026-06-16T08:00:00.000Z",
    "end_at": "2026-06-17T16:00:00.000Z",
    "start_time": "2026-06-16T08:00:00.000Z"
  }
}
```

`schedule` is the updated schedule. `previous_schedule` is the schedule the partner was last told about.

### 5.5 `job.unscheduled`

```json
{
  "event_type": "job.unscheduled",
  "event_id": "uuid",
  "occurred_at": "2026-06-15T11:00:00.000Z",
  "job_id": "string-or-null",
  "project_id": "optional-string",
  "lead_id": "optional-string",
  "job_type": "survey",
  "timezone": "Europe/London",
  "reason": "unscheduled",
  "schedule": {
    "start_at": "2026-06-14T08:00:00.000Z",
    "start_time": "2026-06-14T08:00:00.000Z"
  }
}
```

`reason` is `cancelled` when the job was cancelled, or `unscheduled` when the date was cleared. `schedule` is the withdrawn schedule.

### 5.6 `lead_created`

```json
{
  "event_type": "lead_created",
  "event_id": "uuid",
  "occurred_at": "2026-10-13T10:00:00.000Z",
  "lead_id": "abc123",
  "partner_id": "acme-ltd",
  "partner_reference": "partner-job-42",
  "lead_type": "heat",
  "status": "new",
  "sales_status": "new",
  "sales_phase": "new",
  "submission_channel": "partner_lead_api",
  "customer": {
    "first_name": "Jane",
    "last_name": "Smith",
    "email": "jane.smith@example.com",
    "phone": "07123456789"
  },
  "property": {
    "address": "123 High Street, London",
    "postcode": "SW1A 1AA"
  },
  "created_at": "2026-10-13T10:00:00.000Z",
  "project_id": "optional-string"
}
```

`partner_reference` is the partner job reference stored on the lead (`partnerJobReference`), or `null` when the lead has none. `project_id` is included only when the lead is already linked to a project.

`sales_status` and `sales_phase` are the Installio pipeline position at create time. They use the same values as `sales.status_changed`. Unmapped values are `null`.

Not included: ECS fields (`ecs`, external ids, correlation ids) and quote or price amounts.

Notes:

- All of these events are delivered to the same partner `webhookUrl` subscription(s).
- `old_status` / `new_status` on `sales.status_changed` mirror `old_sales_status` / `new_sales_status` for compatibility.
- Omit `eventTypes` to receive every event, including events added later. Subscriptions saved with an earlier default list also receive every event. Send `eventTypes` to choose a smaller set; an unknown event name returns `400`.
- Every delivery includes `X-Installio-Signature`. Verify it with the subscription `signingSecret` before trusting the body. See [webhook subscriptions](./partnerWebhookSubscriptions.md).
- Delivery is best effort to active partner webhook targets. Each event is sent once. A timeout or non-`2xx` response is logged and not retried, and it does not fail lead creation.
- Key handlers on `event_type`. Treat an event as a signal that something changed and read the current state from the API. An event can occasionally arrive twice with a different `event_id`, so compare `occurred_at` and the current state rather than relying on `event_id` alone.
- Reconcile on a schedule (for example hourly) with [GET `/leads`](./partnerGetLeads.md) and [GET `/jobs`](./partnerGetJobs.md) using `updated_after`, so a missed event is picked up.

---

## 6. Rate limiting

Rate limits are evaluated per partner (or overridden per API key when configured).

Limits:

- Hourly cap: `maxRequestsPerHour`
- Daily cap: `maxRequestsPerDay`

Behavior:

- Exceeded hourly limit -> `429` with `Rate limit exceeded (hour)`
- Exceeded daily limit -> `429` with `Rate limit exceeded (day)`
- If rate limiter storage is temporarily unavailable, request may continue with warning `rate_limiter_unavailable`

---

## 7. Error handling

Common response structure:

```json
{
  "success": false,
  "error": "Human-readable reason"
}
```

Typical status codes:

| HTTP  | Meaning                                |
| ----- | -------------------------------------- |
| `400` | Invalid JSON or invalid request fields |
| `401` | Missing/invalid/disabled API key       |
| `403` | Partner mismatch or disabled partner   |
| `404` | Partner or resource not found          |
| `405` | Method not allowed                     |
| `409` | Conflict (for example a repeat submit with the same `Idempotency-Key` while the first is still running, or the other outcome on a closed lead) |
| `429` | Rate limit exceeded                    |
| `500` | Internal server error                  |
| `502` | A service Installio depends on failed. Nothing was changed; retry with backoff |

Integration guidance:

- Treat non-2xx as failures and log full body for diagnostics.
- Implement exponential backoff + jitter for retryable calls.
- Include request correlation IDs in your own logs to trace integration issues.

---

## 8. Integration checklist

1. Obtain partner API key and target environment URL.
2. Integrate `partnerLeadSubmit` for lead submissions.
3. Use GET `/leads` to reconcile Installio `sales_status` / `sales_phase`, and GET `/jobs` to reconcile jobs. Webhooks are not retried, so run this on a schedule.
4. `POST /partnerWebhookSubscriptions` with your public HTTPS `webhookUrl`. Store the returned `signingSecret`.
5. Verify `X-Installio-Signature` on each delivery, then return `2xx` within 8 seconds. Payloads are `lead_created`, `job.created`, `job.status_changed`, `sales.status_changed`, `job.scheduled`, `job.rescheduled`, and `job.unscheduled`.
6. Add monitoring for `429` and `5xx` responses.
7. Validate behavior in dev before production rollout.

---

## 9. Support

For API keys, partner enablement, endpoint URLs, or rate limit updates, contact your Installio/Breengy platform administrator.
