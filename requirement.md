# EXE Connect — Software Requirements Specification (SRS)
**Document version:** 1.0 &nbsp;|&nbsp; **Prepared by:** Business Analysis &nbsp;|&nbsp; **Status:** Baseline for Design & Development

> Companion documents: `EXE_CONNECT_API_BLUEPRINT.md` (API contract), `EXE_CONNECT_UI_DESIGN_SYSTEM.md` (UI spec), Database Schema (DBML).

---

## 1. Purpose

This document defines the functional and non-functional requirements for **EXE Connect**, a multi-tenant SaaS platform that lets hospitality groups (hotel chains, individual properties) issue and manage **digital business cards** for their staff via NFC cards and QR codes, capture leads from guest interactions, and run branded seasonal campaigns — while EXE (the platform owner) sells, meters, and operates the product as a subscription business.

## 2. Scope

The system is composed of two requirement domains:
1. **Product Requirements** — the customer-facing features every tenant (hotel group) uses day to day.
2. **SaaS Platform Requirements** — the infrastructure required for EXE to sell, onboard, bill, meter, and operate the product as a multi-tenant SaaS.

### 2.1 System Architecture (four layers)
```
EXE CONNECT SaaS
├── SaaS Platform          (EXE staff only — tenants, billing, plans, platform ops)
├── Organization Portal    (Hotel org admin — staff, cards, branding, analytics, leads)
├── Employee Portal        (Hotel staff — own profile, own card, own leads)
└── Public Digital Card    (Guests — no login — NFC/QR landing page, lead capture)
```

### 2.2 Out of Scope (v1)
- Native mobile apps (mobile web only for the public card and employee portal).
- In-app live chat infrastructure build (v1 integrates a third-party widget; see REQ-SUP-02).
- Multi-currency billing (v1: single currency per deployment region).

---

## 3. Definitions & Actors

| Term | Definition |
|---|---|
| **Tenant** | A hotel group or property that has subscribed to EXE Connect (e.g., Cinnamon Hotels). |
| **Property** | A physical hotel location belonging to a tenant. |
| **Digital Business Card** | The public, shareable profile page tied to an employee's NFC card / QR code. |
| **Card Tap / Scan** | A guest interaction event — tapping the NFC card or scanning its QR code. |

| Role | Description |
|---|---|
| **Super Admin** | EXE staff. Full cross-tenant access: tenants, plans, billing, platform health. |
| **Organization Admin (org_admin)** | Hotel-side administrator. Full access within their own tenant. |
| **Employee** | Hotel staff member. Access limited to their own profile, card, and leads. |
| **Guest / Lead** | Unauthenticated public visitor interacting with a digital card or campaign page. |

---

## 4. Functional Requirements — Product

Each requirement is tagged with a stable ID for traceability into the API blueprint and test plans.

### 4.1 Digital Business Card Management (REQ-DBC)
| ID | Requirement |
|---|---|
| REQ-DBC-01 | The system shall allow an org_admin or employee to create and edit a digital business card (public profile). |
| REQ-DBC-02 | The system shall support pairing a card profile with a physical NFC card. |
| REQ-DBC-03 | The system shall generate a unique QR code that resolves to the same profile as the NFC tap. |
| REQ-DBC-04 | The system shall serve a public profile page requiring no login, viewable on any device. |
| REQ-DBC-05 | The system shall allow a visitor to save the profile as a contact (vCard/.vcf download). |
| REQ-DBC-06 | The public profile shall provide one-tap actions: Email, WhatsApp, Phone Call, Website. |
| REQ-DBC-07 | The public profile shall display configurable social media links. |
| REQ-DBC-08 | The public profile shall display a Google Maps location link for the property. |

### 4.2 Employee Management (REQ-EMP)
| ID | Requirement |
|---|---|
| REQ-EMP-01 | The system shall allow org_admin to create, edit, and delete employee records. |
| REQ-EMP-02 | The system shall support bulk employee import via CSV/XLSX, with a per-row error report. |
| REQ-EMP-03 | The system shall allow assignment of a department and a designation to each employee. |
| REQ-EMP-04 | The system shall allow profile photo upload for each employee. |
| REQ-EMP-05 | The system shall support an employee status (active/inactive) that affects card and profile visibility. |
| REQ-EMP-06 | The system shall allow transferring an employee between properties, preserving their card and history. |

### 4.3 Organization Management (REQ-ORG)
| ID | Requirement |
|---|---|
| REQ-ORG-01 | The system shall support a hotel-group hierarchy: Tenant → Property → Branch/Department. |
| REQ-ORG-02 | The system shall allow org_admin to manage multiple properties under one tenant. |
| REQ-ORG-03 | The system shall allow creation and management of departments and branches per property. |
| REQ-ORG-04 | The system shall allow assigning employees to a specific property, branch, and department. |
| REQ-ORG-05 | The system shall support property-level branding overrides (logo, cover image) distinct from tenant-level branding. |

### 4.4 NFC Card Management (REQ-NFC)
| ID | Requirement |
|---|---|
| REQ-NFC-01 | The system shall maintain a card inventory with card type (e.g., PVC, Metal, Wood) and stock status. |
| REQ-NFC-02 | The system shall support activating a card and assigning it to an employee. |
| REQ-NFC-03 | The system shall support replacing a card while preserving the original QR/short-link and history. |
| REQ-NFC-04 | The system shall allow marking a card as lost, which immediately disables its public redirect. |
| REQ-NFC-05 | The system shall allow manually disabling/enabling a card independent of loss status. |
| REQ-NFC-06 | The system shall retain a full audit history per card (created, assigned, disabled, lost, replaced). |
| REQ-NFC-07 | The system shall support a card printing queue status for cards pending physical production. |

### 4.5 Landing Page Builder (REQ-LPB)
| ID | Requirement |
|---|---|
| REQ-LPB-01 | The system shall allow uploading a company logo and cover image per campaign/tenant. |
| REQ-LPB-02 | The system shall allow configuring theme colors per landing page. |
| REQ-LPB-03 | The system shall support custom buttons with configurable label and destination URL. |
| REQ-LPB-04 | The system shall support a primary CTA button distinct from custom buttons. |
| REQ-LPB-05 | The system shall support dynamic, time-boxed seasonal campaign pages. |
| REQ-LPB-06 | The system shall provide a live preview of the landing page before publishing. |

### 4.6 Campaign Management (REQ-CMP)
| ID | Requirement |
|---|---|
| REQ-CMP-01 | The system shall allow creating a campaign scoped to a tenant and optionally a property. |
| REQ-CMP-02 | The system shall support scheduling a campaign with a start and end date/time. |
| REQ-CMP-03 | The system shall allow manually enabling/disabling a campaign regardless of schedule. |
| REQ-CMP-04 | The system shall track campaign analytics: views, CTA clicks, click-through rate, leads generated. |
| REQ-CMP-05 | The system shall allow routing an NFC card's tap target to an active campaign instead of the employee's profile. |

### 4.7 Lead Management (REQ-LEAD)
| ID | Requirement |
|---|---|
| REQ-LEAD-01 | The system shall provide a public lead capture form embeddable on card and campaign pages. |
| REQ-LEAD-02 | The system shall list captured leads with filters by status, employee, and campaign. |
| REQ-LEAD-03 | The system shall allow assigning a lead to an employee. |
| REQ-LEAD-04 | The system shall support a configurable follow-up status per lead (e.g., new, contacting, qualified, lost). |
| REQ-LEAD-05 | The system shall allow exporting leads (CSV/XLSX) for a selected date range. |
| REQ-LEAD-06 | The system shall support pushing a lead to a connected CRM. |
| REQ-LEAD-07 | The system shall capture free-text inquiry details submitted with a lead. |

### 4.8 Analytics (REQ-ANL)
| ID | Requirement |
|---|---|
| REQ-ANL-01 | The system shall track card taps, QR scans, and profile views as discrete event types. |
| REQ-ANL-02 | The system shall track leads captured as an analytics metric. |
| REQ-ANL-03 | The system shall provide employee, department, and property rankings by interaction volume. |
| REQ-ANL-04 | The system shall report campaign performance (views, CTR, leads). |
| REQ-ANL-05 | The system shall provide daily and monthly aggregate reports. |
| REQ-ANL-06 | The system shall support exporting analytics/reports as PDF and Excel. |

### 4.9 Notifications (REQ-NOT)
| ID | Requirement |
|---|---|
| REQ-NOT-01 | The system shall send email notifications for key events (card assigned, card disabled, invitation, payment). |
| REQ-NOT-02 | The system shall optionally support SMS notifications. |
| REQ-NOT-03 | The system shall support push notifications to registered devices. |
| REQ-NOT-04 | The system shall alert org_admin/super_admin on administrative events requiring attention. |
| REQ-NOT-05 | Users shall be able to configure notification preferences per channel and event type. |

### 4.10 Role Management (REQ-ROLE)
| ID | Requirement |
|---|---|
| REQ-ROLE-01 | The system shall support three roles: Super Admin, Organization Admin, Employee. |
| REQ-ROLE-02 | The system shall enforce role-based access control on every API and UI surface. |
| REQ-ROLE-03 | Org Admin shall be able to change an Employee's role within their own tenant only. |

### 4.11 Integrations (REQ-INT)
| ID | Requirement |
|---|---|
| REQ-INT-01 | The system shall support a CRM integration API for lead push. |
| REQ-INT-02 | The system shall support a Google Analytics integration for public page tracking. |
| REQ-INT-03 | The system shall support an email marketing integration for lead list sync. |
| REQ-INT-04 | The system shall support a PMS (Property Management System) integration. |
| REQ-INT-05 | The system shall support an Outlook integration. |
| REQ-INT-06 | Integrations shall be gated by the tenant's plan feature flags. |

### 4.12 Reports (REQ-RPT)
| ID | Requirement |
|---|---|
| REQ-RPT-01 | The system shall provide an Employee Report, Card Report, Lead Report, Campaign Report, Usage Report, and Property Report. |
| REQ-RPT-02 | Each report shall be filterable by date range and, where applicable, property. |
| REQ-RPT-03 | Each report shall be exportable as PDF and Excel. |

---

## 5. Functional Requirements — SaaS Platform

### 5.1 Tenant Management (REQ-TEN) — Most Important
| ID | Requirement |
|---|---|
| REQ-TEN-01 | The system shall represent every customer as an isolated Tenant. |
| REQ-TEN-02 | The system shall enforce tenant data isolation at the data-access layer for every query. |
| REQ-TEN-03 | The system shall allow Super Admin to create, configure, suspend, restore, and delete a tenant. |
| REQ-TEN-04 | A suspended tenant's users shall be blocked from all authenticated actions until restored. |
| REQ-TEN-05 | The system shall support per-tenant configuration and branding settings. |

### 5.2 Subscription Management (REQ-SUB)
| ID | Requirement |
|---|---|
| REQ-SUB-01 | The system shall support a free trial period on signup. |
| REQ-SUB-02 | The system shall support multiple paid plans (packages). |
| REQ-SUB-03 | The system shall auto-renew subscriptions unless canceled. |
| REQ-SUB-04 | The system shall handle subscription expiry by restricting access per plan rules. |
| REQ-SUB-05 | The system shall support upgrading and downgrading plans, with downgrade blocked if current usage exceeds the target plan's limits. |
| REQ-SUB-06 | The system shall support cancel and pause actions on a subscription. |
| REQ-SUB-07 | The system shall retain a full subscription state-change history. |

### 5.3 Billing (REQ-BIL)
| ID | Requirement |
|---|---|
| REQ-BIL-01 | The system shall support monthly and annual billing cycles. |
| REQ-BIL-02 | The system shall auto-generate an invoice per billing cycle. |
| REQ-BIL-03 | The system shall generate a downloadable payment receipt on successful payment. |
| REQ-BIL-04 | The system shall calculate applicable tax on each invoice. |
| REQ-BIL-05 | The system shall support coupon codes and discounts. |
| REQ-BIL-06 | The system shall support processing refunds against a completed payment. |

### 5.4 Payment Gateway (REQ-PAY)
| ID | Requirement |
|---|---|
| REQ-PAY-01 | The system shall integrate PayHere as the primary payment gateway. |
| REQ-PAY-02 | The system shall support auto-renewal charges against the stored payment method. |
| REQ-PAY-03 | The system shall handle failed payments with retry capability and status tracking. |

### 5.5 SaaS Authentication (REQ-AUTH)
| ID | Requirement |
|---|---|
| REQ-AUTH-01 | The system shall support organization self-registration. |
| REQ-AUTH-02 | The system shall require email verification before full access is granted. |
| REQ-AUTH-03 | The system shall provide login, forgot-password, and reset-password flows. |
| REQ-AUTH-04 | The system shall support Two-Factor Authentication (2FA). |
| REQ-AUTH-05 | The system shall support social login (e.g., Google). |
| REQ-AUTH-06 | The system shall support SSO for Enterprise-plan tenants. |

### 5.6 Organization Self-Onboarding (REQ-ONB)
| ID | Requirement |
|---|---|
| REQ-ONB-01 | The system shall guide a new organization through: Register → Verify Email → Choose Plan → Pay → Create Organization → Invite Employees → Ready. |
| REQ-ONB-02 | Each onboarding step shall be resumable if the user drops off. |

### 5.7 User Invitation (REQ-INV)
| ID | Requirement |
|---|---|
| REQ-INV-01 | The system shall allow inviting a user by email with a specified role. |
| REQ-INV-02 | The invited user shall accept the invitation to activate their account. |
| REQ-INV-03 | The system shall list pending invitations and allow revoking them. |

### 5.8 Package Management (REQ-PKG)
| ID | Requirement |
|---|---|
| REQ-PKG-01 | Super Admin shall be able to create and edit packages (e.g., Starter, Professional, Enterprise). |
| REQ-PKG-02 | Each package shall define limits for employees, cards, storage, analytics access, API access, and support level. |

### 5.9 Usage Limits (REQ-LIM)
| ID | Requirement |
|---|---|
| REQ-LIM-01 | The system shall meter usage against plan limits for: employees, NFC cards, leads, storage, API calls, properties, admin users. |
| REQ-LIM-02 | The system shall display current usage vs. limit (e.g., "95 / 100 Employees") in the UI. |
| REQ-LIM-03 | The system shall block actions that would exceed a plan limit and surface a clear upgrade prompt. |

### 5.10 Feature Flags (REQ-FLG)
| ID | Requirement |
|---|---|
| REQ-FLG-01 | The system shall enable/disable individual features per package (e.g., NFC, QR, API, CRM, SSO). |
| REQ-FLG-02 | The system shall enforce feature flags at both the API and UI layers. |

### 5.11 Tenant Branding (REQ-BRD)
| ID | Requirement |
|---|---|
| REQ-BRD-01 | Each tenant shall be able to customize logo, brand colors, and theme. |
| REQ-BRD-02 | Each tenant shall be able to customize their email template. |
| REQ-BRD-03 | Each tenant shall be able to customize their landing page appearance. |

### 5.12 Custom Domain (REQ-DOM)
| ID | Requirement |
|---|---|
| REQ-DOM-01 | The system shall support mapping a tenant to a custom domain/subdomain (e.g., `connect.hotelabc.com`). |
| REQ-DOM-02 | The system shall verify domain ownership before activation. |

### 5.13 SaaS Super Admin Portal (REQ-SAP)
| ID | Requirement |
|---|---|
| REQ-SAP-01 | Only EXE staff shall access the Super Admin portal. |
| REQ-SAP-02 | The portal shall provide modules: Tenants, Plans, Payments, Subscriptions, Revenue Dashboard, Support Tickets, System Logs, Audit Logs, Feature Flags, Platform Health, User Statistics. |

### 5.14 Support System (REQ-SUP)
| ID | Requirement |
|---|---|
| REQ-SUP-01 | The system shall provide ticket creation, listing, response, and closure. |
| REQ-SUP-02 | The system shall provide a live chat entry point. |
| REQ-SUP-03 | The system shall provide a searchable knowledge base and FAQs. |
| REQ-SUP-04 | The system shall provide a general contact-support channel. |

### 5.15 Audit Logs (REQ-AUD)
| ID | Requirement |
|---|---|
| REQ-AUD-01 | The system shall log: login, logout, profile updates, card assignment, card deletion, settings changes, and payment events. |
| REQ-AUD-02 | Audit logs shall be immutable (append-only, no edit/delete via API). |
| REQ-AUD-03 | Org Admin shall see audit logs scoped to their own tenant; Super Admin shall see platform-wide logs. |

### 5.16 API Management (REQ-API)
| ID | Requirement |
|---|---|
| REQ-API-01 | The system shall allow tenants (on eligible plans) to generate and revoke API keys. |
| REQ-API-02 | The system shall support OAuth for third-party integration authorization. |
| REQ-API-03 | The system shall enforce per-key rate limiting. |
| REQ-API-04 | The system shall log API request activity for troubleshooting and billing. |
| REQ-API-05 | The system shall publish API documentation for self-service integration. |

### 5.17 Monitoring (REQ-MON)
| ID | Requirement |
|---|---|
| REQ-MON-01 | The system shall provide uptime monitoring. |
| REQ-MON-02 | The system shall provide error tracking. |
| REQ-MON-03 | The system shall provide performance monitoring. |
| REQ-MON-04 | The system shall provide server and database health checks. |

### 5.18 Security (REQ-SEC)
| ID | Requirement |
|---|---|
| REQ-SEC-01 | All traffic shall be served over SSL/TLS. |
| REQ-SEC-02 | Sensitive data shall be encrypted at rest and in transit. |
| REQ-SEC-03 | The system shall use JWT-based authentication. |
| REQ-SEC-04 | The system shall enforce Role-Based Access Control (RBAC) on every protected resource. |
| REQ-SEC-05 | The system shall support Multi-Factor Authentication (MFA). |
| REQ-SEC-06 | The system shall enforce session timeout on inactivity. |
| REQ-SEC-07 | The system shall support IP restrictions for Enterprise tenants. |
| REQ-SEC-08 | The system shall maintain regular backups with a documented disaster recovery plan. |
| REQ-SEC-09 | The system shall comply with PDPA/GDPR data protection requirements. |

### 5.19 SaaS Analytics — Platform Owner View (REQ-SAN)
| ID | Requirement |
|---|---|
| REQ-SAN-01 | The system shall report Monthly Recurring Revenue (MRR) and Annual Recurring Revenue (ARR). |
| REQ-SAN-02 | The system shall report active tenant count and churn rate. |
| REQ-SAN-03 | The system shall report trial-to-paid conversion rate. |
| REQ-SAN-04 | The system shall report new signups and active users over time. |
| REQ-SAN-05 | The system shall report revenue broken down by plan. |
| REQ-SAN-06 | The system shall report top customers by revenue/usage. |

### 5.20 Licensing (REQ-LIC)
| ID | Requirement |
|---|---|
| REQ-LIC-01 | The system shall track license state per tenant: trial, active, expired, suspended. |
| REQ-LIC-02 | The system shall support license renewal. |

---

## 6. Non-Functional Requirements (REQ-NFR)

| ID | Category | Requirement |
|---|---|---|
| REQ-NFR-01 | Performance | Public card/campaign pages shall load in under 2 seconds on a standard 4G connection. |
| REQ-NFR-02 | Scalability | The platform shall support horizontal scaling to accommodate growth in tenant count without architecture change. |
| REQ-NFR-03 | Availability | The platform shall target 99.9% uptime for core services (auth, public card resolution, billing). |
| REQ-NFR-04 | Multi-tenancy | No tenant shall be able to access, infer, or affect another tenant's data under any condition. |
| REQ-NFR-05 | Data Residency | The system shall support region-specific data storage where required for compliance. |
| REQ-NFR-06 | Accessibility | Authenticated portals and the public card page shall meet WCAG 2.1 AA. |
| REQ-NFR-07 | Localization | The architecture shall not preclude future multi-language support (copy externalized from code). |
| REQ-NFR-08 | Auditability | Every state-changing action on billing, security, and card assignment shall be traceable to a user and timestamp. |
| REQ-NFR-09 | Observability | All services shall emit structured logs and metrics consumable by the platform monitoring stack (REQ-MON). |

---

## 7. Assumptions & Constraints
- PayHere is the sole payment gateway for v1; architecture should not hard-code gateway-specific logic into billing domain models (REQ-PAY, REQ-BIL).
- Single currency per deployment region at v1; multi-currency is a documented future enhancement, not built now.
- SMS notifications are optional/configurable per tenant and may incur a separate cost pass-through.
- Enterprise-only features (SSO, IP restriction, dedicated support) are gated by REQ-FLG and must not be reachable by lower-tier plans even via direct API call.

## 8. Traceability
Every `REQ-*` ID in this document has a corresponding endpoint group in `EXE_CONNECT_API_BLUEPRINT.md` and a corresponding screen in `EXE_CONNECT_UI_DESIGN_SYSTEM.md`. When implementing a feature, confirm all three documents agree before writing code; if a discrepancy is found, this SRS is the source of truth and the other two documents should be updated to match.

---

*End of Requirements Specification.*
