# EXE Connect — Database Design Document
**Version:** 1.0 &nbsp;|&nbsp; **Engine target:** PostgreSQL 15+ &nbsp;|&nbsp; **Source:** `dbdiagram.io` DBML blueprint

> Companion documents: `requirement.md` (REQ-* traceability), `EXE_CONNECT_API_BLUEPRINT.md` (endpoints), `EXE_CONNECT_UI_DESIGN_SYSTEM.md` (screens).

---

## 1. Design Conventions

- **Primary keys:** `varchar` (ULID/UUID/short-slug) for all tenant-facing and business entities, except pure event/log tables (`nfc_card_history`, `audit_logs`, `analytics_events`) which use `bigint, increment` for high-volume append-only writes.
- **Multi-tenancy model:** shared database, shared schema, **row-level isolation** via a mandatory `tenant_id` column on every tenant-scoped table. `users.tenant_id` is nullable only for platform `super_admin` accounts. Every query at the application layer must inject `tenant_id` from the authenticated JWT — never from client input (see REQ-NFR-04, REQ-TEN-02).
- **Timestamps:** every table carries `created_at`; mutable entities also carry `updated_at`. All timestamps stored in UTC.
- **Soft vs hard delete:** `tenants`, `employees`, `nfc_card_assignments` are soft-deleted via a `status` enum, never row-deleted, to preserve audit/history integrity. Log/event tables are immutable and never updated or deleted via the application.
- **JSON columns:** `jsonb` used for flexible, non-relational config (branding, theme colors, feature flags, social links) where the shape varies by tenant/plan and does not need to be queried relationally.
- **Enums:** represented as `varchar` with an application-level enum constraint (documented per table below) rather than native Postgres `ENUM` types, to allow adding new states (e.g., a new subscription status) without a schema migration.

---

## 2. Entity Relationship Overview

```
tenants ──1:1── tenant_branding
tenants ──1:N── subscriptions ──N:1── packages
subscriptions ──1:N── invoices ──1:N── payments
tenants ──1:N── properties ──1:N── branches
properties ──1:N── departments
tenants ──1:N── designations
tenants ──1:N── users ──1:N── user_invitations
users ──1:1── employees ──N:1── properties
employees ──N:1── departments
employees ──N:1── designations
employees ──1:1── public_profiles
employees ──1:N── nfc_card_assignments ──N:1── nfc_card_inventory
nfc_card_assignments ──1:N── nfc_card_history
nfc_card_assignments ──1:1── card_routing_rules ──N:1── campaigns (optional override)
tenants ──1:N── campaigns ──1:1── campaign_landing_pages
tenants ──1:N── leads ──N:1── employees (optional) / campaigns (optional)
tenants ──1:N── api_management
tenants ──1:N── audit_logs ──N:1── users
tenants ──1:N── analytics_events ──N:1── properties / departments / employees / campaigns (all optional)
```

**Tenant is the root of isolation.** Every table except `packages` (global, platform-owned) and the log tables' nullable platform-wide rows traces back to `tenants.id`.

---

## 3. Table Reference

### 3.1 `tenants`
Root entity — one row per customer (hotel group).

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | varchar | PK | UUID or short slug |
| `name` | varchar | NOT NULL | e.g. "Cinnamon Hotels" |
| `status` | varchar | NOT NULL, default `active` | enum: `active`, `suspended`, `deleted` |
| `custom_domain` | varchar | UNIQUE, nullable | e.g. `connect.hotelabc.com` |
| `created_at` | timestamp | default `now()` | |
| `updated_at` | timestamp | | |

**Indexes:** unique on `custom_domain`; index on `status` (Super Admin tenant list filters).
**Maps to:** REQ-TEN-*, API §3.

### 3.2 `tenant_branding`
1:1 extension of `tenants` for visual identity.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `tenant_id` | varchar | PK, FK → `tenants.id` | |
| `logo_url` | varchar | | |
| `cover_image_url` | varchar | | |
| `brand_colors` | jsonb | | `{ primary, secondary }` |
| `email_template_json` | jsonb | | |
| `updated_at` | timestamp | | |

**Maps to:** REQ-BRD-*, API §3.8.

### 3.3 `packages`
Platform-owned plan catalog. Not tenant-scoped.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | integer | PK, increment | |
| `name` | varchar | UNIQUE, NOT NULL | Starter / Professional / Enterprise |
| `max_employees` | integer | NOT NULL | |
| `max_cards` | integer | NOT NULL | |
| `max_leads` | integer | NOT NULL | |
| `max_properties` | integer | NOT NULL | |
| `max_storage_mb` | integer | NOT NULL | |
| `max_api_calls_per_month` | integer | NOT NULL | |
| `price_monthly` | numeric(10,2) | NOT NULL | |
| `price_yearly` | numeric(10,2) | NOT NULL | |
| `feature_flags` | jsonb | NOT NULL | `{ sso, crm_api, custom_domain, ... }` |
| `created_at` | timestamp | default `now()` | |

**Maps to:** REQ-PKG-*, REQ-FLG-*, REQ-LIM-*, API §4.1–4.2.

### 3.4 `subscriptions`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | varchar | PK | |
| `tenant_id` | varchar | FK → `tenants.id`, NOT NULL | |
| `package_id` | integer | FK → `packages.id`, NOT NULL | |
| `billing_cycle` | varchar | NOT NULL | enum: `monthly`, `annual` |
| `status` | varchar | NOT NULL | enum: `trial`, `active`, `past_due`, `expired`, `suspended` |
| `start_date` | timestamp | NOT NULL | |
| `current_period_end` | timestamp | NOT NULL | |
| `canceled_at` | timestamp | nullable | |
| `created_at` | timestamp | default `now()` | |

**Indexes:** composite on `(tenant_id, status)` for active-subscription lookups.
**Maps to:** REQ-SUB-*, API §4.3–4.7.

### 3.5 `invoices`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | varchar | PK | |
| `tenant_id` | varchar | FK → `tenants.id`, NOT NULL | |
| `subscription_id` | varchar | FK → `subscriptions.id`, NOT NULL | |
| `amount` | numeric(10,2) | NOT NULL | |
| `tax` | numeric(10,2) | default 0.00 | |
| `discount` | numeric(10,2) | default 0.00 | |
| `coupon_code` | varchar | nullable | |
| `status` | varchar | NOT NULL | enum: `paid`, `unpaid`, `refunded` |
| `payment_receipt_url` | varchar | nullable | |
| `created_at` | timestamp | default `now()` | |

**Maps to:** REQ-BIL-*, API §4.8–4.9.

### 3.6 `payments`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | varchar | PK | transaction reference |
| `invoice_id` | varchar | FK → `invoices.id`, NOT NULL | |
| `gateway` | varchar | default `PayHere` | |
| `gateway_reference` | varchar | nullable | PayHere ref id |
| `amount` | numeric(10,2) | NOT NULL | |
| `status` | varchar | NOT NULL | enum: `success`, `failed`, `reversed` |
| `error_log` | text | nullable | |
| `created_at` | timestamp | default `now()` | |

**Maps to:** REQ-PAY-*, API §4.11–4.14.

### 3.7 `properties`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | varchar | PK | |
| `tenant_id` | varchar | FK → `tenants.id`, NOT NULL | |
| `name` | varchar | NOT NULL | e.g. "Cinnamon Grand Colombo" |
| `location` | varchar | | |
| `created_at` | timestamp | default `now()` | |

**Maps to:** REQ-ORG-*, API §6.1.

### 3.8 `branches`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | varchar | PK | |
| `property_id` | varchar | FK → `properties.id`, NOT NULL | |
| `name` | varchar | NOT NULL | |
| `created_at` | timestamp | default `now()` | |

### 3.9 `departments`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | varchar | PK | |
| `property_id` | varchar | FK → `properties.id`, NOT NULL | |
| `name` | varchar | NOT NULL | e.g. "Front Office" |
| `created_at` | timestamp | default `now()` | |

### 3.10 `designations`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | varchar | PK | |
| `tenant_id` | varchar | FK → `tenants.id`, NOT NULL | tenant-wide, not per-property |
| `title` | varchar | NOT NULL | e.g. "General Manager" |
| `created_at` | timestamp | default `now()` | |

### 3.11 `users`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | varchar | PK | |
| `tenant_id` | varchar | FK → `tenants.id`, nullable | null = platform super_admin |
| `email` | varchar | UNIQUE, NOT NULL | |
| `password_hash` | varchar | NOT NULL | bcrypt/argon2 |
| `role` | varchar | NOT NULL | enum: `super_admin`, `org_admin`, `employee` |
| `is_email_verified` | boolean | default false | |
| `two_factor_enabled` | boolean | default false | |
| `two_factor_secret` | varchar | nullable, encrypted at rest | |
| `status` | varchar | default `active` | enum: `active`, `suspended` |
| `created_at` | timestamp | default `now()` | |

**Indexes:** unique on `email`; index on `(tenant_id, role)`.
**Maps to:** REQ-AUTH-*, REQ-ROLE-*, REQ-SEC-*, API §2, §14.

### 3.12 `user_invitations`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | varchar | PK | |
| `tenant_id` | varchar | FK → `tenants.id`, NOT NULL | |
| `email` | varchar | NOT NULL | |
| `role` | varchar | NOT NULL | |
| `token` | varchar | UNIQUE, NOT NULL | |
| `status` | varchar | default `pending` | enum: `pending`, `accepted`, `revoked` |
| `expires_at` | timestamp | NOT NULL | |
| `created_at` | timestamp | default `now()` | |

**Maps to:** REQ-INV-*, API §5.

### 3.13 `employees`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | varchar | PK | |
| `user_id` | varchar | FK → `users.id`, 1:1, nullable | nullable until invitation accepted |
| `tenant_id` | varchar | FK → `tenants.id`, NOT NULL | |
| `property_id` | varchar | FK → `properties.id`, NOT NULL | |
| `department_id` | varchar | FK → `departments.id`, nullable | |
| `designation_id` | varchar | FK → `designations.id`, nullable | |
| `first_name` | varchar | NOT NULL | |
| `last_name` | varchar | NOT NULL | |
| `profile_photo_url` | varchar | nullable | |
| `status` | varchar | default `active` | enum: `active`, `inactive` |
| `created_at` | timestamp | default `now()` | |

**Indexes:** composite `(tenant_id, property_id, status)` for the org employee list screen.
**Maps to:** REQ-EMP-*, API §7.

### 3.14 `public_profiles`
1:1 extension of `employees` — the digital business card content.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | varchar | PK | matches `employee_id` or a distinct routing slug |
| `employee_id` | varchar | FK → `employees.id`, 1:1, NOT NULL | |
| `tenant_id` | varchar | FK → `tenants.id`, NOT NULL | denormalized for fast tenant-scoped public lookups |
| `theme_colors` | jsonb | | |
| `bio` | text | | |
| `phone_call_number` | varchar | | |
| `whatsapp_number` | varchar | | |
| `email_button_address` | varchar | | |
| `website_url` | varchar | | |
| `google_maps_url` | varchar | | |
| `social_media_links` | jsonb | | `{ linkedin, twitter, instagram, ... }` |
| `vcard_download_url` | varchar | | |
| `created_at` | timestamp | default `now()` | |

**Maps to:** REQ-DBC-*, API §8.1–8.3.

### 3.15 `nfc_card_inventory`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | varchar | PK | hardware serial/SKU |
| `card_type` | varchar | NOT NULL | enum: `Wood`, `Matte Black`, `Metal`, `PVC` |
| `status` | varchar | NOT NULL | enum: `in_stock`, `printed`, `defective`, `active` |
| `printing_queue_status` | varchar | nullable | enum: `pending`, `processing`, `printed`, null |
| `created_at` | timestamp | default `now()` | |

**Note:** platform-owned stock (Super Admin provisions), not tenant-scoped directly — ownership transfers implicitly via `nfc_card_assignments`.
**Maps to:** REQ-NFC-01, REQ-NFC-07, API §9.1–9.2.

### 3.16 `nfc_card_assignments`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | varchar | PK | |
| `card_id` | varchar | FK → `nfc_card_inventory.id`, UNIQUE, NOT NULL | one active assignment per physical card |
| `tenant_id` | varchar | FK → `tenants.id`, NOT NULL | |
| `employee_id` | varchar | FK → `employees.id`, NOT NULL | |
| `qr_code_short_url` | varchar | UNIQUE, NOT NULL | stable across replacements (REQ-NFC-03) |
| `status` | varchar | NOT NULL | enum: `active`, `disabled`, `lost`, `replaced` |
| `assigned_at` | timestamp | default `now()` | |
| `updated_at` | timestamp | | |

**Indexes:** unique on `qr_code_short_url` (public tap/scan resolution path — hottest read on the platform, should be cached/CDN-fronted).
**Maps to:** REQ-NFC-02–06, API §9.3–9.9.

### 3.17 `nfc_card_history`
Append-only event log per card.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | bigint | PK, increment | |
| `card_id` | varchar | FK → `nfc_card_inventory.id`, NOT NULL | |
| `event` | varchar | NOT NULL | enum: `created`, `assigned`, `disabled`, `reported_lost`, `replaced` |
| `description` | text | nullable | |
| `triggered_by_user_id` | varchar | FK → `users.id`, nullable | |
| `created_at` | timestamp | default `now()` | |

**Maps to:** REQ-NFC-06, API §9.5.

### 3.18 `campaigns`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | varchar | PK | |
| `tenant_id` | varchar | FK → `tenants.id`, NOT NULL | |
| `property_id` | varchar | FK → `properties.id`, nullable | optional scoping |
| `title` | varchar | NOT NULL | |
| `is_active` | boolean | default true | |
| `start_date` | timestamp | nullable | |
| `end_date` | timestamp | nullable | |
| `created_at` | timestamp | default `now()` | |

**Maps to:** REQ-CMP-*, API §10.1–10.3.

### 3.19 `campaign_landing_pages`
1:1 extension of `campaigns`.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | varchar | PK | |
| `campaign_id` | varchar | FK → `campaigns.id`, 1:1, NOT NULL | |
| `tenant_id` | varchar | FK → `tenants.id`, NOT NULL | |
| `company_logo_url` | varchar | | |
| `cover_image_url` | varchar | | |
| `theme_colors` | jsonb | | |
| `custom_buttons` | jsonb | | array of `{ label, url }` |
| `cta_label` | varchar | | |
| `cta_destination_url` | varchar | | |
| `preview_token` | varchar | | unpublished-draft preview access |
| `created_at` | timestamp | default `now()` | |

**Maps to:** REQ-LPB-*, API §10.4–10.5.

### 3.20 `card_routing_rules`
Polymorphic routing: does a card tap resolve to the employee's profile or an active campaign?

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `assignment_id` | varchar | PK, FK → `nfc_card_assignments.id`, 1:1 | |
| `routing_type` | varchar | default `profile` | enum: `profile`, `active_campaign` |
| `override_campaign_id` | varchar | FK → `campaigns.id`, nullable | required when `routing_type = active_campaign` |
| `updated_at` | timestamp | | |

**Maps to:** REQ-CMP-05, API §9.9.

### 3.21 `leads`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | varchar | PK | |
| `tenant_id` | varchar | FK → `tenants.id`, NOT NULL | |
| `employee_id` | varchar | FK → `employees.id`, nullable | whose card captured it |
| `campaign_id` | varchar | FK → `campaigns.id`, nullable | which promo captured it |
| `full_name` | varchar | NOT NULL | |
| `email` | varchar | NOT NULL | |
| `phone` | varchar | nullable | |
| `inquiry_text` | text | nullable | |
| `follow_up_status` | varchar | default `new` | enum: `new`, `contacting`, `qualified`, `lost` |
| `created_at` | timestamp | default `now()` | |

**Indexes:** composite `(tenant_id, follow_up_status, created_at)` for the leads inbox screen.
**Maps to:** REQ-LEAD-*, API §11.

### 3.22 `api_management`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | varchar | PK | |
| `tenant_id` | varchar | FK → `tenants.id`, NOT NULL | |
| `api_key_hash` | varchar | NOT NULL | raw key shown once at creation, never stored |
| `rate_limit_per_minute` | integer | default 60 | |
| `is_active` | boolean | default true | |
| `created_at` | timestamp | default `now()` | |

**Maps to:** REQ-API-*, API §16.

### 3.23 `audit_logs`
Append-only, immutable.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | bigint | PK, increment | |
| `tenant_id` | varchar | FK → `tenants.id`, nullable | null = platform-wide action |
| `user_id` | varchar | FK → `users.id`, nullable | |
| `action` | varchar | NOT NULL | e.g. `login`, `card_assigned`, `payment_failed` |
| `ip_address` | varchar | | |
| `user_agent` | varchar | | |
| `payload` | jsonb | | before/after delta |
| `created_at` | timestamp | default `now()` | |

**Indexes:** composite `(tenant_id, created_at)` and `(action, created_at)`.
**Maps to:** REQ-AUD-*, API §17.

### 3.24 `analytics_events`
Append-only, highest write volume table in the system.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | bigint | PK, increment | |
| `tenant_id` | varchar | FK → `tenants.id`, NOT NULL | |
| `property_id` | varchar | FK → `properties.id`, nullable | |
| `department_id` | varchar | FK → `departments.id`, nullable | |
| `employee_id` | varchar | FK → `employees.id`, nullable | |
| `campaign_id` | varchar | FK → `campaigns.id`, nullable | |
| `event_type` | varchar | NOT NULL | enum: `card_tap`, `qr_scan`, `profile_view`, `cta_click`, `lead_captured` |
| `user_agent` | varchar | | |
| `created_at` | timestamp | default `now()` | |

**Indexes:** composite `(tenant_id, event_type, created_at)` for dashboard aggregation; consider monthly partitioning by `created_at` given expected volume (every tap/scan/view writes a row).
**Maps to:** REQ-ANL-*, API §12.

---

## 4. Cross-Cutting Rules

### 4.1 Tenant Isolation
Every table listed above except `packages` carries (directly or via its parent) a `tenant_id`. Application-layer query builders must enforce this filter automatically (middleware-injected), not rely on developers to remember it per query — this is the single most important rule in the schema (REQ-TEN-02, REQ-NFR-04).

### 4.2 Cascade & Referential Integrity
| Parent deleted/deactivated | Effect on children |
|---|---|
| `tenants.status = suspended` | All child reads/writes blocked at API layer; rows untouched |
| `employees.status = inactive` | `public_profiles` remains but public route returns 404; `nfc_card_assignments` optionally disabled (explicit action, not automatic cascade) |
| `nfc_card_assignments.status = lost/disabled` | Public tap route (`/tap/:card_id`) returns 404; `nfc_card_history` gets an appended event, no row deleted |
| `campaigns.is_active = false` | `campaign_landing_pages` and `card_routing_rules` referencing it remain valid but public campaign route returns 404 |
| `properties` deletion | Blocked (409) while `employees`/`departments`/`branches` reference it, unless `force=true` cascade (Super Admin only) |

### 4.3 Denormalization Decisions
- `tenant_id` is denormalized onto `public_profiles`, `nfc_card_assignments`, `leads`, `analytics_events`, and `audit_logs` even though it's derivable via a join (e.g., through `employees`). This is intentional: these are the highest-read/highest-write tables and the hottest query path (public card resolution, tenant-scoped dashboards) must not require a multi-hop join to enforce isolation.

### 4.4 Sensitive Data
- `users.password_hash` — hashed (bcrypt/argon2), never returned by any API.
- `users.two_factor_secret` — encrypted at rest (REQ-SEC-02).
- `api_management.api_key_hash` — hashed; raw key surfaced once at creation only (API §16.1).

---

## 5. Suggested Indexing Summary

| Table | Index | Purpose |
|---|---|---|
| `tenants` | `custom_domain` (unique) | domain-based tenant resolution |
| `users` | `email` (unique), `(tenant_id, role)` | login, team management |
| `employees` | `(tenant_id, property_id, status)` | employee list/filter screen |
| `nfc_card_assignments` | `qr_code_short_url` (unique) | public tap/scan resolution (hot path) |
| `leads` | `(tenant_id, follow_up_status, created_at)` | leads inbox |
| `analytics_events` | `(tenant_id, event_type, created_at)` | dashboards; consider monthly partitions |
| `audit_logs` | `(tenant_id, created_at)`, `(action, created_at)` | audit screen filters |
| `subscriptions` | `(tenant_id, status)` | active-plan lookups on every request (feature-flag/limit checks) |

---

## 6. Open Items for Engineering Review
- Confirm whether `nfc_card_inventory` needs a `tenant_id` once stock is allocated to a tenant (currently only implied via `nfc_card_assignments`), or if inventory should remain platform-owned until assignment as modeled.
- Confirm partitioning strategy for `analytics_events` and `audit_logs` before production launch given expected event volume.
- Confirm `employees.user_id` nullability lifecycle: an employee record can exist before invitation acceptance creates the linked `users` row — ensure application logic never assumes `user_id` is populated.

---

*End of Database Design Document.*
