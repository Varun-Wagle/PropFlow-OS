# <img src="assets/propflow-os-icon.svg" alt="PropFlow OS" width="32" align="absmiddle" /> PropFlow OS — Real Estate Automation Platform

**PropFlow OS** is a multi-tenant, role-based **Real Estate Automation & Conversion Platform** built by **[Nuvora.One](https://nuvora.one)**.

It unifies lead capture, durable automated follow-up sequences, explainable AI property matching, conflict-free property visit scheduling, and live executive BI analytics with strict multi-tenant data isolation.

> **Live Demo**: [propflow.nuvora.one](https://propflow.nuvora.one) • **Built by**: [Nuvora.One](https://nuvora.one)

---

## Live Platform Video Walkthrough

Watch the full authenticated walkthrough (Split-Screen Sign-In → Platform Super Admin → Owner Dashboard → Lead CRM → Follow-Up Automation → AI Property Matching → Visit Scheduler → Executive BI → Licensed Modules → Scoped RBAC → Audit Logs):

- **[Watch / Download `PropFlow_OS_Live_Demo.mp4`](demo/PropFlow_OS_Live_Demo.mp4)** *(1440×900 H.264, 30 fps, 49s, 3.29 MB)*

---

## System Architecture & Workflow Overview

```mermaid
flowchart LR
    A[Website / Referral / Ad Lead Intake] --> B[Module 1: Lead Management & CRM]
    B --> C[Module 2: Durable Follow-Up Sequences]
    B --> D[Module 3: AI Property Matching Engine]
    D --> E[Module 4: Conflict-Free Visit Scheduler]
    B & C & D & E --> F[Module 5: Executive BI & Owner Dashboard]
    A -.-> G[Multi-Tenant RBAC, Audit Trail & Row-Level Security]
```

### Core Platform Capabilities

1. **Multi-Tenant Core, RBAC & Audit Logging**
   - Organization-level data isolation enforced with **PostgreSQL Row-Level Security (RLS)** and scoped permissions (`organization`, `department`, `team`, `assigned`, `own`).
   - Built-in Role & Permission Matrix (`Platform Super Admin`, `Organization Owner`, `Organization Admin`, `Read-Only Auditor`, plus custom brokerage roles) and an append-only security audit trail.

2. **Lead Management & CRM (`lead_management`)**
   - Centralized lead capture with priority classification (`Urgent`, `High`, `Medium`, `Low`), budget/location criteria, duplicate detection, stage transitions, and team assignment.

3. **Sales Follow-Up & Conversion Automation (`follow_up_automation`)**
   - Multi-step automated sequences with local timezone scheduling, auto-enrollment on lead creation or stage change, durable execution retries, and automatic terminal-stage stop rules.

4. **AI Property Matching & Inventory (`property_matching`)**
   - Filters agency inventory against hard buyer constraints (budget, bedrooms, listing mode, location), scores candidate listings with explainable confidence rankings (100-point weighted breakdown), and supports optional AI-grounded summaries.

5. **Property Visit & Appointment Management (`visit_management`)**
   - Schedules property showings, calls, and meetings with atomic overlap checks on both staff and listings (preventing double-booked visits via PostgreSQL exclusion constraints).

6. **Business Intelligence & Owner Dashboard (`business_intelligence`)**
   - Live organization-timezone metrics across active pipeline stages, lead sources, match runs, and appointment conversion bottlenecks.

---

## System Screenshots & Dashboard Walkthrough

### Workspace Sign-In & Multi-Tenant Provisioning

| Redesigned Split-Screen Sign-In | Platform Super Admin Console |
| :---: | :---: |
| ![Workspace Login](screenshots/01_login.png) | ![Platform Super Admin](screenshots/11_platform_admin.png) |

---

### Owner Command Center & Lead Management CRM

| Organization Owner Dashboard | Lead Management & CRM Pipeline |
| :---: | :---: |
| ![Owner Dashboard](screenshots/02_owner_dashboard.png) | ![Lead Management CRM](screenshots/03_lead_management.png) |

---

### Sales Follow-Up Automation & AI Property Matching

| Durable Follow-Up Sequences | AI Property Matching Recommendations |
| :---: | :---: |
| ![Follow-Up Automation](screenshots/04_follow_up_automation.png) | ![AI Property Matching](screenshots/05_property_matching.png) |

---

### Property Visit Scheduler & Executive BI Analytics

| Conflict-Free Visit Scheduler | Business Intelligence & Bottlenecks |
| :---: | :---: |
| ![Visit Management](screenshots/06_visit_management.png) | ![Business Intelligence Dashboard](screenshots/07_business_intelligence.png) |

---

### Governance, Module Licensing, RBAC & Audit Logs

| Licensed Modules Registry | Roles & Scoped Permissions |
| :---: | :---: |
| ![Modules Registry](screenshots/08_modules_registry.png) | ![Roles and RBAC](screenshots/09_roles_rbac.png) |

| Security Audit Trail |
| :---: |
| ![Audit Logs](screenshots/10_audit_logs.png) |

---

## Latest Updates — December 2026

- **PropFlow OS Brand Identity & Iconography**: Rebranded the dashboard shell, metadata, and auth flows from `PropCore Platform` to **PropFlow OS** with a new geometric architectural SVG logo mark and favicon.
- **Redesigned Split-Screen Login Experience**: Balanced **50/50** desktop layout pairing twilight architectural real estate photography with streamlined sign-in UX, password visibility toggle, and multi-tenant security highlights (`5 Systems`, `Tenant RLS`, `RBAC`).
- **Unified `nuvora.one` Attribution Footer**: Added a crisp single-line branded footer (`PropFlow OS · Real Estate Automation Platform · © 2026` · `Built by nuvora.one`) across authentication pages and the dashboard shell.
- **Consistent Auth Flow Branding**: Updated password recovery, password reset, organization selection, and invitation acceptance pages to match the PropFlow OS design language.
- **Refreshed Screenshots & Video Walkthrough**: Re-captured all 11 product screenshots at `1440×900` with live showcase data and added [`PropFlow_OS_Live_Demo.mp4`](demo/PropFlow_OS_Live_Demo.mp4).

---

## Interested in Deploying PropFlow OS?

Visit **[nuvora.one](https://nuvora.one)** or email **[info@nuvora.one](mailto:info@nuvora.one)** to explore PropFlow OS for your real estate brokerage or agency.
