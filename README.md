<div align="center">

# Universal ERP

### One configurable ERP backbone for service businesses

**Service Catalogue → Service Request → Help Desk** — a full-stack Next.js port of the Zainpreneur v2 Service Request module, rebuilt on the App Router with typed repositories, a glassmorphism UI, and a business-category module system that reshapes the product for eight industries.

[![Next.js](https://img.shields.io/badge/Next.js-16.4-111827?logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.3-087ea4?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.x-38bdf8?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![SQLite](https://img.shields.io/badge/SQLite-better--sqlite3-003b57?logo=sqlite&logoColor=white)](https://www.npmjs.com/package/better-sqlite3)
[![Drizzle ORM](https://img.shields.io/badge/Drizzle_ORM-0.44-c5f74f?logo=drizzle&logoColor=111827)](https://orm.drizzle.team/)
[![Maintainer](https://img.shields.io/badge/maintainer-Zainpreneur-6d28d9?logo=github)](https://github.com/Zainpreneur)

<img src="docs/screenshots/dashboard.png" alt="Universal ERP dashboard" width="100%">

<sub>Dashboard — live KPI tiles, recent service requests and help desk tickets (seeded demo data).</sub>

</div>

---

## Why Universal ERP?

Most ERPs force every business into the same rigid screen. Universal ERP ships a **module registry** and **eight business profiles**; picking a profile filters the sidebar to the modules that matter, and any module can be toggled or reset per user (persisted in `localStorage`). The same codebase can present itself as a service desk, a retail back-office, a clinic console, or a construction job-costing cockpit — without forking the app.

It is also a **reference implementation** of the full service lifecycle: define a configurable service with variants and attributes, sell it through a service request, then support it through an SLA-tracked help desk ticket — with the relationship between all three preserved in SQLite.

| | |
|---|---|
| **Domain** | Service businesses, agencies, clinics, distributors, hospitality, construction |
| **Core flow** | Service Catalogue → Service Request → Help Desk Ticket |
| **UI** | 12 reusable glassmorphism primitives, 4 view modes, light/dark/system themes, collapsible sidebar, mobile bottom nav |
| **Data** | Local SQLite file (WAL mode, foreign keys on), typed repositories, zod-validated REST APIs |
| **Status** | Active port — see [Migration parity](#roadmap--parity) for what is complete and what is next |

---

## Screenshots

<details>
<summary><b>Click to expand the full gallery</b></summary>

### Dashboard

<img src="docs/screenshots/dashboard.png" alt="Dashboard with KPI cards and recent activity">

Five KPI tiles (Services, Service Requests, Tickets, Businesses, People) with trend indicators, plus recent-request and recent-ticket feeds that link straight into the detail views.

### Service Requests

<img src="docs/screenshots/requests.png" alt="Service requests data table">

Searchable, filterable data table with status and priority badges, currency amounts, inline edit/delete, and a switcher for **table / list / card / board** views.

### Request detail & status workflow

<img src="docs/screenshots/request-detail.png" alt="Service request detail page">

Full request record — business, service, assignee, contact, dates, pricing, add-ons — plus a status workflow control and a shortcut to open a linked help desk ticket.

### Help Desk

<img src="docs/screenshots/tickets.png" alt="Help desk ticket list">

Ticket queue with type, status, priority and SLA due date. Detail views add conversations (including internal notes), resolution fields, related tickets and cross-entity tags.

### Service Catalogue

<img src="docs/screenshots/services.png" alt="Service catalogue card view">

Services with categories, base cost/price, variants, attributes, configuration rules and support/SLA info — rendered as cards, list, table or gallery.

### Businesses & People

<img src="docs/screenshots/businesses.png" alt="Businesses list">

Customer accounts with contacts, branches, relationship/tier/health score, plus a People directory for staff, teams and assignments.

### Responsive & theming

<img src="docs/screenshots/mobile.png" alt="Mobile navigation" width="380">

A mobile bottom bar keeps Home, Requests, Tickets and Services one tap away; the sidebar collapses to icons on desktop and the theme cycles light → dark → system.

</details>

---

## Features

### Configurable, not hard-coded

- **8 business profiles** — Enterprise Master, Service Business, Retail & Trade, Wholesale & Distribution, Manufacturing, Restaurant & Hospitality, Healthcare Clinic, Construction.
- **12 registered modules** — Dashboard, Service Catalogue, Service Requests, Help Desk, Businesses, People, Attributes, Variants, Config Rules, Retention Accounts, Business Branches, Tags.
- Per-profile default module sets, per-user overrides, module toggle with toast feedback, and a one-click **Reset modules** action.
- Active profile and overrides survive reloads via `localStorage`.

### Service catalogue with real configuration

- Categories and services (type, summary, description, price/cost, currency, delivery days, team).
- Attributes with display types (`color`, `select`, `radio`, `pills`, …), custom values and price extras.
- Attribute values, service ↔ attribute links, and auto-generated service variants.
- Variant exclusions, configuration rules with typed fields and price extras, and per-service support info / SLA.

### Service request lifecycle

- Draft → New → In Progress → Completed / Cancelled with an event timeline.
- Multi-currency pricing breakdown: base price, variant price, attribute extras, configuration charges, discounts, total.
- Contacts, requested-by, required date, preferred window, scope mode, deployment and delivery summary.
- Line items, configuration selections and add-ons persisted in dedicated tables.
- Assign to a person or team; open a help desk ticket directly from a request.

### Help desk

- Ticket types, categories, priorities, statuses, SLA due dates and resolution summaries.
- Conversation thread with internal-only notes.
- Ticket ↔ ticket relations and cross-entity tags.
- Status/priority/filter/search across table, list, card and board views.

### Administration & governance

- Roles, permissions and role ↔ permission assignment endpoints.
- Password hashing helpers and a login endpoint (authentication middleware is still on the roadmap).
- Audit log API filterable by user, resource and action.
- Entity tags, retention accounts and business branches.

### Interface details

- Glass surfaces with light/dark/system theme resolution.
- Reusable `PageHeader`, `DataTable`, `ListView`, `CardGridView`, `Modal`, `Form`, `Badge`, `Tabs`, `Pagination`, `Skeleton`, `EmptyState`, `StatCard` and `ViewSwitcher` primitives.
- Modals become bottom sheets on mobile; sidebar collapses; persistent bottom nav on small screens.
- Reduced-motion support and focus-visible rings.

---

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Framework | Next.js 16 (App Router, Turbopack) | File-based routing, server routes, fast dev loop |
| UI | React 19 + TypeScript 5 | Typed components and hooks |
| Styling | Tailwind CSS 4 + custom glass design system | Utility-first styling with theme tokens |
| Client state | React Context (`ERPProvider`) | Profile/module/theme state with persistence |
| Data access | `better-sqlite3` + Drizzle ORM + server repositories | Zero-service local database, direct SQL where useful |
| Validation | Zod 4 | Shared input schemas for all mutation endpoints |
| Forms | React Hook Form + resolvers | Complex create/edit modals |
| Data display | TanStack Table, Recharts | Sortable tables and charts |
| Icons / feedback | Lucide, Sonner | Consistent iconography and toasts |

---

## Getting started

```bash
# 1. Install
npm ci

# 2. (Optional) load realistic demo data — businesses, services, requests, tickets
npm run db:seed

# 3. Start the dev server
npm run dev
```

Open **http://localhost:3000**. The database is created automatically at `data/app.db` (override with `DATABASE_PATH=/path/to/app.db`).

> The screenshots above were captured from a freshly seeded database. Without `npm run db:seed`, the app starts with empty-state screens.

### Scripts

| Script | Description |
|---|---|
| `npm run dev` | Start Next.js in development mode |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | ESLint check |
| `npm run db:seed` | Populate demo businesses, people, services, requests and tickets |

---

## Project structure

```text
universal-erp/
├── scripts/
│   └── seed.ts                 # Demo data
├── src/
│   ├── app/
│   │   ├── api/                # REST routes (CRUD, auth, roles, audit, tags…)
│   │   ├── attributes/         # Attribute administration
│   │   ├── businesses/         # Accounts, contacts, branches
│   │   ├── categories/         # Service categories
│   │   ├── config-rules/       # Service configuration fields
│   │   ├── people/             # Team directory
│   │   ├── requests/           # Request list, create, detail
│   │   ├── services/           # Catalogue, create, detail
│   │   ├── tags/               # Tag management
│   │   ├── tickets/            # Help desk list, create, detail
│   │   ├── variants/           # Variant administration
│   │   ├── layout.tsx          # Shell, ERPProvider, theme
│   │   └── page.tsx            # Dashboard
│   ├── components/
│   │   ├── AppShell.tsx        # Sidebar, top bar, mobile nav
│   │   └── ui/                 # Reusable design-system primitives
│   └── lib/
│       ├── businessModules.ts  # Module registry + business profiles
│       ├── erpContext.tsx      # Profile/module/toast state
│       ├── db.ts               # SQLite schema + migrations + hashing helpers
│       ├── validation.ts       # Zod schemas
│       └── server/             # Typed repositories per entity
├── docs/screenshots/           # Images used in this README
└── MIGRATION_PARITY_PLAN.md    # Detailed parity tracker vs. zainpreneur-v2
```

### Data model (highlights)

`people`, `businesses`, `business_contacts`, `business_branches`, `service_categories`, `services`, `attributes`, `attribute_values`, `service_attributes`, `service_variants`, `variant_values`, `variant_exclusions`, `configuration_rules`, `support_info`, `service_requests`, `request_line_items`, `request_configuration`, `request_addons`, `request_events`, `helpdesk_tickets`, `ticket_messages`, `ticket_relations`, `tags`, `entity_tags`, `retention_accounts`, `roles`, `permissions`, `user_roles`, `role_permissions`, `audit_logs`.

---

## API surface

All CRUD entities expose `GET` (list / by id), `POST`, `PUT` and `DELETE` under `/api/*`, with Zod validation on writes. Notable additions:

- `POST /api/auth/login` — email/password lookup with hashed password verification.
- `GET /api/audit-logs` — filter by `userId`, `resource`, `action`, `page`, `limit`.
- `GET|PUT /api/roles/[id]/permissions` — assign permissions to a role.
- `GET|POST /api/entity-tags`, `/api/ticket-relations`, `/api/tickets/[id]/messages`.
- `GET /api/requests?search=&status=` and `GET /api/tickets?search=&status=`.

---

## Roadmap & parity

Ported from `zainpreneur-v2` (Service Request module) with a documented parity plan in [`MIGRATION_PARITY_PLAN.md`](MIGRATION_PARITY_PLAN.md).

**Done**

- ✅ Schema, repositories, types and APIs for all core entities
- ✅ Full CRUD UI for 12 modules
- ✅ Glassmorphism design system across every page
- ✅ Multi-view data displays and mobile layouts
- ✅ zod validation, audit log and role/permission scaffolding
- ✅ Lint-clean source

**Next**

- 🟡 Automated unit + E2E test suite
- 🟡 Production-build environment fix
- 🟡 Request wizard steps, workforce/resource planning and remaining v2 parity fields
- 🟡 Authentication middleware before public exposure
- 🟡 `npm run verify:all` (lint + typecheck + tests + build)

---

## Contributing

1. Fork the repo and create a branch.
2. Pick **one entity per PR** (see the working method in `MIGRATION_PARITY_PLAN.md`): schema migration → repository → API validation → UI → lint.
3. Run `npm run lint` and smoke-test the affected screens.
4. Open a PR describing the behaviour you changed and include a screenshot for UI work.

---

## License

No license file is currently published in this repository. Treat the code as the author's work and contact [Zainpreneur](https://github.com/Zainpreneur) before reuse.

---

<div align="center">

Built by **[Zainpreneur](https://github.com/Zainpreneur)** · [Report an issue](https://github.com/Zainpreneur/universal-erp/issues)

</div>
