<div align="center">

<a href="https://sendnexa.vercel.app">
  <img src="./assets/sendnexa-banner.png" alt="SendNexa — Smarter WhatsApp Campaigns." width="100%" />
</a>

<br />

<h3>Smarter WhatsApp Campaigns.</h3>

<p>
  <strong>SendNexa</strong> is a production WhatsApp Business messaging and campaign management SaaS built on the official <strong>Meta WhatsApp Business Cloud API</strong>—designed for organizing opt-in contacts, managing Meta-approved templates, executing immediate or scheduled campaigns, and tracking real-time delivery performance.
</p>

<p>
  <a href="https://sendnexa.vercel.app">
    <img src="https://img.shields.io/badge/Live%20App-sendnexa.vercel.app-FEBD19?style=for-the-badge&logo=vercel&logoColor=06141B" alt="Live App" />
  </a>
  <img src="https://img.shields.io/badge/Status-Production%20Live-16A34A?style=for-the-badge" alt="Production Live" />
  <img src="https://img.shields.io/badge/Next.js-16.4-06141B?style=for-the-badge&logo=nextdotjs&logoColor=FFFFFF" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/WhatsApp-Cloud%20API-1D59BB?style=for-the-badge&logo=whatsapp&logoColor=FFFFFF" alt="WhatsApp Cloud API" />
  <img src="https://img.shields.io/badge/Billing-Razorpay-11212D?style=for-the-badge&logo=razorpay&logoColor=76B9FF" alt="Razorpay" />
</p>

<p>
  <a href="https://sendnexa.vercel.app"><strong>Visit Live Application</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="./docs/FEATURES.md">Features</a>
  &nbsp;&middot;&nbsp;
  <a href="./docs/ARCHITECTURE.md">Architecture</a>
  &nbsp;&middot;&nbsp;
  <a href="./docs/SECURITY.md">Security</a>
</p>

</div>

---

## Why SendNexa?

Running compliant WhatsApp marketing at scale is unnecessarily fragmented for most businesses: teams juggle messy spreadsheets, inconsistent phone number formats, manual Meta template submissions, and opaque third-party messaging markups.

**SendNexa** brings the full WhatsApp Business workflow into one focused workspace:
- **Direct Meta Cloud API connection:** Businesses connect their own WhatsApp Business Accounts (WABA) through official Meta Embedded Signup—no grey-market automation or unofficial APIs.
- **Transparent SaaS pricing:** SendNexa charges a flat workspace subscription fee; WhatsApp messaging charges are billed directly by Meta with zero markup from SendNexa.
- **Built for opt-in compliance & reliability:** Clean E.164 contact normalization, Meta-approved message templates, background campaign execution, and real-time webhook status tracking.

---

## Product Capabilities

Every module below is live in production at [sendnexa.vercel.app](https://sendnexa.vercel.app):

| Module | What It Does |
| :--- | :--- |
| **Overview** | Unified workspace command center showing live WhatsApp connection status, trial/plan status, contact usage, and quick campaign actions. |
| **Contacts** | Opt-in contact directory with CSV & Excel (`.xlsx`) bulk imports, automatic E.164 phone normalization, deduplication, custom contact lists, tags, and saved audience segments. |
| **WhatsApp API** | Official Meta Embedded Signup onboarding, encrypted credential management, phone number registration, webhook health verification, and test message sending. |
| **Message Templates** | Create, sync, and manage Meta-approved templates with rich media headers (image, video, PDF), interactive CTA/quick-reply buttons, and a live WhatsApp message preview. |
| **Campaigns** | End-to-end campaign builder supporting list/segment targeting, dynamic template variable mapping, media attachments, immediate or scheduled sends, real-time delivery status tracking, and automatic 30-day retention cleanup. |
| **Analytics** | Campaign delivery, read, and failure performance visibility powered by live WhatsApp webhook status updates. |
| **Billing & Entitlements** | 5-day free trial (500 contacts, no card required, no auto-charge) plus Razorpay-powered Starter, Growth, and Business plans with server-side entitlement enforcement and read-only data preservation on expiry. |
| **Settings & Notifications** | Workspace profile management, account settings, and in-app notifications for campaign and billing events. |

See [docs/FEATURES.md](./docs/FEATURES.md) for the complete module-by-module breakdown.

---

## Product Screenshots

A visual tour of the live **SendNexa** web application at [sendnexa.vercel.app](https://sendnexa.vercel.app):

### 1. Homepage

<p align="center">
  <img src="./assets/screenshots/homepage.png" alt="SendNexa Homepage" width="100%" />
  <br />
  <sub><em>Public landing page introducing SendNexa, official Meta Cloud API integration, and transparent pricing.</em></sub>
</p>

### 2. Dashboard Overview

<p align="center">
  <img src="./assets/screenshots/dashboard.png" alt="SendNexa Dashboard Overview" width="100%" />
  <br />
  <sub><em>Unified workspace overview with live WhatsApp connection status, plan/trial status, contact usage, and quick actions.</em></sub>
</p>

### Workspace Modules

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>3. Campaign Management</strong><br /><br />
      <img src="./assets/screenshots/campaigns.png" alt="SendNexa Campaign Management" width="100%" /><br />
      <sub><em>Create, schedule, and track WhatsApp campaigns with template variable mapping and delivery status updates.</em></sub>
    </td>
    <td width="50%" align="center" valign="top">
      <strong>4. Contact Management</strong><br /><br />
      <img src="./assets/screenshots/contacts.png" alt="SendNexa Contact Management" width="100%" /><br />
      <sub><em>Manage opt-in contacts with CSV/Excel imports, E.164 normalization, custom lists, tags, and segments.</em></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>5. WhatsApp Message Templates</strong><br /><br />
      <img src="./assets/screenshots/templates.png" alt="SendNexa WhatsApp Message Templates" width="100%" /><br />
      <sub><em>Create, sync, and preview Meta-approved message templates with media headers and interactive buttons.</em></sub>
    </td>
    <td width="50%" align="center" valign="top">
      <strong>6. Analytics</strong><br /><br />
      <img src="./assets/screenshots/analytics.png" alt="SendNexa Analytics" width="100%" /><br />
      <sub><em>Monitor campaign delivery, read, and failure performance powered by real-time WhatsApp webhook updates.</em></sub>
    </td>
  </tr>
</table>

### 7. Billing & Subscription

<p align="center">
  <img src="./assets/screenshots/billing.png" alt="SendNexa Billing & Subscription" width="90%" />
  <br />
  <sub><em>View trial and plan entitlements, manage subscriptions via Razorpay, and compare transparent pricing tiers.</em></sub>
</p>

---

## Subscription Plans

SendNexa offers a **5-day free trial** (up to **500 contacts**, no payment card required, no automatic charges on expiry) followed by three transparent plans:

| Plan | Monthly | Yearly | Contact Allowance |
| :--- | :---: | :---: | :--- |
| **Starter** | ₹499 / mo | ₹4,790 / yr | Up to 2,500 contacts |
| **Growth** *(Most Popular)* | ₹999 / mo | ₹9,590 / yr | Up to 20,000 contacts |
| **Business** | ₹1,499 / mo | ₹14,390 / yr | Unlimited contacts |

> **Note on Meta messaging charges:** WhatsApp messaging charges are determined and billed directly by Meta. SendNexa does not collect or include Meta's WhatsApp messaging charges in its subscription fees.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js `16.4` (App Router), React `19.3`, TypeScript, Tailwind CSS `4`, Framer Motion, Lucide React (`Plus Jakarta Sans` & `Inter`) |
| **Backend & Auth** | Next.js Server Actions & Route Handlers, Supabase Auth, PostgreSQL with Row-Level Security (RLS) |
| **Messaging** | Official Meta WhatsApp Business Cloud API (Embedded Signup, Templates, Media Upload & Webhooks) |
| **Payments** | Razorpay Checkout & HMAC-SHA256 verified Webhooks |
| **Data Utilities** | SheetJS (`xlsx`) for Excel/CSV imports, `libphonenumber-js` for international E.164 normalization |
| **Deployment** | Vercel |

---

## High-Level Architecture

```mermaid
flowchart LR
    User["Business User\n(Web Dashboard)"] --> NextApp["SendNexa Web App\n(Next.js 16 on Vercel)"]
    NextApp --> Supabase["Supabase\n(Auth + PostgreSQL RLS)"]
    NextApp --> MetaAPI["Meta WhatsApp\nBusiness Cloud API"]
    MetaAPI -- "Signed Delivery &\nTemplate Webhooks" --> NextApp
    NextApp --> Razorpay["Razorpay\nCheckout & Subscriptions"]
    Razorpay -- "Signed Billing\nWebhooks" --> NextApp
```

For a deeper high-level walkthrough of how requests, background campaign dispatch, and webhooks fit together, see [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) and [docs/SECURITY.md](./docs/SECURITY.md).

---

## Product Status

- **Production Live:** Deployed and accessible at [https://sendnexa.vercel.app](https://sendnexa.vercel.app).
- **Meta WhatsApp Integration:** Live Embedded Signup, template lifecycle sync, campaign delivery, and webhook status tracking.
- **Billing & Webhooks:** Razorpay Checkout, server-side signature verification, idempotent webhook processing, and 5-day trial / subscription entitlement enforcement are live in production.

---

## Brand Identity

<p align="left">
  <img src="./assets/sendnexa-logo.png" alt="SendNexa Official Logo" width="64" align="left" style="margin-right: 16px;" />
  <strong>SendNexa — WhatsApp Suite</strong><br />
  Dark-first Material 3 Expressive-inspired interface built on Deep Midnight (<code>#06141B</code>), Elevated Slate (<code>#11212D</code>), Brand Blue (<code>#1D59BB</code> / <code>#76B9FF</code>), and Gold CTA accents (<code>#FEBD19</code> / <code>#FEF3B3</code>).
</p>

<br clear="left" />

---

## Documentation

- [**Features Guide**](./docs/FEATURES.md) — Detailed overview of all eight live dashboard modules and billing tiers.
- [**System Architecture**](./docs/ARCHITECTURE.md) — High-level platform architecture and integration flows.
- [**Security Overview**](./docs/SECURITY.md) — Authentication, encryption, webhook verification, and tenant isolation principles.

---

## Licensing & Source Availability

This repository is the **official public showcase** for **SendNexa**. The production application source code is proprietary and maintained in a private repository.

**Copyright &copy; 2026 Abdul Hannan Ayaz. All Rights Reserved.**
No part of the SendNexa brand, design system, or proprietary application may be copied, redistributed, or used to build competing commercial services without prior written permission.

---

<div align="center">
  Built by <strong>Abdul Hannan Ayaz</strong> &nbsp;&middot;&nbsp; <a href="https://sendnexa.vercel.app">https://sendnexa.vercel.app</a>
</div>
