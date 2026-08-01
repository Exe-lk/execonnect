# EXE Connect — API Blueprint
### Multi-Tenant Digital Business Card SaaS Platform
**Version:** 1.0 &nbsp;|&nbsp; **Type:** REST/JSON &nbsp;|&nbsp; **Status:** Draft for Engineering Review

---

## 1. Conventions & Standards

### 1.1 Base URL & Versioning
```
https://api.execonnect.com/v1
```
All endpoints are versioned via URL path (`/v1`). Breaking changes ship as `/v2`.

### 1.2 Authentication
- **Scheme:** `Authorization: Bearer <JWT>`
- Tokens are issued at `/auth/login` and refreshed at `/auth/refresh`.
- Public endpoints (digital card profile, lead capture) do not require a token but are rate-limited by IP.
- Every authenticated request is scoped to a `tenant_id` embedded in the JWT claims (tenant isolation enforced at the middleware layer, never trusted from the request body).
- Super Admin tokens carry `role: super_admin` and `tenant_id: null`.

### 1.3 Standard Headers
| Header | Required | Description |
|---|---|---|
| `Authorization` | Yes (except public) | `Bearer <token>` |
| `Content-Type` | Yes | `application/json` |
| `X-Tenant-Domain` | No | Used for custom-domain resolution on public endpoints |
| `X-Request-Id` | No | Client-supplied trace id, echoed back in response |
| `Idempotency-Key` | Conditional | Required on all POST calls that create billing/payment records |

### 1.4 Pagination
All list endpoints accept:
```
?page=1&limit=20&sort=-created_at&search=keyword
```
Response envelope:
```json
{
  "data": [ /* array of resources */ ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total_records": 134,
    "total_pages": 7
  }
}
```

### 1.5 Standard Success Envelope (single resource)
```json
{
  "success": true,
  "data": { },
  "message": "OK"
}
```

### 1.6 Standard Error Envelope
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request could not be processed.",
    "details": [
      { "field": "email", "issue": "Email is already registered" }
    ]
  },
  "request_id": "req_8f21c9"
}
```

### 1.7 HTTP Status Code Standard
| Code | Meaning | Usage |
|---|---|---|
| 200 | OK | Successful GET/PUT/PATCH |
| 201 | Created | Successful POST creating a resource |
| 202 | Accepted | Async job queued (e.g., bulk import, report export) |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Malformed JSON / invalid params |
| 401 | Unauthorized | Missing/invalid/expired token |
| 403 | Forbidden | Valid token, insufficient role/permission or plan limit |
| 404 | Not Found | Resource doesn't exist or not in tenant scope |
| 409 | Conflict | Duplicate resource / state conflict (e.g., card already assigned) |
| 422 | Unprocessable Entity | Validation failure |
| 423 | Locked | Tenant suspended / subscription expired |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unhandled server fault |
| 503 | Service Unavailable | Maintenance / dependency down |

### 1.8 Common Error Codes
`VALIDATION_ERROR`, `AUTH_INVALID_CREDENTIALS`, `AUTH_TOKEN_EXPIRED`, `TENANT_SUSPENDED`, `PLAN_LIMIT_REACHED`, `FEATURE_NOT_IN_PLAN`, `RESOURCE_NOT_FOUND`, `DUPLICATE_RESOURCE`, `PAYMENT_FAILED`, `RATE_LIMITED`, `PERMISSION_DENIED`

### 1.9 Role Matrix (RBAC)
| Role | Scope |
|---|---|
| `super_admin` | Full platform access (EXE staff) across all tenants |
| `org_admin` | Full access within own tenant |
| `employee` | Own profile, own card, own leads only |

Every endpoint below states the minimum role required under **Access**.

---

## 2. Module: SaaS Authentication & Onboarding

### 2.1 Register Organization
`POST /auth/register`
**Access:** Public

Request:
```json
{
  "organization_name": "Cinnamon Hotels",
  "admin_first_name": "Nadia",
  "admin_last_name": "Perera",
  "email": "nadia@cinnamonhotels.com",
  "password": "StrongPass!123"
}
```
Response `201 Created`:
```json
{
  "success": true,
  "data": {
    "tenant_id": "tn_9k2js",
    "user_id": "usr_44a1",
    "email_verification_sent": true
  },
  "message": "Verification email sent"
}
```
Errors: `422` (weak password / missing fields), `409` `DUPLICATE_RESOURCE` (email exists)

### 2.2 Verify Email
`POST /auth/verify-email`
**Access:** Public
```json
{ "token": "verify_9f8e7d" }
```
`200 OK` → `{ "success": true, "data": { "is_email_verified": true } }`
Errors: `400` invalid/expired token

### 2.3 Login
`POST /auth/login`
**Access:** Public
```json
{ "email": "nadia@cinnamonhotels.com", "password": "StrongPass!123" }
```
`200 OK`:
```json
{
  "success": true,
  "data": {
    "access_token": "eyJhbGciOi...",
    "refresh_token": "eyJhbGciOi...",
    "expires_in": 3600,
    "user": { "id": "usr_44a1", "role": "org_admin", "tenant_id": "tn_9k2js", "requires_2fa": false }
  }
}
```
Errors: `401 AUTH_INVALID_CREDENTIALS`, `423 TENANT_SUSPENDED`

### 2.4 Two-Factor Verification
`POST /auth/2fa/verify`
**Access:** Authenticated (pending-2FA session token)
```json
{ "session_token": "2fa_pending_xxx", "otp_code": "482913" }
```
`200 OK` → returns full `access_token` / `refresh_token` pair as in 2.3.
Errors: `401` invalid OTP

### 2.5 Forgot Password
`POST /auth/forgot-password`
**Access:** Public — `{ "email": "..." }` → `200 OK` (always generic message to avoid enumeration)

### 2.6 Reset Password
`POST /auth/reset-password`
**Access:** Public
```json
{ "token": "reset_ab12", "new_password": "NewPass!456" }
```
`200 OK` / Errors: `400` invalid token, `422` weak password

### 2.7 Refresh Token
`POST /auth/refresh` — `{ "refresh_token": "..." }` → `200 OK` new access token. Errors: `401 AUTH_TOKEN_EXPIRED`

### 2.8 Social Login
`POST /auth/social/{provider}` (`provider`: google | microsoft) — `{ "id_token": "..." }` → `200/201`

### 2.9 SSO (Enterprise)
`POST /auth/sso/initiate` → returns IdP redirect URL. `POST /auth/sso/callback` → exchanges SAML/OIDC assertion for platform tokens. **Access:** Enterprise plan only, else `403 FEATURE_NOT_IN_PLAN`

### 2.10 Choose Plan (Onboarding Step)
`POST /onboarding/choose-plan`
**Access:** org_admin (unverified subscription state)
```json
{ "package_id": 2, "billing_cycle": "monthly" }
```
`201 Created` → returns `subscription` object with `status: "trial"` and a `checkout_url` for payment.

### 2.11 Complete Organization Setup
`POST /onboarding/organization`
**Access:** org_admin
```json
{ "properties": [{ "name": "Cinnamon Grand Colombo", "location": "Colombo" }] }
```
`201 Created`

---

## 3. Module: SaaS Super Admin — Tenant Management

### 3.1 List Tenants
`GET /admin/tenants?status=active&page=1&limit=20`
**Access:** super_admin
`200 OK`:
```json
{
  "data": [
    { "id": "tn_9k2js", "name": "Cinnamon Hotels", "status": "active",
      "custom_domain": "connect.cinnamonhotels.com", "plan": "Professional",
      "created_at": "2026-01-14T09:00:00Z" }
  ],
  "meta": { "page": 1, "limit": 20, "total_records": 58, "total_pages": 3 }
}
```

### 3.2 Get Tenant Detail
`GET /admin/tenants/{tenant_id}` → `200 OK` / `404 RESOURCE_NOT_FOUND`

### 3.3 Create Tenant (manual, by EXE staff)
`POST /admin/tenants`
```json
{ "name": "Shangri-La Colombo", "admin_email": "admin@shangrila.com", "package_id": 3 }
```
`201 Created`

### 3.4 Update Tenant Configuration
`PATCH /admin/tenants/{tenant_id}`
```json
{ "custom_domain": "connect.shangrila.com" }
```
`200 OK` / `409` if domain already claimed

### 3.5 Suspend Tenant
`POST /admin/tenants/{tenant_id}/suspend` — `{ "reason": "Payment overdue" }` → `200 OK`, tenant `status: "suspended"`. All tenant-scoped requests thereafter return `423 TENANT_SUSPENDED`.

### 3.6 Restore Tenant
`POST /admin/tenants/{tenant_id}/restore` → `200 OK`

### 3.7 Delete Tenant
`DELETE /admin/tenants/{tenant_id}` — soft delete, `204 No Content`. Hard purge is a separate scheduled job, not exposed via API.

### 3.8 Tenant Branding (Admin view / Org self-service)
`GET /tenants/{tenant_id}/branding` · `PUT /tenants/{tenant_id}/branding`
**Access:** org_admin (own tenant) or super_admin (any)
```json
{
  "logo_url": "https://cdn.execonnect.com/tn_9k2js/logo.png",
  "cover_image_url": "https://cdn.execonnect.com/tn_9k2js/cover.png",
  "brand_colors": { "primary": "#0B5FFF", "secondary": "#111827" },
  "email_template_json": { "header": "...", "footer": "..." }
}
```
`200 OK` / `422` invalid color hex / `403 FEATURE_NOT_IN_PLAN` if custom branding gated

---

## 4. Module: Package, Subscription, Billing & Payments

### 4.1 List Packages
`GET /packages` — **Access:** Public
`200 OK`:
```json
{
  "data": [
    { "id": 1, "name": "Starter", "price_monthly": 19.00, "price_yearly": 190.00,
      "max_employees": 10, "max_cards": 10, "max_leads": 500, "max_storage_mb": 512,
      "feature_flags": { "nfc": true, "qr": true, "api": false, "crm_api": false, "sso": false } }
  ]
}
```

### 4.2 Create/Update Package
`POST /admin/packages` / `PUT /admin/packages/{id}` — **Access:** super_admin
```json
{
  "name": "Professional",
  "max_employees": 100, "max_cards": 100, "max_leads": 10000,
  "max_storage_mb": 5120, "max_api_calls_per_month": 50000,
  "price_monthly": 79.00, "price_yearly": 790.00,
  "feature_flags": { "nfc": true, "qr": true, "api": true, "crm_api": true, "sso": false }
}
```
`201 Created` / `200 OK`

### 4.3 Get Current Subscription
`GET /billing/subscription` — **Access:** org_admin
`200 OK`:
```json
{
  "data": {
    "id": "sub_772a",
    "package": { "id": 2, "name": "Professional" },
    "billing_cycle": "monthly",
    "status": "active",
    "current_period_end": "2026-08-06T00:00:00Z",
    "usage": {
      "employees": { "used": 95, "limit": 100 },
      "nfc_cards": { "used": 480, "limit": 500 },
      "storage_mb": { "used": 2560, "limit": 5120 }
    }
  }
}
```

### 4.4 Upgrade / Downgrade Plan
`POST /billing/subscription/change-plan`
```json
{ "package_id": 3, "billing_cycle": "annual" }
```
`200 OK` — returns prorated `invoice_preview`. Errors: `403 PLAN_LIMIT_REACHED` if downgrade violates current usage (e.g., 95 employees on a 50-employee plan).

### 4.5 Cancel Subscription
`POST /billing/subscription/cancel` — `{ "reason": "Switching provider", "effective": "end_of_period" }` → `200 OK`

### 4.6 Pause Subscription
`POST /billing/subscription/pause` → `200 OK`, `status: "paused"`

### 4.7 Subscription History
`GET /billing/subscription/history` → `200 OK` paginated list of subscription state changes

### 4.8 List Invoices
`GET /billing/invoices?status=unpaid` — **Access:** org_admin
`200 OK`:
```json
{
  "data": [
    { "id": "inv_5521", "amount": 79.00, "tax": 7.90, "discount": 0,
      "status": "paid", "payment_receipt_url": "https://.../receipt.pdf",
      "created_at": "2026-06-06T00:00:00Z" }
  ]
}
```

### 4.9 Get Invoice
`GET /billing/invoices/{invoice_id}` → `200 OK` / `404`

### 4.10 Apply Coupon
`POST /billing/coupons/apply` — `{ "code": "LAUNCH20" }` → `200 OK` `{ "discount_percent": 20 }` / `404` invalid code / `410` expired

### 4.11 Initiate Payment (PayHere)
`POST /billing/payments/checkout`
**Access:** org_admin &nbsp;·&nbsp; **Header:** `Idempotency-Key` required
```json
{ "invoice_id": "inv_5521", "gateway": "PayHere" }
```
`201 Created`:
```json
{ "data": { "payment_id": "pay_88x1", "checkout_url": "https://sandbox.payhere.lk/pay/checkout/xxxx" } }
```

### 4.12 Payment Webhook (Gateway → Platform)
`POST /webhooks/payhere` — **Access:** Signed webhook (HMAC signature verified, not user-auth)
```json
{ "payment_id": "pay_88x1", "status_code": "2", "md5sig": "..." }
```
`200 OK` (must always return 200 to acknowledge receipt even on internal failure, logged separately). Invalid signature → `400`.

### 4.13 Failed Payment Retry
`POST /billing/payments/{payment_id}/retry` → `202 Accepted`

### 4.14 Refund
`POST /admin/payments/{payment_id}/refund` — **Access:** super_admin
```json
{ "amount": 79.00, "reason": "Duplicate charge" }
```
`200 OK` / `409` already refunded

---

## 5. Module: User Invitations

### 5.1 Invite User
`POST /organization/invitations`
**Access:** org_admin
```json
{ "email": "john@cinnamonhotels.com", "role": "employee", "employee_id": "emp_112" }
```
`201 Created` / `403 PLAN_LIMIT_REACHED` (seat limit) / `409` already invited

### 5.2 List Invitations
`GET /organization/invitations?status=pending` → `200 OK`

### 5.3 Accept Invitation
`POST /invitations/accept` — **Access:** Public (token-based)
```json
{ "token": "inv_tok_991", "password": "NewUserPass!1", "first_name": "John", "last_name": "Silva" }
```
`201 Created`

### 5.4 Revoke Invitation
`DELETE /organization/invitations/{invitation_id}` → `204 No Content`

---

## 6. Module: Organization Structure

### 6.1 Properties
`GET /properties` · `POST /properties` · `GET /properties/{id}` · `PATCH /properties/{id}` · `DELETE /properties/{id}`
**Access:** org_admin (read: employee, own property only)

Create request:
```json
{ "name": "Cinnamon Grand Colombo", "location": "77 Janadhipathi Mawatha, Colombo" }
```
`201 Created` response includes generated `id`. Delete → `204`, blocked with `409` if employees still assigned (`DELETE ?force=true` to cascade, super_admin only).

### 6.2 Branches
`GET /properties/{property_id}/branches` · `POST /properties/{property_id}/branches` · `PATCH /branches/{id}` · `DELETE /branches/{id}`
Same envelope pattern as 6.1.

### 6.3 Departments
`GET /properties/{property_id}/departments` · `POST /properties/{property_id}/departments` · `PATCH /departments/{id}` · `DELETE /departments/{id}`
```json
{ "name": "Front Office" }
```

### 6.4 Designations
`GET /designations` · `POST /designations` · `PATCH /designations/{id}` · `DELETE /designations/{id}`
```json
{ "title": "Guest Relations Executive" }
```
Tenant-scoped (not per property).

---

## 7. Module: Employee Management

### 7.1 List Employees
`GET /employees?property_id=&department_id=&status=active&search=&page=1&limit=20`
**Access:** org_admin (full), employee (self only via `/employees/me`)
`200 OK` paginated list with `first_name`, `last_name`, `department`, `designation`, `status`, `card_status`.

### 7.2 Create Employee
`POST /employees`
```json
{
  "first_name": "John", "last_name": "Silva",
  "property_id": "prop_31", "department_id": "dept_04", "designation_id": "desig_02",
  "email": "john@cinnamonhotels.com", "send_invitation": true
}
```
`201 Created` / `403 PLAN_LIMIT_REACHED` (employee seat cap) / `422` validation

### 7.3 Get / Update Employee
`GET /employees/{id}` · `PATCH /employees/{id}` → `200 OK` / `404`

### 7.4 Delete Employee
`DELETE /employees/{id}` → `204 No Content` (also disables associated NFC card and public profile — cascaded, documented in card module)

### 7.5 Upload Profile Photo
`POST /employees/{id}/photo` — `multipart/form-data`, field `file` (jpg/png, max 5MB)
`200 OK` → `{ "data": { "profile_photo_url": "https://cdn.execonnect.com/.../photo.jpg" } }`
Errors: `422 UNSUPPORTED_MEDIA_TYPE`, `413` file too large

### 7.6 Bulk Import Employees
`POST /employees/bulk-import` — `multipart/form-data`, field `file` (CSV/XLSX)
`202 Accepted`:
```json
{ "data": { "job_id": "job_bulk_991", "status": "processing" } }
```
Poll: `GET /jobs/{job_id}` → `200 OK` `{ "status": "completed", "result": { "created": 48, "failed": 2, "errors": [ { "row": 17, "issue": "Duplicate email" } ] } }`

### 7.7 Transfer Employee Between Properties
`POST /employees/{id}/transfer`
```json
{ "target_property_id": "prop_45", "target_department_id": "dept_09" }
```
`200 OK` — creates an `audit_logs` entry automatically.

### 7.8 Update Employee Status
`PATCH /employees/{id}/status` — `{ "status": "inactive" }` → `200 OK` (also disables the linked NFC card cascade-optional flag `disable_card: true`)

---

## 8. Module: Digital Business Card (Public Profile)

### 8.1 Create/Update Public Profile
`PUT /employees/{employee_id}/profile`
**Access:** org_admin or self (employee)
```json
{
  "bio": "Guest Relations Executive at Cinnamon Grand Colombo",
  "theme_colors": { "primary": "#B8860B" },
  "phone_call_number": "+94771234567",
  "whatsapp_number": "+94771234567",
  "email_button_address": "john@cinnamonhotels.com",
  "website_url": "https://cinnamonhotels.com",
  "google_maps_url": "https://maps.google.com/?q=Cinnamon+Grand",
  "social_media_links": { "linkedin": "https://linkedin.com/in/johnsilva" }
}
```
`200 OK` / `201 Created` (first time)

### 8.2 Get Public Profile (Card Landing Page)
`GET /public/cards/{profile_id}` or `GET /public/cards/{slug}` (resolved via `X-Tenant-Domain` for custom domains)
**Access:** Public — no auth
`200 OK`:
```json
{
  "data": {
    "name": "John Silva", "designation": "Guest Relations Executive",
    "property": "Cinnamon Grand Colombo", "profile_photo_url": "...",
    "theme_colors": { "primary": "#B8860B" },
    "buttons": {
      "call": "+94771234567", "whatsapp": "+94771234567",
      "email": "john@cinnamonhotels.com", "website": "https://cinnamonhotels.com",
      "maps": "https://maps.google.com/?q=Cinnamon+Grand"
    },
    "social_media_links": { "linkedin": "..." },
    "active_campaign": null
  }
}
```
Fires an `analytics_events` record of type `profile_view` asynchronously. `404` if profile/tenant suspended.

### 8.3 Download vCard
`GET /public/cards/{profile_id}/vcard` — **Access:** Public
`200 OK` — `Content-Type: text/vcard`, streams `.vcf` file. Fires `analytics_events` type `contact_saved`.

### 8.4 QR Code Image
`GET /public/cards/{profile_id}/qr.png?size=512` — **Access:** Public → `200 OK` binary PNG (deep-links to 8.2 URL). Fires `qr_scan` event on the *landing* page hit, not the QR generation itself.

### 8.5 NFC Tap Redirect
`GET /tap/{card_id}` — **Access:** Public (hit by the physical NFC chip's programmed URL)
`302 Found` → redirects to active routing target (profile or campaign per `card_routing_rules`). Fires `card_tap` event. `404` if card disabled/lost.

---

## 9. Module: NFC Card Management

### 9.1 Card Inventory — List / Add Stock
`GET /admin/nfc-inventory?status=in_stock` — **Access:** super_admin
`POST /admin/nfc-inventory` — `{ "card_type": "Metal", "quantity": 200 }` → `201 Created` (bulk-generates inventory rows)

### 9.2 Add to Printing Queue
`POST /admin/nfc-inventory/{card_id}/print-queue` → `200 OK` `{ "printing_queue_status": "pending" }`

### 9.3 Assign Card to Employee
`POST /nfc-cards/assign`
**Access:** org_admin
```json
{ "card_id": "card_A102", "employee_id": "emp_112" }
```
`201 Created`:
```json
{ "data": { "assignment_id": "asg_771", "qr_code_short_url": "https://exe.cx/q/771", "status": "active" } }
```
Errors: `409` card already assigned, `403 PLAN_LIMIT_REACHED` (card seat cap)

### 9.4 List Assigned Cards
`GET /nfc-cards?status=active&property_id=` → `200 OK` paginated

### 9.5 Card Detail & History
`GET /nfc-cards/{assignment_id}` → includes embedded `history[]` (from `nfc_card_history`)
`GET /nfc-cards/{assignment_id}/history` → standalone paginated timeline

### 9.6 Report Lost
`POST /nfc-cards/{assignment_id}/report-lost` → `200 OK`, `status: "lost"`, auto-disables tap redirect (9.5 → `404`)

### 9.7 Disable / Enable Card
`POST /nfc-cards/{assignment_id}/disable` · `POST /nfc-cards/{assignment_id}/enable` → `200 OK`

### 9.8 Replace Card
`POST /nfc-cards/{assignment_id}/replace`
```json
{ "new_card_id": "card_B551" }
```
`200 OK` — old card marked `replaced` in inventory, history logged, new assignment created preserving the same `qr_code_short_url` (so previously printed/shared links keep working).

### 9.9 Card Routing Rule (assign to campaign instead of profile)
`PUT /nfc-cards/{assignment_id}/routing`
```json
{ "routing_type": "active_campaign", "override_campaign_id": "camp_55" }
```
`200 OK`

---

## 10. Module: Landing Page Builder & Campaigns

### 10.1 Create Campaign
`POST /campaigns`
**Access:** org_admin
```json
{
  "title": "Avurudu 2026 Promotion",
  "property_id": "prop_31",
  "start_date": "2026-04-10T00:00:00Z",
  "end_date": "2026-04-20T23:59:59Z"
}
```
`201 Created`

### 10.2 List / Get / Update / Delete Campaigns
`GET /campaigns?is_active=true` · `GET /campaigns/{id}` · `PATCH /campaigns/{id}` · `DELETE /campaigns/{id}`
Standard `200/204/404` pattern.

### 10.3 Enable / Disable Campaign
`POST /campaigns/{id}/enable` · `POST /campaigns/{id}/disable` → `200 OK`

### 10.4 Build/Update Landing Page for Campaign
`PUT /campaigns/{id}/landing-page`
```json
{
  "company_logo_url": "https://cdn.../logo.png",
  "cover_image_url": "https://cdn.../cover.png",
  "theme_colors": { "primary": "#F59E0B" },
  "custom_buttons": [ { "label": "Book Now", "url": "https://cinnamonhotels.com/book" } ],
  "cta_label": "Get 20% Off",
  "cta_destination_url": "https://cinnamonhotels.com/offer"
}
```
`200 OK` / `201 Created`

### 10.5 Preview Landing Page
`GET /campaigns/{id}/landing-page/preview?token={preview_token}` — **Access:** Public (token-gated, unpublished draft view)
`200 OK` renders the same shape as the public campaign page but bypasses `is_active` check.

### 10.6 Public Campaign Landing Page
`GET /public/campaigns/{id}` — **Access:** Public → `200 OK` / `404` if inactive or expired. Fires `cta_click` events when the CTA endpoint below is hit.

### 10.7 CTA Click Tracking
`POST /public/campaigns/{id}/cta-click` — **Access:** Public → `204 No Content`, fires `analytics_events` type `cta_click`

---

## 11. Module: Lead Management

### 11.1 Submit Lead (from public card or campaign)
`POST /public/leads`
**Access:** Public
```json
{
  "employee_id": "emp_112",
  "campaign_id": "camp_55",
  "full_name": "Amal Fernando",
  "email": "amal@example.com",
  "phone": "+94719876543",
  "inquiry_text": "Interested in a wedding package for December."
}
```
`201 Created` `{ "data": { "id": "lead_9012" } }` — Errors: `422` invalid email, `429` rate limited (spam protection)

### 11.2 List Leads
`GET /leads?follow_up_status=new&employee_id=&campaign_id=&page=1&limit=20`
**Access:** org_admin (all), employee (`/leads?employee_id=me` implicitly scoped)
`200 OK` paginated

### 11.3 Get / Update Lead
`GET /leads/{id}` · `PATCH /leads/{id}`
```json
{ "follow_up_status": "contacting" }
```
`200 OK`

### 11.4 Assign Lead
`POST /leads/{id}/assign` — `{ "employee_id": "emp_204" }` → `200 OK`

### 11.5 Export Leads
`GET /leads/export?format=csv&from=2026-06-01&to=2026-07-01`
**Access:** org_admin → `202 Accepted` `{ "job_id": "job_exp_44" }`, poll `/jobs/{job_id}` for a signed download URL when `completed`.

### 11.6 CRM Push (Integration)
`POST /leads/{id}/push-to-crm` — **Access:** org_admin, requires `crm_api` feature flag
`200 OK` / `403 FEATURE_NOT_IN_PLAN` / `502` if downstream CRM unreachable

---

## 12. Module: Analytics & Reports

### 12.1 Dashboard Summary
`GET /analytics/summary?property_id=&from=&to=`
**Access:** org_admin (tenant-wide), employee (own stats)
`200 OK`:
```json
{
  "data": {
    "card_taps": 1284, "qr_scans": 512, "profile_views": 3021,
    "leads_captured": 96, "period": { "from": "2026-06-01", "to": "2026-07-01" }
  }
}
```

### 12.2 Rankings
`GET /analytics/rankings/employees?metric=card_taps&limit=10`
`GET /analytics/rankings/departments`
`GET /analytics/rankings/properties`
`200 OK` — ordered array with `rank`, `entity`, `value`.

### 12.3 Campaign Performance
`GET /analytics/campaigns/{id}/performance`
`200 OK`:
```json
{ "data": { "views": 980, "cta_clicks": 210, "cta_ctr": 21.4, "leads_generated": 34 } }
```

### 12.4 Raw Event Query (advanced)
`GET /analytics/events?event_type=card_tap&employee_id=&from=&to=&page=1`
`200 OK` paginated raw `analytics_events` rows — used for custom dashboards / Google Analytics style drill-down.

### 12.5 Daily / Monthly Reports
`GET /reports/daily?date=2026-07-06`
`GET /reports/monthly?month=2026-07`
`200 OK` aggregate summary object (same shape as 12.1 scoped to the period).

### 12.6 Domain Reports (employee, card, lead, campaign, usage, property)
`GET /reports/employees` · `GET /reports/cards` · `GET /reports/leads` · `GET /reports/campaigns` · `GET /reports/usage` · `GET /reports/properties`
Each accepts `?from=&to=&property_id=` and returns `200 OK` structured report data.

### 12.7 Export Report
`GET /reports/{report_type}/export?format=pdf` (`format`: `pdf` | `xlsx`)
**Access:** org_admin → `202 Accepted` async job pattern identical to 11.5. On completion the `jobs` resource exposes `download_url` valid for 24 hours.

---

## 13. Module: Notifications

### 13.1 List Notifications (in-app)
`GET /notifications?is_read=false` — **Access:** any authenticated user
`200 OK` paginated

### 13.2 Mark as Read
`PATCH /notifications/{id}/read` → `200 OK` &nbsp;·&nbsp; `PATCH /notifications/read-all` → `200 OK`

### 13.3 Notification Preferences
`GET /notifications/preferences` · `PUT /notifications/preferences`
```json
{ "email_enabled": true, "sms_enabled": false, "push_enabled": true,
  "events": { "card_assigned": true, "card_disabled": true, "payment_failed": true } }
```
`200 OK`

### 13.4 Register Push Device
`POST /notifications/devices` — `{ "platform": "ios", "device_token": "apns_xxx" }` → `201 Created`

### 13.5 Admin Broadcast Alert (internal system use)
`POST /admin/notifications/broadcast` — **Access:** super_admin
```json
{ "tenant_ids": ["tn_9k2js"], "channel": "email", "template": "maintenance_notice", "payload": { "window": "2026-07-10T02:00Z" } }
```
`202 Accepted`

---

## 14. Module: Role & Permission Management

### 14.1 List Roles & Permissions
`GET /roles` — **Access:** org_admin/super_admin → `200 OK` static role matrix (see §1.9), extendable per Enterprise plan.

### 14.2 Update User Role
`PATCH /users/{id}/role` — **Access:** org_admin (employee↔org_admin within tenant), super_admin (any)
```json
{ "role": "org_admin" }
```
`200 OK` / `403 PERMISSION_DENIED` if attempting to elevate beyond own role

### 14.3 Suspend / Reactivate User
`POST /users/{id}/suspend` · `POST /users/{id}/reactivate` → `200 OK`

---

## 15. Module: Integrations

### 15.1 List Available Integrations
`GET /integrations` → `200 OK` `[{ "key": "google_analytics", "connected": false }, { "key": "outlook", "connected": true } ...]`

### 15.2 Connect Integration (OAuth)
`GET /integrations/{key}/connect` → `302 Found` redirects to provider OAuth consent screen
`GET /integrations/{key}/callback?code=...` → `200 OK`, stores encrypted token server-side

### 15.3 Disconnect Integration
`DELETE /integrations/{key}` → `204 No Content`

### 15.4 PMS Sync (Property Management System)
`POST /integrations/pms/sync` — **Access:** org_admin, requires plan feature flag
`202 Accepted` `{ "job_id": "job_pms_12" }`

### 15.5 Email Marketing Export
`POST /integrations/email-marketing/sync-leads` — `{ "provider": "mailchimp", "list_id": "..." }` → `202 Accepted`

---

## 16. Module: API Management (Developer Access)

### 16.1 Create API Key
`POST /developer/api-keys` — **Access:** org_admin, requires `api` feature flag
```json
{ "label": "Website Integration Key" }
```
`201 Created` — the **raw secret is shown once**:
```json
{ "data": { "id": "key_331", "api_key": "exe_live_9f8a...", "rate_limit_per_minute": 60 } }
```

### 16.2 List API Keys
`GET /developer/api-keys` → `200 OK` (secrets never re-exposed, only `key_prefix` shown)

### 16.3 Revoke API Key
`DELETE /developer/api-keys/{id}` → `204 No Content`

### 16.4 API Usage Logs
`GET /developer/api-logs?from=&to=&status_code=` → `200 OK` paginated

### 16.5 API Documentation
`GET /developer/docs` → `200 OK` returns OpenAPI 3.0 spec JSON for self-serve integration.

---

## 17. Module: Audit Logs

### 17.1 List Audit Logs
`GET /admin/audit-logs?tenant_id=&user_id=&action=&from=&to=&page=1`
**Access:** org_admin (own tenant only), super_admin (platform-wide)
`200 OK`:
```json
{
  "data": [
    { "id": 88123, "tenant_id": "tn_9k2js", "user_id": "usr_44a1",
      "action": "card_assigned", "ip_address": "203.94.x.x",
      "payload": { "card_id": "card_A102", "employee_id": "emp_112" },
      "created_at": "2026-07-06T10:12:00Z" }
  ]
}
```
Audit logs are **append-only** — no PUT/PATCH/DELETE endpoints are exposed by design.

---

## 18. Module: Support System

### 18.1 Create Support Ticket
`POST /support/tickets`
```json
{ "subject": "Card not tapping", "description": "NFC card A102 stopped responding.", "priority": "high" }
```
`201 Created`

### 18.2 List / Get Tickets
`GET /support/tickets?status=open` · `GET /support/tickets/{id}` → `200 OK`

### 18.3 Reply to Ticket
`POST /support/tickets/{id}/messages` — `{ "message": "Please try re-assigning the card." }` → `201 Created`

### 18.4 Close Ticket
`POST /support/tickets/{id}/close` → `200 OK`

### 18.5 Knowledge Base / FAQ
`GET /support/kb/articles?search=nfc` → `200 OK` public read access, no auth required

### 18.6 Live Chat Session Token
`POST /support/live-chat/session` → `201 Created` `{ "chat_widget_token": "..." }`

---

## 19. Module: SaaS Super Admin — Platform Analytics

### 19.1 Platform Revenue Dashboard
`GET /admin/analytics/revenue?from=&to=` — **Access:** super_admin
`200 OK`:
```json
{
  "data": {
    "mrr": 48250.00, "arr": 579000.00,
    "active_tenants": 58, "churn_rate": 2.1, "trial_conversion_rate": 34.8,
    "new_signups": 12, "revenue_by_plan": { "Starter": 4200, "Professional": 28900, "Enterprise": 15150 }
  }
}
```

### 19.2 Top Customers
`GET /admin/analytics/top-customers?limit=10` → `200 OK`

### 19.3 Active Users / Growth
`GET /admin/analytics/users?from=&to=` → `200 OK`

### 19.4 Platform Health & Monitoring
`GET /admin/monitoring/uptime` · `GET /admin/monitoring/errors` · `GET /admin/monitoring/performance` · `GET /admin/monitoring/database-health`
**Access:** super_admin → `200 OK` metrics snapshot, typically proxied from the observability stack (e.g., Prometheus/Grafana), normalized into a common envelope.

### 19.5 Feature Flags — Platform Override
`GET /admin/feature-flags` · `PATCH /admin/feature-flags/{package_id}`
```json
{ "feature_flags": { "sso": true } }
```
`200 OK`

### 19.6 Licensing
`GET /admin/licenses?status=expired` — **Access:** super_admin
`200 OK` list of tenant license states (`trial`, `active`, `expired`, `suspended`) mirroring subscription status for compliance reporting.

---

## 20. Security Notes (applies platform-wide)

- **Transport:** TLS 1.2+ enforced on all endpoints; HTTP requests are redirected to HTTPS.
- **AuthZ:** JWT signed with rotating keys (JWKS endpoint `GET /.well-known/jwks.json`); short-lived access tokens (1hr) + refresh tokens (30 days, revocable).
- **Tenant Isolation:** every query is filtered by `tenant_id` derived from the token, never from client-supplied params — a mismatched `tenant_id` in the body is ignored/rejected with `403`.
- **Rate Limiting:** default `60 req/min` per API key or IP; public endpoints (`/public/*`) are limited to `20 req/min` per IP to curb lead-form/QR abuse.
- **PDPA/GDPR:** `DELETE /users/{id}/personal-data` (right-to-erasure) and `GET /users/{id}/export-data` (data portability) are exposed to satisfy compliance obligations.
- **Session Timeout:** idle session auto-expiry enforced client-side via short-lived access tokens; server additionally supports `POST /auth/logout` to explicitly revoke a refresh token.
- **Backups & DR:** not exposed via public API; managed via internal ops tooling with documented RPO/RTO in the infra runbook.

---

## 21. Appendix — Resource-to-Table Mapping

| API Resource | Primary DB Table(s) |
|---|---|
| Tenants | `tenants`, `tenant_branding` |
| Packages / Subscriptions | `packages`, `subscriptions` |
| Billing | `invoices`, `payments` |
| Properties / Branches / Departments / Designations | `properties`, `branches`, `departments`, `designations` |
| Users / Invitations | `users`, `user_invitations` |
| Employees | `employees` |
| Public Profile / Digital Card | `public_profiles` |
| NFC Cards | `nfc_card_inventory`, `nfc_card_assignments`, `nfc_card_history` |
| Campaigns / Landing Pages | `campaigns`, `campaign_landing_pages`, `card_routing_rules` |
| Leads | `leads` |
| Analytics / Reports | `analytics_events` |
| API Management | `api_management` |
| Audit Logs | `audit_logs` |

---

*End of Blueprint. All endpoints follow the envelope, status code, and RBAC conventions defined in Section 1 unless explicitly noted otherwise.*
