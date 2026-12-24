# SendNexa — Product Features

All capabilities documented below reflect the live production release at [https://sendnexa.vercel.app](https://sendnexa.vercel.app).

---

## 1. Overview Dashboard
- Centralized workspace summary with WhatsApp Business connection health, active trial or subscription status, contact allowance usage, and quick navigation into campaigns and templates.

## 2. Contacts & Audience Management
- **Manual & Bulk Import:** Add individual opted-in contacts or import CSV and Excel (`.xlsx`) spreadsheets using SheetJS.
- **International Phone Normalization:** Automatic E.164 phone parsing and validation via `libphonenumber-js`, with deduplication across imports.
- **Audience Organization:** Organize contacts into custom **Contact Lists**, apply tags, inspect individual contact details in a slide-over drawer, and build reusable **Saved Segments** for targeted outreach.

## 3. Official Meta WhatsApp Cloud API Onboarding
- **Meta Embedded Signup:** Connect your own WhatsApp Business Account (WABA) and business phone number directly from the dashboard.
- **Connection Management:** Phone number registration, encrypted token storage, webhook subscription health checks, and built-in test messaging to verify setup before launching campaigns.

## 4. Message Templates & Live Preview
- **Template Lifecycle:** Create and submit WhatsApp templates to Meta, sync approval status automatically, and manage approved templates inside SendNexa.
- **Rich Media & Interactive Buttons:** Support for text, image, video, and PDF headers alongside an interactive button builder (Call-to-Action and Quick Reply buttons).
- **Real-Time WhatsApp Preview:** Live visual preview of how the template renders on a customer's WhatsApp screen before submission or dispatch.

## 5. Campaigns & Automated Lifecycle
- **Campaign Builder:** Select an approved template, map dynamic variables, attach media headers, and target specific contact lists or saved segments.
- **Immediate & Scheduled Dispatch:** Launch campaigns immediately or schedule them for future delivery via a background dispatch worker.
- **Delivery Tracking:** Per-campaign detail view tracking sent, delivered, read, and failed message states updated in real time from WhatsApp webhooks.
- **Automatic Retention Cleanup:** Automated 30-day campaign retention cleanup keeps workspaces lean and fast.

## 6. Analytics & In-App Notifications
- **Campaign Performance:** Real delivery, read, and failure metrics across WhatsApp campaigns.
- **Notification Center:** In-app alerts for campaign progress, delivery failures, and billing/payment outcomes.

## 7. Billing, Free Trial & Server-Side Entitlements
- **5-Day Free Trial:** Full workspace access for 5 days with a 500-contact allowance, no payment card required, and no automatic charges when the trial ends.
- **Subscription Tiers (via Razorpay):**
  - **Starter:** ₹499/month or ₹4,790/year — up to 2,500 contacts.
  - **Growth:** ₹999/month or ₹9,590/year — up to 20,000 contacts.
  - **Business:** ₹1,499/month or ₹14,390/year — unlimited contacts.
- **Graceful Read-Only Expiry:** When a trial or paid billing period ends without renewal, write and send actions (contact creation/import, template management, campaign creation/launch/scheduling, and WhatsApp sending) are paused server-side while existing contacts, templates, campaigns, and settings remain safely viewable until the workspace subscribes or renews.
- **Meta Billing Separation:** SendNexa subscription fees cover only the SendNexa SaaS platform; Meta bills WhatsApp conversation/messaging charges directly.

## 8. Workspace Settings
- Manage workspace profile details, account preferences, and legal/compliance references in a dark-first, mobile-responsive interface.
