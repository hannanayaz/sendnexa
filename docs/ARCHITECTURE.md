# Architecture Overview

This document provides a high-level architectural overview of **SendNexa**. It is intended for product transparency and technical context only and intentionally omits internal implementation details, database schemas, credentials, and security-sensitive configurations.

---

## High-Level System Diagram

```mermaid
flowchart TB
    User["Business Users (Web Browser)"]

    subgraph Vercel["Vercel Platform"]
        Frontend["Next.js Frontend<br/>(TypeScript & Tailwind CSS)"]
        Backend["Backend & API Layer<br/>(Server-Side Operations)"]
    end

    subgraph Data["Managed Data & Identity"]
        Supabase["Supabase<br/>(Database & Authentication)"]
    end

    subgraph Integrations["External Platforms"]
        Meta["Meta WhatsApp Cloud API<br/>(Messaging & Templates)"]
        Razorpay["Razorpay<br/>(Billing & Subscriptions)"]
    end

    User --> Frontend
    Frontend --> Backend
    Backend --> Supabase
    Backend --> Meta
    Backend --> Razorpay
```

---

## Architectural Layers

### 1. Frontend Application

The user interface is built with **Next.js**, **TypeScript**, and **Tailwind CSS**. It delivers the browser-based workspace where business users manage campaigns, contacts, audiences, message templates, scheduling, and subscription settings.

### 2. Backend & API Layer

Server-side application logic runs within the Next.js backend and API layer. This layer coordinates user actions, validates requests, interacts with the database and authentication provider, and communicates with external third-party platforms (Meta and Razorpay).

### 3. Database & Authentication (Supabase)

**Supabase** provides managed relational data storage and user authentication. Application records—such as campaign metadata, contacts, audiences, templates, and account states—are persisted in Supabase, while authentication handles user sign-in and session management.

> Internal table structures, SQL migrations, and access policies are proprietary and are not published in this showcase repository.

### 4. Meta WhatsApp Integration

Outbound messaging and template-based communications are powered by the official **Meta WhatsApp Cloud API**. Integrating through the official Business Platform enables structured campaign messaging and media-supported template delivery without relying on unofficial automation tools.

### 5. Billing & Subscriptions (Razorpay)

Subscription plans and payment workflows are integrated with **Razorpay**. This separates payment processing and billing lifecycle events from core messaging operations, allowing customers to manage their subscriptions cleanly through a dedicated payment provider.

### 6. Hosting & Deployment (Vercel)

The production web application is hosted on **Vercel**, providing managed deployment, global edge delivery for static assets, and seamless support for Next.js applications.

---

## Related Documentation

- [Product Overview & README](../README.md)
- [Features Overview](FEATURES.md)
- [Security & Responsible Disclosure](SECURITY.md)
