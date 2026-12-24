<p align="center">
  <img src="assets/sendnexa-banner.svg" alt="SendNexa — Smarter WhatsApp Campaigns." width="100%" />
</p>

<h3 align="center">A production-launched WhatsApp Marketing SaaS built on the Meta WhatsApp Cloud API.</h3>

<p align="center">
  <a href="https://sendnexa.vercel.app"><strong>Visit Live Website &rarr;</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="docs/FEATURES.md">Explore Features</a>
  &nbsp;&middot;&nbsp;
  <a href="docs/ARCHITECTURE.md">Architecture Overview</a>
  &nbsp;&middot;&nbsp;
  <a href="docs/SECURITY.md">Security</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Production%20Launched-F5B700?style=flat-square&logoColor=081426&labelColor=0D213D" alt="Status: Production Launched" />
  <img src="https://img.shields.io/badge/Category-WhatsApp%20Marketing%20SaaS-E2E8F0?style=flat-square&labelColor=0D213D" alt="Category: WhatsApp Marketing SaaS" />
  <img src="https://img.shields.io/badge/Platform-Meta%20WhatsApp%20Cloud%20API-E2E8F0?style=flat-square&labelColor=0D213D" alt="Platform: Meta WhatsApp Cloud API" />
  <img src="https://img.shields.io/badge/License-Proprietary%20(All%20Rights%20Reserved)-E2E8F0?style=flat-square&labelColor=0D213D" alt="License: Proprietary" />
</p>

---

> **Note:** This repository is the **official public showcase and documentation repository** for SendNexa. It does **not** contain the proprietary production application source code, API routes, database schemas, or environment configuration.

---

## Overview

**SendNexa** is a web-based WhatsApp Marketing SaaS platform designed to help businesses plan, manage, and deliver structured WhatsApp marketing campaigns through the official Meta WhatsApp Business Platform.

- **Live Website:** [https://sendnexa.vercel.app](https://sendnexa.vercel.app)
- **Repository:** [https://github.com/hannanayaz/sendnexa](https://github.com/hannanayaz/sendnexa)
- **Status:** Production launched
- **License:** Proprietary — All Rights Reserved

---

## The Problem SendNexa Solves

Running business outreach on WhatsApp often breaks down when teams rely on manual messaging, scattered contact lists, or uncoordinated workflows. Managing approved message templates, attaching media assets, scheduling campaigns, and keeping subscription access organized requires a dedicated operational layer.

SendNexa brings those core workflows into one focused web application—combining campaign creation, audience management, template handling, scheduling, and billing management on top of the official Meta WhatsApp Cloud API.

---

## Core Capabilities

| Capability | Description |
| --- | --- |
| **WhatsApp Campaign Management** | Create, organize, and oversee outbound WhatsApp marketing campaigns from a unified dashboard. |
| **Contact & Audience Management** | Maintain structured contact records and organize audiences for targeted campaign delivery. |
| **WhatsApp Template Management** | Manage WhatsApp message templates aligned with Meta WhatsApp Business Platform requirements. |
| **Media-Supported Template Messages** | Support template messages that include media components alongside message text. |
| **Campaign Scheduling & Management** | Schedule campaigns ahead of time and manage campaign lifecycle from a central workspace. |
| **Billing & Subscription Management** | Integrated subscription and billing workflows powered by Razorpay. |
| **Meta WhatsApp Business Platform Integration** | Built directly on the official Meta WhatsApp Cloud API for compliant business messaging. |

For a detailed breakdown of verified capabilities, see [docs/FEATURES.md](docs/FEATURES.md).

---

## Technology Stack

SendNexa is built with a modern, cloud-native web stack:

| Layer | Technology |
| --- | --- |
| **Frontend Framework** | [Next.js](https://nextjs.org/) |
| **Language** | [TypeScript](https://www.typescriptlang.org/) |
| **Styling** | [Tailwind CSS](https://tailwindcss.com/) |
| **Database & Authentication** | [Supabase](https://supabase.com/) |
| **Messaging Platform** | [Meta WhatsApp Cloud API](https://developers.facebook.com/docs/whatsapp/cloud-api) |
| **Billing & Subscriptions** | [Razorpay](https://razorpay.com/) |
| **Hosting & Deployment** | [Vercel](https://vercel.com/) |

---

## High-Level Architecture

At a high level, SendNexa separates the web experience, application API layer, managed data/auth services, external messaging platform, and billing provider:

```mermaid
flowchart LR
    User["Business User"] --> Web["Next.js Web App<br/>(Hosted on Vercel)"]
    Web --> API["Application API Layer"]
    API --> Supabase["Supabase<br/>(Database & Authentication)"]
    API --> Meta["Meta WhatsApp<br/>Cloud API"]
    API --> Razorpay["Razorpay<br/>(Billing & Subscriptions)"]
```

For a broader overview of each layer and its responsibilities, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## Screenshots

Genuine product screenshots will be added to this section as they are prepared for public release.

| View | Preview |
| --- | --- |
| **Dashboard & Overview** | _Placeholder — genuine screenshot to be supplied (`assets/screenshots/dashboard.png`)_ |
| **Campaign Builder** | _Placeholder — genuine screenshot to be supplied (`assets/screenshots/campaigns.png`)_ |
| **Contacts & Audiences** | _Placeholder — genuine screenshot to be supplied (`assets/screenshots/contacts.png`)_ |
| **Templates & Media** | _Placeholder — genuine screenshot to be supplied (`assets/screenshots/templates.png`)_ |
| **Billing & Subscriptions** | _Placeholder — genuine screenshot to be supplied (`assets/screenshots/billing.png`)_ |

---

## Getting Started

This repository is a **public product showcase**, not the deployable source code repository. There are no packages to install or local servers to run here.

To explore SendNexa:

1. **Visit the live product:** [https://sendnexa.vercel.app](https://sendnexa.vercel.app)
2. **Read the product documentation:**
   - [Features Overview](docs/FEATURES.md)
   - [High-Level Architecture](docs/ARCHITECTURE.md)
   - [Security & Responsible Disclosure](docs/SECURITY.md)

---

## Project Status

SendNexa is **production launched** and publicly accessible at [https://sendnexa.vercel.app](https://sendnexa.vercel.app).

---

## Creator

Designed and developed by **Abdul Hannan Ayaz**.

- **GitHub:** [https://github.com/hannanayaz](https://github.com/hannanayaz)
- **Live Product:** [https://sendnexa.vercel.app](https://sendnexa.vercel.app)

---

## Feedback & Contributions

Because this repository does not host the proprietary application source code, pull requests for product code cannot be accepted here.

However, product feedback, feature suggestions, and documentation improvements are welcome:

- Open an issue in this repository: [GitHub Issues](https://github.com/hannanayaz/sendnexa/issues)
- For security-related reports, please review [docs/SECURITY.md](docs/SECURITY.md) first rather than posting sensitive details publicly.

---

## Suggested GitHub Topics

`sendnexa` `whatsapp-marketing` `whatsapp-cloud-api` `meta-whatsapp` `saas` `nextjs` `typescript` `tailwindcss` `supabase` `razorpay` `vercel`

---

## License

Copyright &copy; 2026 Abdul Hannan Ayaz. All rights reserved.

This showcase repository and the SendNexa product are proprietary. See [LICENSE](LICENSE) for details.
