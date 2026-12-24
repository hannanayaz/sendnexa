# SendNexa — High-Level Architecture

This document outlines the high-level architecture of **SendNexa** without exposing private database schemas, credentials, or internal operational identifiers.

---

## System Overview

```mermaid
flowchart TB
    subgraph Client["Client Layer"]
        Browser["Next.js App Router UI\n(React 19, Tailwind CSS 4, Framer Motion)"]
    end

    subgraph App["Application Layer (Vercel)"]
        ServerActions["Next.js Server Actions\n(Auth, Contacts, Templates, Campaigns, Billing)"]
        WebhookRoutes["Signed Webhook Endpoints\n(WhatsApp Cloud API & Razorpay)"]
        WorkerRoutes["Background Campaign\nScheduler & Dispatch Worker"]
    end

    subgraph Data["Data & Auth Layer"]
        Supabase["Supabase\n(Authentication + PostgreSQL with RLS)"]
    end

    subgraph External["External Integrations"]
        Meta["Meta WhatsApp Business Cloud API"]
        Razorpay["Razorpay Payment Gateway"]
    end

    Browser --> ServerActions
    ServerActions --> Supabase
    ServerActions --> Meta
    ServerActions --> Razorpay
    WorkerRoutes --> Supabase
    WorkerRoutes --> Meta
    Meta -- "HMAC-SHA256 Signed Events" --> WebhookRoutes
    Razorpay -- "HMAC-SHA256 Signed Events" --> WebhookRoutes
    WebhookRoutes --> Supabase
```

---

## Core Architectural Pillars

### 1. Full-Stack Next.js App Router Application
- Built on **Next.js 16.4** and **React 19.3** with strict TypeScript.
- Authenticated dashboard mutations run through server-side Next.js Server Actions, while external callbacks (Meta webhooks, Razorpay webhooks, and background campaign workers) run on isolated Route Handlers.

### 2. Multi-Tenant Data & Authentication (Supabase)
- **Supabase Auth** manages user sessions and route protection via server-side session middleware.
- **PostgreSQL with Row-Level Security (RLS)** enforces strict per-workspace data isolation across contacts, lists, segments, templates, campaigns, notifications, and subscriptions.

### 3. Official Meta WhatsApp Cloud API Integration
- Workspaces connect their own WhatsApp Business Accounts using Meta Embedded Signup.
- Outbound campaign delivery uses a lease-based background worker model so scheduled and high-volume sends execute reliably without blocking the user interface.
- Inbound WhatsApp webhooks process message delivery/read/failure updates and template status changes idempotently with monotonic state progression.

### 4. Razorpay Billing & Entitlement Engine
- Subscription checkout creates server-signed Razorpay orders, verifies Checkout callbacks server-side, and reconciles asynchronous payment events (`payment.authorized`, `payment.captured`, `order.paid`, `payment.failed`) through an idempotent webhook handler.
- A centralized server-side entitlement resolver evaluates trial windows, active paid periods, and contact limits on every protected mutation—ensuring failed payments never disrupt an active subscription and expired workspaces transition cleanly to read-only access.
