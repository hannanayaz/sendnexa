# SendNexa — Security Overview

Security and tenant isolation are core design principles in **SendNexa**. This document summarizes our public security posture at a high level.

---

## 1. Authentication & Tenant Isolation
- **Session-Protected Dashboard:** All workspace routes require authenticated Supabase sessions enforced at the server request boundary.
- **Row-Level Security (RLS):** Workspace data—including contacts, lists, segments, templates, campaigns, and billing records—is isolated per user workspace at the database layer.
- **Least-Privilege Service Access:** Elevated server-side operations are strictly limited to trusted backend handlers such as signed webhook processors and background campaign workers.

## 2. Credential & Token Protection
- **Encrypted Integration Tokens:** WhatsApp Business API access tokens are encrypted at rest using authenticated symmetric encryption (AES-256-GCM) before storage and are never exposed to the browser.
- **Server-Only Secrets:** Razorpay API secrets, webhook signing secrets, encryption keys, and database service credentials live exclusively in server-side environment variables.

## 3. Webhook Verification & Idempotency
- **Cryptographic Signature Checks:** Every incoming Meta WhatsApp webhook and Razorpay billing webhook is verified against its raw request body using **HMAC-SHA256** and timing-safe comparison before any payload is processed.
- **Replay & Duplicate Protection:** Webhook events are deduplicated atomically so network retries from Meta or Razorpay never double-process billing state or corrupt message delivery statuses.
- **Environment Isolation:** Payment processing enforces strict separation between Test Mode and Live Mode credentials and events.

## 4. Billing & Entitlement Integrity
- **Server-Side Enforcement:** Trial eligibility (one 5-day trial per account), contact allowance caps, and active subscription checks are enforced authoritatively on the server—never trusted from client UI state.
- **Non-Destructive Expiry:** Failed payments never activate a plan or remove an existing active plan, and expired workspaces transition to read-only mode without deleting customer data.

## Reporting a Security Issue
If you discover a potential security vulnerability in [https://sendnexa.vercel.app](https://sendnexa.vercel.app), please report it responsibly by contacting the SendNexa team via the support email listed on the live website's legal pages rather than opening a public issue.
