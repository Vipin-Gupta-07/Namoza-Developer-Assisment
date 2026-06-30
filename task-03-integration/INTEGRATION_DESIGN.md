# OrthoNow — Consultation Form Integration Design

## Architecture Overview

```
Patient submits form (client-side)
├─► [Client] GTM dataLayer.push('consultation_form_submitted')
│       └─► GA4 event → Google Ads Conversion Import
│
└─► [Server] POST /api/lead → Cloudflare Worker (serverless middleware)
        │
        ├─► HubSpot Contacts Search API v3
        │       GET /crm/v3/objects/contacts/search
        │       (search by phone to deduplicate)
        │       ├─ Found  → PATCH  /crm/v3/objects/contacts/:id
        │       └─ Not found → POST /crm/v3/objects/contacts
        │
        └─► Karix WhatsApp Business API  (parallel, non-blocking)
                POST /v2.0/messages/whatsapp
                (pre-approved HSM template: appointment confirmation)
```

---

## 1. End-to-End Architecture

The form POST hits a **Cloudflare Worker** — a sub-50ms cold-start serverless function sitting at the edge. I chose direct API calls over Zapier/Make for three reasons: the 2-minute WhatsApp SLA leaves no room for queue-based polling delays, per-task pricing becomes expensive at scale across 9 clinics, and we need fine-grained control over the phone dedup logic described below.

**HubSpot phone deduplication trap:** HubSpot deduplicates contacts on *email* by default. Since this is an Indian healthcare lead-gen form collecting only Name + Phone (no email), naively calling the Create Contact endpoint will spawn duplicate records every time a returning patient submits. The Worker therefore first calls the **HubSpot Contacts Search API v3**, filtering on the `phone` property. If a match exists, it PATCHes that contact; otherwise it POSTs a new one. Both paths set `lifecyclestage = lead`, `hs_lead_status = New Enquiry`, and a custom property `utm_source = Google Ads - Consultation Landing Page`.

The **Google Ads conversion** fires entirely client-side — a `dataLayer.push({ event: 'consultation_form_submitted' })` triggers a GA4 event tag in GTM, which flows into Google Ads via the GA4–Google Ads conversion import link. No server involvement keeps this independent of backend failures.

The **Karix WhatsApp call** is dispatched in parallel with the HubSpot call from the same Worker using `Promise.all`, sending a pre-approved HSM template (e.g., "Hi {{name}}, your consultation request for {{clinic}} has been received…").

---

## 2. Single Biggest Failure Point

**The HubSpot Search-then-Create/Update sequence.** It's two serial API calls on every submission, and HubSpot's Search API is eventually consistent (~1 s lag). Under burst traffic (e.g., a high-CTR ad set), a patient could submit twice within that consistency window and still create duplicates.

**Fallback:** The Worker writes every raw submission to a **Cloudflare KV** store keyed by phone number with a 60-second TTL. Before hitting HubSpot Search, it checks KV — if the phone exists, it skips creation and goes straight to update. This acts as an idempotency layer that absorbs rapid resubmissions. Additionally, a nightly scheduled Worker runs a dedup sweep via HubSpot's `Search` endpoint, merging any contacts sharing a phone number that slipped through.

---

## 3. WhatsApp 2-Minute SLA — Risks & Monitoring

| Risk | Mitigation |
|---|---|
| Karix API downtime / 5xx | Automatic retry with exponential backoff (3 attempts, max 30 s total). Dead-letter to KV; a cron trigger retries every 60 s. |
| HSM template not approved for new clinic names | Pre-approve templates for all 9 clinics at onboarding; alert on `template_rejected` callback. |
| Cloudflare Worker timeout (>30 s cumulative) | Karix call is non-blocking (`waitUntil`); form response returns immediately. |

**Monitoring:** Every Karix API response is logged with a timestamp to a **Cloudflare Logpush → BigQuery** pipeline. A simple SQL scheduled query flags any submission where `whatsapp_sent_at - form_submitted_at > 120s` and pushes an alert to a Slack channel via webhook. This gives the ops team a live SLA compliance dashboard without additional tooling.
