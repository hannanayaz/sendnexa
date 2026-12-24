# Security Policy

Security is taken seriously across the **SendNexa** platform and this public showcase repository.

This document outlines general responsible security practices and how to report a potential vulnerability. It intentionally does not disclose internal security mechanisms, infrastructure configurations, or proprietary controls.

---

## Responsible Security Practices

- **Official Platform Integrations:** Messaging is built on the official **Meta WhatsApp Cloud API**, and subscription billing is handled through **Razorpay** rather than processing payment card details directly.
- **Managed Infrastructure:** Authentication and data persistence rely on **Supabase**, while web application hosting is managed on **Vercel**.
- **Public Showcase Separation:** This public GitHub repository contains only product documentation and presentation materials. Production source code, credentials, environment files, database schemas, and internal operational notes are strictly excluded.
- **Secret Hygiene:** No API keys, access tokens, webhook secrets, passwords, or customer information are stored in this repository.

---

## Reporting a Vulnerability

If you believe you have discovered a security vulnerability affecting **SendNexa** (`https://sendnexa.vercel.app`), please report it responsibly and **do not** disclose details in a public GitHub issue.

**Security Contact:** _[Verified security contact email to be added by the project owner]_

Until a dedicated security email address is published above, please avoid posting exploit details, credentials, or personal data publicly. You may open a non-sensitive inquiry via [GitHub Issues](https://github.com/hannanayaz/sendnexa/issues) requesting a private channel to share a security report.

### Helpful Details to Include in a Private Report

- A clear description of the issue and potential impact.
- The affected URL or high-level product area.
- Steps required to reproduce the behavior (without accessing other users' data).
- Any relevant screenshots or proof-of-concept details, redacted of sensitive data.

### Responsible Disclosure Guidelines

- Do not access, modify, or exfiltrate data that does not belong to you.
- Do not disrupt service availability or perform destructive testing against production systems.
- Allow reasonable time for the issue to be investigated and addressed before any public discussion.

---

## Supported Scope

- Public product website: `https://sendnexa.vercel.app`
- This showcase repository: `https://github.com/hannanayaz/sendnexa`
