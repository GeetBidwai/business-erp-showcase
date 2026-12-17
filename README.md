# Business ERP Showcase — Multi-Vertical Operations & Rental PWA

A mobile-first Progressive Web App (PWA) designed to unify inventory tracking, time-based equipment rental billing, and contractor financial ledgers across three distinct operational verticals—**Construction Equipment Rentals**, **Wholesale & Retail Trading**, and **Scrap & Material Recovery**.

> **Repository Notice:** Production source code, deployment configurations, and live databases are maintained in a separate private repository to protect business operations and proprietary data. This repository serves as an architectural case study, feature breakdown, and UI showcase.

---

## Core Operational Problems Solved

* **Pro-Rata Equipment Rental Ledger:** Replaces manual paper registers with automated daily and monthly pro-rata rent calculation across multiple equipment tiers, handling partial batch returns, damaged item deductions, and live accrued site rent.
* **Multi-Vertical Data Isolation:** Partitions retail unit/weight-based sales from time-based equipment dispatches within a single relational database using workspace-level tenant isolation.
* **Visual Proof & Audit Trail:** Captures dispatch vehicle photos, receiver signatures, and bill receipts directly from mobile browsers with automatic cloud media cleanup on record deletion, alongside operator attribution tags on every transaction.
* **One-Tap Statement & Receipt Generation:** Generates itemized rental balances, active equipment counts, and payment confirmations formatted for instant mobile messaging.
* **Bilingual Mobile-First UX:** Built with a custom English and Marathi (`मराठी`) localization engine and offline caching so field staff can log dispatches and check yard stock seamlessly on mobile devices.

---

## Architecture & Tech Stack

| Layer | Technologies | Key Responsibilities |
| :--- | :--- | :--- |
| **Frontend (PWA)** | React 19, Vite, React Router, Axios, Custom i18n Context | Mobile-first responsive UI, bilingual toggle (`EN` / `मराठी`), offline status detection, full-screen media lightbox |
| **Backend API** | Django 6, Django REST Framework, SimpleJWT | RESTful endpoints, atomic stock transactions, custom username/phone authentication backend |
| **Database & Media** | PostgreSQL, Cloudinary, WhiteNoise | Relational ledger storage, automated image optimization and lifecycle cleanup via Django signals |
| **Deployment** | Vercel & Render | Separated frontend PWA hosting and containerized backend API with environment-driven configuration |

---

## Key Engineering Highlights

### 1. Atomic Inventory & Batch Return Engine
Equipment dispatches and partial returns execute inside database transactions (`@transaction.atomic`):
* **Outward Dispatch:** Validates available yard stock, supports mixed equipment tiers in a single transaction, and deducts inventory atomically.
* **Partial Batch Returns:** Contractors frequently return equipment in multiple phases. Rent is calculated per returned batch based on exact elapsed days while live rent continues accruing on remaining items on-site.
* **Damage & Lifecycle Signals:** Damaged items are logged separately from restockable yard inventory, and `pre_delete` / `post_delete` signals ensure unreturned stock is reconciled and orphaned cloud media files are purged automatically.

### 2. Multi-Vertical Workspace Architecture
* **Trading Module:** Tracks bulk and loose inventory (by bag/weight), supplier balances, walk-in and account sales, and automated profit margins.
* **Equipment Rental Module:** Manages contractor accounts, active site holdings, pro-rata rent accrual, and settlement ledgers.
* **Recovery / Scrap Module:** Modular workspace scaffolded into the shared routing and authentication layer.

### 3. Security & Access Control
* **Allowlist-Only Authentication:** Public self-registration is disabled; access is restricted to authorized operator accounts via JWT bearer tokens.
* **Zero-Cost OTP Password Reset:** Time-bound, single-use 6-digit OTP verification workflow for credential recovery.
* **Environment Isolation:** Zero credentials, connection strings, or PII stored in version control; all secrets are injected via runtime environment variables.

---

## Screenshots

*UI screenshots using anonymized sample data will be added here soon:*

* `01-login-bilingual.png` — Frosted-glass bilingual login & OTP recovery screen
* `02-yard-dashboard.png` — Live yard inventory KPIs, settled revenue summary, and quick dispatch/return actions
* `03-contractor-ledger.png` — Expandable contractor ledger with pro-rata batch rent breakdown and photo proof thumbnails
* `04-finances-wallet.png` — Contractor payment tracking, unpaid balance summary, and itemized statement preview

---

## Local Development Overview

1. **Backend:** Python 3.12+, Django 6, Django REST Framework — uses SQLite automatically when `DATABASE_URL` is unset and PostgreSQL in production.
2. **Frontend:** Node.js 20+, React 19, Vite — connects to the REST API via `VITE_API_BASE_URL` and compiles as an installable PWA.