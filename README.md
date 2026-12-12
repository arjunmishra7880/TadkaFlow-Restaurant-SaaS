# TadkaFlow — White-Label Restaurant QR Ordering & Operations SaaS

**TadkaFlow** is a self-hosted, multi-tenant, white-label restaurant QR menu, ordering, table management, and kitchen operations platform built with **React 19 + TypeScript + Tailwind CSS + Vite** and **Node.js + Express + SQLite + WebSockets**.

---

## Features

### 1. Portal Login & Role-Based Access (`/`, `/auth`)
- Clean **Sign In** portal with a **Portal Access** dropdown:
  - **`Admin`** — Routes to the Restaurant Admin Dashboard (`/dashboard`).
  - **`Super Admin`** — Routes to the Platform Control Tower (`/super-admin`).
- Strict role-mismatch validation and no auto-login bypass.
- Verified custom domains redirect `/` directly to the restaurant's customer QR ordering flow (`/scan`).

### 2. Super Admin Control Tower (`/super-admin`)
- Multi-tenant restaurant creation, editing, suspension/reactivation, plan management, and white-label branding (`brand_bg`, `primary_color`, `secondary_color`, logo, cover image, custom domain & verification toggle).
- Platform analytics backed by SQLite aggregations:
  - KPI cards: **Total Restaurants**, **Active Admins** (count only), **Active Orders**, and **Total Revenue**.
  - **Monthly Orders & Revenue** (6-month chart).
  - **Order Types Distribution** (`Dine-In`, `Takeaway`, `Delivery`).
  - **Refresh Data** control and live WebSocket sync.
- **Platform Audit Logs** (`platform_audit_logs` via `GET /api/super/audit-logs`) recording Super Admin actions with redacted metadata (no passwords, tokens, or PII).

### 3. Restaurant Admin Dashboard (`/dashboard`) & Kitchen Display (`/kitchen`)
- **Overview** — Revenue, orders, active tables, ratings, and live notifications.
- **Floor POS & Seating** — Table management, table PIN locking, transfers, merges, bill closing, and split payments.
- **Live Orders** — Dine-In, Takeaway, and restaurant-managed Delivery fulfillment synced in real time via WebSockets.
- **Service Calls** — Real-time guest waiter/water/bill/cleanup call bell requests handled directly in the Admin Panel.
- **Reservations** — Customer table booking approvals, rejections, and table assignments.
- **Menu & Catalog** — Categories, dishes, availability toggles, size variants, add-ons, and validated local image uploads.
- **QR Studio** — Per-table or single QR generation with bulk download, respecting verified custom domains.
- **Staff & Audit Log**, **Reports & Analytics**, and **Restaurant Settings** (white-label theme colors, UPI ID, GST/service charge, coupons, loyalty, operating hours, takeaway/delivery fees, custom domain status).
- **Kitchen Display System (`/kitchen`)** — Real-time order tickets and status progression.

### 4. White-Label Customer QR Experience (`/scan`, `/menu`, `/reserve`, `/r/:slug/*`)
- Preserves legacy QR routes (`/scan?table=X`, `/r/:slug/scan`).
- Mobile-first digital menu with categories, dietary indicators, variants, add-ons, kitchen notes, cart preview, and live order tracking.
- **Dine-In**, **Takeaway**, and **Delivery** ordering with server-authoritative pricing and idempotency keys.
- **Table Reservations** (`/reserve`, `/r/:slug/reserve`), **Call Staff** bell, digital bill, coupon codes, UPI payment submission, and guest feedback.

---

## Architecture & Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, React Router, Tailwind CSS, Vite, Lucide React |
| Backend | Node.js, Express, WebSockets (`ws`), Multer (local image uploads) |
| Database | SQLite (`node:sqlite`, WAL mode, `PRAGMA foreign_keys = ON`) |
| Shared Math | `shared/billMath.js` (pure ESM paise-precision pricing, fees, discounts, GST, service charge, rounding) |

### Key Project Structure
```text
├── client/                  # React 19 + Vite frontend
│   └── src/
│       ├── components/      # Shared modals, BrandMark, PortalLoginCard, dashboard tabs
│       ├── lib/             # API client, WebSocket hook, billMath wrapper, media helpers
│       └── pages/           # LandingPage, AuthPage, SuperAdminPage, DashboardPage, KitchenPage, MenuPage, ScanPage, ReservePage
├── server/
│   ├── src/
│   │   ├── index.js         # Express REST API, host isolation, SPA serving
│   │   ├── db.js            # SQLite connection, schema helpers, tenant resolution, audit logging
│   │   ├── migrations.js    # Versioned M1 & M2 migrations + rollback & verification
│   │   ├── services.js      # Billing views, reports, floor state, platform overview analytics
│   │   ├── security.js      # Headers/CSP, rate limiting, CSRF origin checks, authoritative line pricing
│   │   ├── auth.js          # Password hashing (scrypt), sessions, table PIN HMAC tokens
│   │   ├── ws.js            # Multi-tenant WebSocket hub
│   │   ├── billMath.js      # Re-export of shared/billMath.js
│   │   └── seed.js          # Starter demo tenants, catalog, and accounts
│   └── tests/
│       └── e2e.test.mjs     # End-to-end API, WS, isolation, billMath, security, and migration/rollback tests
├── shared/
│   ├── billMath.js          # Single source of truth for order/bill calculations
│   └── billMath.d.ts        # TypeScript declarations for shared billMath
└── package.json             # Root scripts
```

---

## Database Highlights (Migrations M1 & M2)
- **Versioned Migrations (`schema_migrations`)** with automatic `.bak` snapshots before persistent schema upgrades.
- **21 normalized tables**, `18` child tables enforcing SQLite `FOREIGN KEY` constraints (`PRAGMA foreign_key_check = 0` violations).
- **`service_units`**: Normalized dining tables, `TAKEAWAY`, and `DELIVERY` operational destinations per restaurant.
- **`order_items`**: Immutable relational line-item snapshots (`item_name_snapshot`, `base_unit_price`, `addons_unit_total`, `unit_price_snapshot`, `selected_variant`, `modifiers_json`, `line_total`) so menu renames, price changes, or deletions never alter historical orders.
- **`platform_audit_logs`**: Redacted Super Admin audit log trail.
- **Custom domain uniqueness** enforced by `idx_restaurants_custom_domain` partial unique index.

---

## Security
- `requireAuth` & `requireSuperAdmin` guards on all `/api/admin/*` and `/api/super/*` endpoints with tenant scoping (`req.restaurantId`).
- Strict `Host`-header tenant resolution (`404` unknown hosts, `403` unverified custom domains and cross-tenant spoofing/login/cancel attempts).
- `httpOnly`, `sameSite: "lax"` session cookies and `scrypt` password hashing.
- CSRF `Origin` validation on mutating authenticated routes (`403 csrf_origin_mismatch`).
- Rate limiting on login attempts (`429`) and public write endpoints (`429` with `Retry-After`).
- Security headers: `Content-Security-Policy`, `Permissions-Policy`, `Cross-Origin-Opener-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy`, and `X-Powered-By` disabled.
- Server-side authoritative pricing via `shared/billMath.js` and image magic-byte upload validation.

---

## Getting Started

### 1. Install Dependencies
```bash
npm install
npm --prefix client install
npm --prefix server install
```

### 2. Build Frontend
```bash
npm run build
```

### 3. Run Production Server
```bash
npm start
```
The app and WebSocket server listen on **http://localhost:4000/** (also `http://127.0.0.1:4000/`).

### 4. Run Automated Tests
```bash
npm test
```

---

## Seeded Local Demo Accounts
Created automatically on first run by [server/src/seed.js](server/src/seed.js):
- **Super Admin** (select **`Super Admin`** in the dropdown): `ADMINCAS` / `ADMINCAS@BROTOCOL2026` *(also `super@qserve.local` / `SuperQServe123!`)*
- **Restaurant Admin** (select **`Admin`** in the dropdown): `owner@qserve.local` / `QServe123!` *(and second tenant `saffron@qserve.local`)*

> Change default credentials before deploying publicly.

---

## Documentation
- [MILESTONE_1_IMPLEMENTATION.md](MILESTONE_1_IMPLEMENTATION.md) · [DOMAIN_ROUTING.md](DOMAIN_ROUTING.md) · [TENANT_ISOLATION.md](TENANT_ISOLATION.md) · [DATABASE_MIGRATION_REPORT.md](DATABASE_MIGRATION_REPORT.md) · [TEST_RESULTS.md](TEST_RESULTS.md)
- [MILESTONE_2_IMPLEMENTATION.md](MILESTONE_2_IMPLEMENTATION.md) · [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) · [DATABASE_MIGRATION_REPORT_M2.md](DATABASE_MIGRATION_REPORT_M2.md) · [BILL_CALCULATION_SPEC.md](BILL_CALCULATION_SPEC.md) · [PLATFORM_AUDIT_LOGS.md](PLATFORM_AUDIT_LOGS.md) · [TEST_RESULTS_M2.md](TEST_RESULTS_M2.md)
