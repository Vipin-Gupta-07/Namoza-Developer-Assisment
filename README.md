# OrthoNow — Developer Assignment | Namoza

Developer assignment submission for **Namoza Healthcare Growth & Strategy** — Position 1 (Client Web + Martech).

**Client:** OrthoNow — A chain of 9 orthopaedic clinics across Bengaluru, Hyderabad, and Chennai.

---

## 📂 Repository Structure

```
├── README.md                              ← You are here
├── task-01-gtm-schema/
│   └── GTM_EVENT_SCHEMA.md                ← Complete GTM event schema + dataLayer JSON
├── task-02-landing-page/
│   ├── index.html                         ← Self-contained landing page (HTML + CSS + JS)
│   └── pagespeed-screenshot.png           ← PageSpeed Insights Mobile score
└── task-03-integration/
    └── INTEGRATION_DESIGN.md              ← Integration architecture writeup
```

---

## Task 01 — GTM Event Schema

📄 **[task-01-gtm-schema/GTM_EVENT_SCHEMA.md](task-01-gtm-schema/GTM_EVENT_SCHEMA.md)**

Complete event tracking schema for OrthoNow's website covering:

- **10 tracked events** — booking funnel (4 steps), call clicks, WhatsApp clicks, patient guide form + download, clinic page views, blog scroll depth
- **Structured table** with Event Name, Trigger Type, Key Parameters (3+ each), and GA4 report/audience mapping
- **3-step booking form funnel** — real JSON `dataLayer.push()` code for each step + GA4 Funnel Exploration setup guide
- **Google Ads conversion** — `booking_complete` recommended as the primary conversion with comparison table against alternatives

---

## Task 02 — Landing Page Build

📄 **[task-02-landing-page/index.html](task-02-landing-page/index.html)**

High-converting 'Book a Consultation' landing page. Open `index.html` directly in a browser — no server required.

### Key Features
- **Single self-contained file** — all HTML, CSS, and JS inline
- **Mobile-first design** — sticky bottom CTA, responsive grid, touch-optimised
- **2-field form** (Name + Phone) with validation (10-digit phone, non-empty name)
- **GTM `dataLayer.push`** fires on form submit with 4 parameters
- **Thank-you state** without page reload (DOM swap)
- **Trust elements** — 50,000+ patients, 15+ years experience, 9 clinics, 4.8★ Google rating
- **Zero external dependencies** — system fonts, CSS-only visuals, no images

### Verifying the dataLayer Push
1. Open `index.html` in Chrome
2. Open DevTools → Console
3. Fill in the form and submit
4. Type `window.dataLayer` in the console — you'll see the push event logged

### PageSpeed
Optimised for 90+ Mobile score. Screenshot: `task-02-landing-page/pagespeed-screenshot.png`

---

## Task 03 — Integration Design

📄 **[task-03-integration/INTEGRATION_DESIGN.md](task-03-integration/INTEGRATION_DESIGN.md)**

End-to-end integration architecture connecting the landing page to:
- **HubSpot CRM** — Contact creation/update via Contacts API v3 (with phone-based deduplication handling)
- **Karix WhatsApp Business API** — Automated confirmation message within 2 minutes
- **Google Ads** — Conversion tracking via GA4 linked conversion

Includes: architecture diagram, failure point analysis, WhatsApp SLA risk table, and monitoring setup.

---

## Loom Walkthrough

🎥 **[Loom Video Link]** *(to be added)*

- GTM schema decisions (2 min)
- Live demo — form submit firing `dataLayer.push` in browser console (3 min)
- Integration architecture walkthrough (3 min)

---

## Tech Stack

| Component | Technology |
|---|---|
| Landing Page | HTML5, CSS3, Vanilla JavaScript |
| Event Tracking | Google Tag Manager, GA4, dataLayer API |
| CRM | HubSpot (Contacts API v3) |
| WhatsApp | Karix WhatsApp Business API |
| Middleware | Cloudflare Workers |
| Ads | Google Ads conversion import via GA4 |

---

*Submitted by: Vipin Gupta
*Assignment for: Namoza Private Limited · namoza.com · namoza.ai











