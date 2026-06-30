# OrthoNow — GTM Event Schema

> **Client:** OrthoNow (9 orthopaedic clinics · Bengaluru · Hyderabad · Chennai)  
> **Version:** 1.0  
> **Last Updated:** 2026-06-30  
> **Author:** Namoza Developer Assignment

---

## Table of Contents

1. [Complete GTM Event Schema](#1-complete-gtm-event-schema)
2. [3-Step Booking Form Funnel Tracking](#2-3-step-booking-form-funnel-tracking)
3. [Google Ads Conversion Action Recommendation](#3-google-ads-conversion-action-recommendation)

---

## 1. Complete GTM Event Schema

### 1.1 Appointment Booking Funnel

| # | Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
|---|-----------|-------------|----------------|----------------------|
| 1 | `booking_step_1_start` | Custom Event (DOM Ready / Form Interaction) | `clinic_name` (string — selected clinic, e.g. "Koramangala"), `specialty` (string — e.g. "Sports Medicine"), `step_number` (int — `1`) | **Funnel Exploration** (booking funnel entry) · Audience: _Users Who Started Booking_ |
| 2 | `booking_step_2_details` | Custom Event (Form Interaction — Step 2 render) | `clinic_name` (string), `patient_name_provided` (boolean), `preferred_date` (string — ISO 8601, e.g. "2026-07-05"), `phone_provided` (boolean), `step_number` (int — `2`) | **Funnel Exploration** (step-2 progression) · Audience: _Users Who Reached Step 2 But Did Not Book_ |
| 3 | `booking_step_3_confirm` | Custom Event (Form Interaction — Step 3 render) | `clinic_name` (string), `specialty` (string), `preferred_date` (string), `step_number` (int — `3`) | **Funnel Exploration** (step-3 confirmation view) |
| 4 | `booking_complete` | Custom Event (Form Submission Success) | `clinic_name` (string), `specialty` (string), `preferred_date` (string), `booking_id` (string — server-generated, e.g. "ON-BLR-20260705-0042"), `city` (string — "Bengaluru" / "Hyderabad" / "Chennai") | **Conversions report** · **Key Event** · Audience: _Converted Patients_ · Google Ads import target |

### 1.2 Call Now Button

| # | Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
|---|-----------|-------------|----------------|----------------------|
| 5 | `call_now_click` | Click — Link Click (`tel:` URL match) | `link_url` (string — full `tel:` URI), `page_location` (string — homepage / clinic page / landing page), `clinic_name` (string — contextual, e.g. "Jubilee Hills" or "Homepage General") | **Events report** (engagement) · **Audience:** _High-Intent Callers_ (users who clicked call ≥ 1 time in 7 days) |

### 1.3 WhatsApp Chat Widget

| # | Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
|---|-----------|-------------|----------------|----------------------|
| 6 | `whatsapp_chat_click` | Click — CSS Selector / Click URL match (wa.me / api.whatsapp.com) | `page_location` (string), `widget_position` (string — "floating_fab" / "header_cta" / "footer_cta"), `clinic_name` (string — contextual) | **Events report** · Audience: _WhatsApp Engaged Users_ |

### 1.4 Download Patient Guide

| # | Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
|---|-----------|-------------|----------------|----------------------|
| 7 | `patient_guide_form_submit` | Custom Event (Form Submission — lead gate form) | `guide_title` (string — e.g. "Knee Replacement Recovery Guide"), `patient_name_provided` (boolean), `phone_provided` (boolean), `page_location` (string) | **Events report** (lead gen) · Audience: _Guide Leads — Nurture List_ |
| 8 | `patient_guide_download` | Custom Event (File Download / Click URL `.pdf` match) | `guide_title` (string), `file_name` (string — e.g. "orthonow-knee-guide-v2.pdf"), `file_url` (string), `page_location` (string) | **Events report** · Can be paired with `patient_guide_form_submit` in Path Exploration |

### 1.5 Clinic Location Page Views

| # | Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
|---|-----------|-------------|----------------|----------------------|
| 9 | `clinic_page_view` | Custom Event (Page View — URL pattern match `/clinics/*`) | `clinic_name` (string — e.g. "Indiranagar"), `city` (string), `page_path` (string — e.g. "/clinics/bengaluru/indiranagar") | **Pages and Screens report** (filtered by clinic) · Audience: _Clinic Interest — {City}_ (one per city) |

### 1.6 Blog Scroll Depth

| # | Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
|---|-----------|-------------|----------------|----------------------|
| 10 | `blog_scroll_milestone` | Scroll Depth Trigger (vertical — 25 / 50 / 75 / 100 %) | `scroll_depth_threshold` (int — 25, 50, 75, or 100), `article_title` (string), `article_category` (string — e.g. "Knee Care", "Sports Injury"), `page_path` (string) | **Events report** (content engagement) · Audience: _Engaged Readers_ (scroll ≥ 75 % on ≥ 2 articles in 30 days) |

### Event Schema — Quick Reference (All 10 Events)

| # | Event Name | Category |
|---|-----------|----------|
| 1 | `booking_step_1_start` | Booking Funnel |
| 2 | `booking_step_2_details` | Booking Funnel |
| 3 | `booking_step_3_confirm` | Booking Funnel |
| 4 | `booking_complete` | Booking Funnel (Key Event) |
| 5 | `call_now_click` | Engagement — CTA |
| 6 | `whatsapp_chat_click` | Engagement — CTA |
| 7 | `patient_guide_form_submit` | Lead Generation |
| 8 | `patient_guide_download` | Lead Generation |
| 9 | `clinic_page_view` | Content / Navigation |
| 10 | `blog_scroll_milestone` | Content Engagement |

---

## 2. 3-Step Booking Form Funnel Tracking

### 2.1 GTM Trigger Configuration

| Step | GTM Trigger Name | Trigger Type | Fires When |
|------|-----------------|-------------|------------|
| **Step 1** | `trg_booking_step1` | Custom Event | The `booking_step_1_start` custom event is pushed to the dataLayer — fires when the user selects a **clinic** and **specialty** and clicks "Next" (or when the Step 1 panel becomes active). |
| **Step 2** | `trg_booking_step2` | Custom Event | The `booking_step_2_details` custom event is pushed to the dataLayer — fires when the Step 2 panel renders (user has provided name, phone, and preferred date fields are visible / partially filled). |
| **Step 3** | `trg_booking_step3` | Custom Event | The `booking_step_3_confirm` custom event is pushed to the dataLayer — fires when the Step 3 confirmation summary panel renders and the user can review & confirm. |
| **Complete** | `trg_booking_complete` | Custom Event | The `booking_complete` custom event is pushed to the dataLayer — fires **after** a successful server response confirming the appointment was created. |

> **GTM Setup Notes:**
> - In GTM → **Triggers**, create four triggers of type **Custom Event**.
> - Set the **Event name** field to match each `event` value exactly (e.g., `booking_step_1_start`).
> - For each trigger, create a corresponding **GA4 Event Tag** that maps the dataLayer variables to GA4 event parameters.

---

### 2.2 dataLayer.push() Code — Step 1

Fires when the user completes Step 1 (selects clinic + specialty and advances):

```javascript
// ── Step 1: Clinic & Specialty Selected ──
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  "event": "booking_step_1_start",
  "booking_funnel": {
    "step_number": 1,
    "step_name": "Select Clinic & Specialty",
    "clinic_name": "Koramangala",
    "city": "Bengaluru",
    "specialty": "Sports Medicine"
  }
});
```

---

### 2.3 dataLayer.push() Code — Step 2

Fires when the user completes Step 2 (enters personal details and advances):

```javascript
// ── Step 2: Patient Details Entered ──
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  "event": "booking_step_2_details",
  "booking_funnel": {
    "step_number": 2,
    "step_name": "Enter Patient Details",
    "clinic_name": "Koramangala",
    "city": "Bengaluru",
    "specialty": "Sports Medicine",
    "patient_name_provided": true,
    "phone_provided": true,
    "preferred_date": "2026-07-05"
  }
});
```

---

### 2.4 dataLayer.push() Code — Step 3

Fires when the Step 3 confirmation summary is displayed:

```javascript
// ── Step 3: Booking Confirmation Review ──
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  "event": "booking_step_3_confirm",
  "booking_funnel": {
    "step_number": 3,
    "step_name": "Review & Confirm",
    "clinic_name": "Koramangala",
    "city": "Bengaluru",
    "specialty": "Sports Medicine",
    "preferred_date": "2026-07-05"
  }
});
```

---

### 2.5 dataLayer.push() Code — Booking Complete

Fires after the server successfully processes and confirms the appointment:

```javascript
// ── Booking Complete: Server Confirmed ──
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  "event": "booking_complete",
  "booking_funnel": {
    "step_number": 4,
    "step_name": "Booking Confirmed",
    "clinic_name": "Koramangala",
    "city": "Bengaluru",
    "specialty": "Sports Medicine",
    "preferred_date": "2026-07-05",
    "booking_id": "ON-BLR-20260705-0042"
  }
});
```

---

### 2.6 Surfacing Step-Level Drop-Off in GA4 Funnel Exploration

Follow these steps to build a funnel report in GA4 that shows exactly where users abandon the booking flow:

#### Step-by-Step Instructions

1. **Open GA4** → Navigate to **Explore** (left sidebar) → Click **"Funnel Exploration"** template.

2. **Name the report** — e.g., _"Booking Form 3-Step Funnel"_.

3. **Configure the Steps:**
   - Click **"Steps"** in the **Tab Settings** panel on the right.
   - Add steps in this exact order:

   | Step | Event to Select | Display Name |
   |------|----------------|--------------|
   | 1 | `booking_step_1_start` | Select Clinic & Specialty |
   | 2 | `booking_step_2_details` | Enter Patient Details |
   | 3 | `booking_step_3_confirm` | Review & Confirm |
   | 4 | `booking_complete` | Booking Confirmed |

   - For each step: click **"Add new condition"** → choose **"Event"** → select the event name from the list.

4. **Make the funnel "Closed"** (toggle **"Make open funnel"** to OFF) — this ensures only users who entered at Step 1 are tracked, giving you accurate sequential drop-off rates.

5. **Add a Breakdown** _(optional but recommended)_:
   - In the **Breakdown** section, add the dimension `clinic_name` or `city`.
   - This lets you compare funnel performance **per clinic** or **per city**.

6. **Set the Date Range** — Choose a meaningful window (e.g., last 30 days).

7. **Read the Report:**
   - GA4 will display a horizontal bar chart showing **completion rate** and **abandonment rate** at each step.
   - Hover over bars to see:
     - **Completion rate** — % of users who moved from Step N to Step N+1.
     - **Abandonment rate** — % of users who dropped off at Step N.
   - The **bottom table** shows absolute user counts per step.

8. **Identify Drop-Off Points:**
   - The largest percentage drop between any two consecutive steps is your **primary optimization target**.
   - Common patterns:
     - **High drop-off at Step 2** → Form is too long or phone number field is causing friction.
     - **High drop-off at Step 3** → Users are abandoning at the final review — consider adding trust signals or simplifying the confirmation screen.

9. **Save & Share** — Click **"Save"** in the top right. Share with stakeholders via the **"Share exploration"** button.

> **Pro Tip:** Create a **GA4 Audience** called _"Booking Abandoners — Step 2"_ targeting users who triggered `booking_step_2_details` but did NOT trigger `booking_complete` within 7 days. Use this audience for Google Ads remarketing.

---

## 3. Google Ads Conversion Action Recommendation

### Recommended Conversion Action: `booking_complete`

**Import the `booking_complete` event from GA4 into Google Ads as the primary conversion action.**

---

### Why `booking_complete` Over Other Events

| Criteria | `booking_complete` | Other Candidates |
|----------|-------------------|-----------------|
| **Revenue proximity** | Directly represents a confirmed appointment — the closest measurable action to actual clinic revenue. | `call_now_click` and `whatsapp_chat_click` are high-intent but do not confirm that a visit will occur. `patient_guide_form_submit` is a top-of-funnel lead, not a conversion. |
| **Signal quality for Smart Bidding** | High-quality signal — Google's Smart Bidding algorithms (tCPA, tROAS, Maximize Conversions) perform best when optimizing toward actions that strongly correlate with business outcomes. A confirmed booking is unambiguous. | Micro-conversions like `booking_step_1_start` or `blog_scroll_milestone` are too far from revenue and will dilute bidding signals. |
| **Volume vs. value balance** | Booking volume across 9 clinics should generate sufficient weekly conversion volume (Google recommends ≥ 30 conversions / month per campaign) for algorithmic learning. | `call_now_click` may have higher volume but includes non-converting curiosity clicks, adding noise. |
| **Attribution clarity** | 1:1 mapping — one event = one confirmed appointment. No ambiguity. | `call_now_click` requires call tracking integration + duration thresholds to filter quality calls — adds complexity and potential data loss. |
| **Cross-channel consistency** | Works identically across Search, Display, and Performance Max campaigns. | WhatsApp clicks leave Google's ecosystem, making downstream tracking unreliable. |

### Implementation Steps

1. In **GA4** → Admin → **Key Events** → Mark `booking_complete` as a **Key Event** (formerly "Conversion").
2. In **Google Ads** → Tools → **Conversions** → **"+ New conversion action"** → Select **"Import" → "Google Analytics 4"**.
3. Select the `booking_complete` key event → Set **counting** to **"One"** (one conversion per user session, to avoid duplicate bookings inflating numbers).
4. Set the **conversion window** to **30 days** (click-through) and **1 day** (view-through).
5. Assign a **conversion value** — if average appointment revenue is known (e.g., ₹1,500 consultation fee), enter it as the static value. Otherwise, use **"Don't use a value"** initially and add dynamic values later.

> **Secondary Conversions (observe, don't optimize):** Import `call_now_click` and `patient_guide_form_submit` as **secondary conversion actions** (set to "Observation" mode in Google Ads). This gives you reporting visibility without distorting Smart Bidding.

---

_Document prepared for OrthoNow · Namoza Developer Assignment · For review by co-founders._
