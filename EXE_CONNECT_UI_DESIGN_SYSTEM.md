# EXE Connect — UI Design System & Screen Specification
### Reference document for AI-assisted UI implementation (Cursor agent)
**Version:** 1.0 &nbsp;|&nbsp; **Companion docs:** `EXE_CONNECT_API_BLUEPRINT.md` (endpoints), DB schema (DBML)

> **How to use this file:** This is the single source of truth for visual identity and screen requirements. When building any screen, pull the relevant section below, respect the design tokens in §1 exactly (don't invent new colors/spacing), and wire components to the API endpoints referenced in each screen spec.

---

## 0. Product Framing

EXE Connect issues **digital business cards on physical NFC/QR cards to hotel staff** (Cinnamon, Shangri-La, Hilton, Marriott, etc.). The product sits at the intersection of **luxury hospitality** and **B2B SaaS infrastructure** — it must feel premium and tactile (cards, metal, brass tap points) on the public-facing side, and precise, data-dense, and trustworthy on the admin side. Avoid generic "AI SaaS" cream+terracotta or dark+neon looks; ground the palette in the subject: metal card stock, brass NFC contacts, ink on paper.

**Four portals, one visual language, different densities:**
| Portal | User | Density | Personality |
|---|---|---|---|
| SaaS Super Admin | EXE staff | High density, data-heavy | Operational, monitoring-grade |
| Organization Portal | Hotel org_admin | Medium density | Confident, professional |
| Employee Portal | Hotel staff | Low density, mobile-first | Simple, fast, personal |
| Public Digital Card | Guests / leads | Minimal, editorial | Premium, hospitality-grade, on-brand per tenant |

---

## 1. Design Tokens (Do Not Deviate)

### 1.1 Color Palette — "Ink & Brass"
Grounded in the product's physical artifact: dark ink-navy for authority and legibility (admin surfaces), a brass/gold accent that echoes the metal NFC card and its tap point, and a deep teal as the secondary/data color so the palette isn't a single-accent monochrome.

| Token | Hex | Usage |
|---|---|---|
| `--ink-950` | `#0E1116` | Primary text, sidebar background (dark mode / admin nav) |
| `--ink-800` | `#1B2028` | Secondary dark surface, headers on dark nav |
| `--ink-600` | `#3A4150` | Secondary text, icons |
| `--ink-400` | `#6B7280` | Muted text, placeholders |
| `--paper-50` | `#F7F7F5` | App background (light) |
| `--paper-0` | `#FFFFFF` | Card/panel surfaces |
| `--line-200` | `#E4E4E0` | Borders, dividers |
| `--brass-600` | `#B8860B` | Primary accent — primary buttons, active states, focus rings, NFC/card iconography |
| `--brass-700` | `#93690A` | Primary accent hover/pressed |
| `--brass-100` | `#F6ECD2` | Brass tint — badges, highlighted rows |
| `--teal-600` | `#0F6E62` | Secondary accent — links, secondary actions, analytics charts (series 1) |
| `--teal-100` | `#DCEFEC` | Teal tint — info banners |
| `--success-600` | `#1E8E5A` | Positive states (active, paid, connected) |
| `--warning-600` | `#B8790B` | Warning states (trial ending, plan limit near) |
| `--danger-600` | `#C3402F` | Destructive/error states (suspended, failed payment, disabled card) |
| `--chart-2` | `#7C6FBE` | Data viz series 2 (violet, distinct from brass/teal) |
| `--chart-3` | `#4E8FB0` | Data viz series 3 (steel blue) |

Dark-mode note: only the **Super Admin** shell defaults to a dark ink sidebar (`--ink-950`) with light content panes; Organization/Employee portals are light-first with an optional user-toggled dark mode using the same token names remapped (not defined further here — v1 ships light).

### 1.2 Typography
- **Display / headings:** `Fraunces` (variable, use weights 500–600, optical size "soft") — a warm serif with enough editorial weight to carry the hospitality feel on dashboards, marketing, and the public card header. Used sparingly: page titles, empty-state headlines, public card name.
- **Body / UI:** `Inter` — all body copy, table data, form labels, buttons, navigation.
- **Data / mono:** `IBM Plex Mono` — card IDs, API keys, invoice numbers, audit log payloads.

Type scale (rem, 16px base):
| Style | Font | Size / Line | Weight |
|---|---|---|---|
| Display XL | Fraunces | 2.75rem / 1.1 | 600 |
| Display L | Fraunces | 2rem / 1.15 | 600 |
| H1 | Fraunces | 1.5rem / 1.3 | 600 |
| H2 | Inter | 1.125rem / 1.4 | 600 |
| Body | Inter | 0.9375rem / 1.5 | 400 |
| Small / caption | Inter | 0.8125rem / 1.4 | 400–500 |
| Mono / data | IBM Plex Mono | 0.8125rem / 1.4 | 400 |

### 1.3 Spacing & Layout
- Base unit: **4px**. Use the scale `4, 8, 12, 16, 24, 32, 48, 64`.
- Container max-width: `1440px` for admin portals, `640px` for the public card page (single-column, phone-first — most taps happen on a guest's phone).
- Grid: 12-column, `24px` gutter on desktop; single column under `768px`.

### 1.4 Radius, Elevation, Border
- Radius: `--radius-sm: 6px` (inputs, chips), `--radius-md: 10px` (cards, buttons), `--radius-lg: 16px` (modals, the public card's hero panel).
- Border: `1px solid var(--line-200)` as the default separator — prefer hairline borders over heavy shadows for a precise, editorial feel.
- Shadow: use one restrained elevation for floating elements only (dropdowns, modals): `0 8px 24px rgba(14,17,22,0.12)`. Do not shadow static cards; separate them with borders/background contrast instead.

### 1.5 Iconography & Motion
- Icon set: `lucide` (line icons, 1.5px stroke) — consistent weight with Inter.
- Motion: restrained. 150–200ms ease-out for hovers/expand, one orchestrated moment on the public card page load (photo + name fade/slide in, ≤400ms), respect `prefers-reduced-motion` everywhere.

### 1.6 Signature Element
A **brass tap-indicator motif**: a small radiating dot/ring (evoking an NFC tap ripple) used as the loading spinner, the "live" indicator on real-time analytics counters, and the QR/NFC iconography throughout. This is the one recurring visual flourish — do not add competing decorative motifs.

---

## 2. Core Components (build once, reuse everywhere)

- **AppShell** — sidebar (collapsible) + topbar (breadcrumb, search, notifications bell, avatar menu) + content area. Sidebar nav items vary per portal (see §4–7).
- **DataTable** — sortable columns, row-level actions menu, checkbox multi-select, pagination footer (`meta.page/limit/total_pages` from API), empty state, skeleton loading rows.
- **StatCard** — big number + label + trend delta + optional sparkline; used across every analytics screen.
- **StatusBadge** — pill component mapped to semantic colors: `active`/`paid`/`connected` → success; `trial`/`pending`/`processing` → brass; `suspended`/`expired`/`failed`/`disabled` → danger.
- **UsageMeter** — horizontal bar showing `used/limit` (e.g., "95 / 100 Employees") with brass fill, turns danger past 90%.
- **Modal / Drawer** — Drawer for create/edit forms on desktop admin screens (keeps table context visible); Modal for confirmations and destructive actions.
- **Toast** — bottom-right, matches action verb ("Card assigned", "Invitation sent", "Published") per the writing rules in §3.
- **EmptyState** — icon + Fraunces headline + one line of guidance + primary CTA. Every list screen needs one.
- **FormField** — label + input + inline validation message (danger text under field, never a floating toast for field-level errors).
- **FileDropzone** — used for bulk import, logo/photo upload; shows accepted formats and size limit inline.
- **CardPreviewFrame** — a phone-shaped frame component used in the Landing Page Builder and Profile editor to live-preview the public card as it's edited.

---

## 3. Content & Voice Rules
- Active voice, plain verbs: buttons say "Save changes," "Assign card," "Send invitation" — never "Submit."
- Toasts confirm in the same voice as the action: button "Disable card" → toast "Card disabled."
- Empty states are invitations, not apologies: *"No leads yet — leads appear here as guests tap your team's cards."*
- Errors state what happened and how to fix it, in the interface's voice: *"This card is already assigned to another employee. Unassign it first."* — never "Oops!" or first-person apologies.
- Never expose backend/system nouns to end users: say "your card," "your team," "your plan" — never "tenant," "webhook," "record."

---

## 4. Portal: SaaS Super Admin (EXE staff only)

**Shell:** dark ink sidebar (`--ink-950`), high-density tables, mono font for IDs. Nav: Dashboard · Tenants · Plans & Packages · Payments · Subscriptions · Support Tickets · System Logs · Audit Logs · Feature Flags · Platform Health · Users.

| Screen | Route | Key Elements | API refs |
|---|---|---|---|
| Revenue Dashboard | `/admin` | StatCards (MRR, ARR, Active Tenants, Churn Rate, Trial Conversion); revenue-by-plan stacked bar (teal/brass/violet); Top Customers table; New Signups sparkline | §19.1–19.3 |
| Tenants List | `/admin/tenants` | DataTable (name, plan, status badge, MRR, created), filters (status, plan), row actions (Suspend/Restore/Delete), "+ Create Tenant" drawer | §3.1–3.7 |
| Tenant Detail | `/admin/tenants/:id` | Tabs: Overview (usage meters), Subscription, Billing history, Employees, Branding, Audit trail scoped to tenant | §3.2, §4.3, §17.1 |
| Packages | `/admin/packages` | Card grid (Starter/Professional/Enterprise) each showing limits + feature-flag checklist; edit drawer with limit inputs and toggle switches | §4.2 |
| Payments | `/admin/payments` | DataTable of transactions, gateway ref, status badge, refund action (confirmation modal) | §4.14 |
| Feature Flags | `/admin/feature-flags` | Matrix: packages (rows) × flags (columns) as toggle grid | §19.5 |
| Support Tickets | `/admin/support` | Kanban or table by status (open/pending/closed), priority badge, assignee | §18.1–18.4 |
| System / Audit Logs | `/admin/logs` | Two tabs — System Logs (monitoring feed) and Audit Logs (filterable, mono payload viewer in a side drawer) | §17.1, §19.4 |
| Platform Health | `/admin/health` | StatCards (uptime %, error rate, DB health, response time) with live-updating ripple indicator (signature element) | §19.4 |

---

## 5. Portal: Organization (Hotel org_admin)

**Shell:** light paper background, brass active-nav indicator, standard sidebar. Nav: Dashboard · Employees · NFC Cards · Landing Pages & Campaigns · Leads · Analytics · Reports · Organization Settings · Billing · Integrations.

| Screen | Route | Key Elements | API refs |
|---|---|---|---|
| Dashboard | `/org` | StatCards (Card Taps, QR Scans, Profile Views, Leads) with trend deltas; UsageMeter row (Employees, Cards, Storage against plan); Rankings widget (top employees/departments) | §12.1–12.2 |
| Employees List | `/org/employees` | DataTable (photo, name, department, designation, card status badge), filters (property, department, status), bulk import button (FileDropzone flow → progress job poller), "+ Add Employee" drawer | §7.1–7.6 |
| Employee Detail | `/org/employees/:id` | Tabs: Profile (public card editor + CardPreviewFrame), Card (NFC assignment/history), Leads, Analytics. Transfer/Status actions in header menu | §7.3, §7.7–7.8, §8.1, §9 |
| Organization Structure | `/org/settings/structure` | Nested tree/table: Properties → Branches/Departments; Designations as a flat managed list | §6.1–6.4 |
| NFC Card Management | `/org/cards` | DataTable (card id mono, type, assigned employee, status badge, tap count), actions (Assign/Disable/Report Lost/Replace), inventory sub-tab (super_admin-provisioned stock read-only view) | §9.1–9.9 |
| Landing Page Builder | `/org/campaigns/:id/builder` | Split view: left = form (logo/cover upload, theme color pickers using palette swatches, CTA fields, custom buttons repeater), right = live CardPreviewFrame | §10.4 |
| Campaigns List | `/org/campaigns` | DataTable (title, property, active toggle, date range, performance mini-stats), "+ New Campaign" drawer | §10.1–10.3 |
| Leads Inbox | `/org/leads` | DataTable with follow-up StatusBadge column, inline status dropdown, assign-to-employee avatar picker, Export button (async job → toast with download link when ready) | §11.1–11.5 |
| Analytics | `/org/analytics` | Filter bar (date range, property), StatCards + line chart (taps/scans/views over time, teal/brass series) + Rankings tables + Campaign performance table | §12.1–12.4 |
| Reports | `/org/reports` | Report-type tabs (Employee/Card/Lead/Campaign/Usage/Property), table + "Export PDF/Excel" buttons | §12.5–12.7 |
| Organization Settings — Branding | `/org/settings/branding` | Logo/cover FileDropzone, brand color pickers (live preview against a sample card), custom domain input with verification status badge | §3.8 |
| Billing | `/org/billing` | Current plan StatCard + UsageMeters, invoice DataTable, "Upgrade Plan" drawer (plan comparison cards), payment method / checkout via PayHere redirect | §4.3–4.13 |
| Team & Invitations | `/org/settings/team` | Users DataTable (role badge), pending invitations list with Revoke action, "+ Invite" modal (email + role select) | §5.1–5.4 |
| Integrations | `/org/settings/integrations` | Card grid per integration (Google Analytics, CRM, Outlook, PMS, Email Marketing) with Connect/Disconnect toggle and status badge | §15.1–15.5 |
| Support | `/org/support` | Ticket list + "New Ticket" form + FAQ/KB search | §18.1–18.5 |

---

## 6. Portal: Employee (Hotel staff, mobile-first)

**Shell:** simplified bottom-tab nav on mobile (Profile · My Card · Leads · Stats), top app bar on desktop. Minimal chrome, larger touch targets (min 44px).

| Screen | Route | Key Elements | API refs |
|---|---|---|---|
| My Profile | `/me/profile` | Same profile editor as org_admin's employee editor, scoped to self; CardPreviewFrame prominent | §8.1 |
| My Card | `/me/card` | Large QR code + "Tap to share" NFC icon (signature ripple motif), card status badge, "Report lost" / "View history" actions, Share sheet (copy link, WhatsApp) | §9.5–9.6, §8.4 |
| My Leads | `/me/leads` | Simple card-list (not dense table) of leads captured via their card, status pill, tap to update follow-up status | §11.2–11.3 |
| My Stats | `/me/stats` | StatCards (taps, scans, views, leads this month) + a single trend chart | §12.1 |

---

## 7. Public Digital Card & Campaign Pages (guest-facing, no auth)

**Shell:** none — full-bleed single page, tenant-branded (colors/logo pulled from `tenant_branding` / `campaign_landing_pages`), phone-first (`max-width: 640px` centered on desktop).

| Screen | Route | Key Elements | API refs |
|---|---|---|---|
| Digital Business Card | `/c/:slug` | Hero: profile photo (circular, brass ring), Fraunces name + designation + property; action button row (Call, WhatsApp, Email, Website, Maps) as icon+label pills; "Save Contact" primary brass button (triggers vCard download); social links row; footer "Powered by EXE Connect" (small, muted) | §8.2–8.3 |
| Campaign / Seasonal Landing Page | `/p/:campaign_id` | Cover image full-bleed hero, campaign title (Fraunces Display), custom buttons list, single prominent CTA button (brass), auto-embedded lead capture form below the fold | §10.6–10.7, §11.1 |
| Lead Capture Form (embedded) | (component within above) | Name, email, phone, message fields; inline validation; on submit → success state replaces form ("Thanks — the team will be in touch shortly") | §11.1 |
| NFC Tap (no visible UI) | `/tap/:card_id` | Server-side 302 redirect only — no screen; ensure the *target* page (card or campaign) loads in <1s on 4G | §8.5 |

---

## 8. Screen States Checklist (apply to every list/detail screen)
Every screen built must account for all five states — do not ship a screen that only handles the happy path:
1. **Loading** — skeleton rows/cards matching final layout shape, never a bare spinner for list content.
2. **Empty** — EmptyState component, contextual copy per §3.
3. **Populated** — the designed state.
4. **Error** — inline error panel with retry action, using `--danger-600`; never a blank screen on API failure.
5. **Permission-gated** — if a feature is behind a plan (`403 FEATURE_NOT_IN_PLAN`) or role, show a locked/upsell state referencing the required plan, not a raw 403 or hidden nav item with no explanation.

---

## 9. Responsive Breakpoints
| Name | Width | Applies to |
|---|---|---|
| `sm` | 0–767px | Employee portal default, public card default |
| `md` | 768–1023px | Tablet — admin sidebar collapses to icons |
| `lg` | 1024–1439px | Standard admin desktop |
| `xl` | 1440px+ | Super Admin dense tables, max content width caps here |

---

## 10. Accessibility Baseline
- All interactive elements keyboard-reachable with a visible `--brass-600` focus ring (2px offset).
- Color is never the sole status signal — every StatusBadge pairs color with a text label.
- Minimum contrast: body text on `--paper-0`/`--paper-50` must hit WCAG AA (4.5:1) — `--ink-600` and darker only for text under 18px.
- Public card page: alt text on all uploaded images, form errors announced via `aria-live="polite"`.

---

*End of UI reference. Treat §1–§3 as fixed tokens; §4–§7 as the build checklist per portal; §8–§10 as cross-cutting requirements every screen must satisfy.*
