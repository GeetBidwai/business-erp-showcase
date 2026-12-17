# Bidwai Centering Plates — Rental & Yard Operations PWA

A mobile-first Progressive Web App (PWA) built to manage centering and shuttering plate yard inventory, contractor site dispatches, partial batch returns, pro-rata daily rental billing, and contractor payment ledgers[cite: 44, 45].

> **Repository Notice:** Production source code, deployment configurations, and live databases are maintained in a separate private repository to protect business operations and proprietary data. This repository serves as an architectural case study, feature breakdown, and UI showcase.

---

## Core Operational Problems Solved

* **Pro-Rata Centering Plate Rental Ledger:** Replaces manual paper registers with automated daily and monthly pro-rata rent calculation across **New Plates** (₹40/month) and **Old Plates** (₹30/month), handling partial batch returns, damaged plate deductions, and live accrued site rent.
* **Immutable Dispatch & Return History:** Records every outward challan and inward partial return as a timestamped append-only entry, eliminating contractor disputes over issued versus returned plate counts.
* **Visual Proof & Operator Audit Trail:** Captures loaded vehicle (tempo) photos, receiver signatures, and physical bill receipts directly from mobile browsers with automatic cloud media cleanup on record deletion, alongside operator attribution tags (`~GB`, `~VB`, `~AB`) on every entry.
* **One-Tap WhatsApp Statements & Receipts:** Generates itemized active plate counts, date-wise dispatch logs, and net unpaid balances formatted in English or Marathi for instant WhatsApp sharing.
* **Bilingual Mobile-First UX:** Built with a custom English and Marathi (`मराठी`) localization engine and offline service worker caching so operators can log dispatches and check yard stock reliably on-site[cite: 44, 45].

---

## Architecture & Tech Stack

| Layer | Technologies | Key Responsibilities |
| :--- | :--- | :--- |
| **Frontend (PWA)** | React 19, Vite, React Router, Axios, Custom i18n Context | Mobile-first responsive UI, bilingual toggle (`EN` / `मराठी`), offline status detection, full-screen proof lightbox |
| **Backend API** | Django 6, Django REST Framework, SimpleJWT | RESTful endpoints, atomic yard stock transactions, custom username/phone authentication backend |
| **Database & Media** | PostgreSQL, Cloudinary, WhiteNoise | Relational ledger storage, automated image optimization and lifecycle cleanup via Django signals |
| **Deployment** | Vercel & Render | Separated frontend PWA hosting and containerized backend API with environment-driven configuration[cite: 44, 45] |

---

## Architecture & Schema Documentation

* [System Architecture](docs/architecture.md) — Frontend PWA, Django REST API, JWT auth, and Cloudinary media lifecycle
* [Database Schema](docs/database-schema.md) — Relational models, atomic yard stock locks, and pro-rata billing rules

---

## Key Engineering Highlights

### 1. Atomic Yard Inventory & Partial Batch Return Engine
Outward dispatches and inward partial returns execute inside database transactions (`@transaction.atomic`):
* **Outward Dispatch:** Validates available yard stock (`remaining_bags`), supports issuing New Plates, Old Plates, or mixed batches in a single workflow, and deducts yard inventory atomically.
* **Two-Step Partial Batch Returns:** Filters active contractors first and lists only that contractor's open batches sorted oldest-first, locking in exact rent per returned batch based on elapsed days while live rent continues accruing on plates remaining on-site.
* **Damage Isolation & Lifecycle Signals:** Damaged or bent plates (`damaged_count`) are excluded from restockable yard stock, and `pre_delete` / `post_delete` signals restore unreturned yard stock if a contractor is removed and purge orphaned cloud media files automatically[cite: 44, 45].

### 2. Contractor Finance & Settlement Ledger
* **Paid vs. Unpaid Tracking:** Tracks cumulative accrued rent against recorded payments (`Cash`, `UPI`, `Bank Transfer`) to compute each contractor's live net unpaid balance (`Total Rent - Total Paid`).
* **Physical Bill Archive:** Stores dated photos of handwritten or printed bills alongside digital dispatch proofs per contractor[cite: 45].

### 3. Security & Access Control
* **Allowlist-Only Authentication:** Public self-registration is disabled; access is restricted to authorized operator accounts via 24-hour JWT bearer sessions[cite: 46].
* **Zero-Cost OTP Password Recovery:** Time-bound, single-use 6-digit OTP verification workflow paired with a WhatsApp relay link for credential recovery.
* **Environment Isolation:** Zero credentials, connection strings, or PII stored in version control; all secrets are injected via runtime environment variables[cite: 46, 48].

---

## Screenshots

### Login & Contractor Finances
![Login & Contractor Finances](screenshots/01-login-and-finances.png)

### Yard Dashboard & Outward Plate Dispatch (EN / मराठी)
![Yard Dashboard & Outward Plate Dispatch](screenshots/03-dashboard-and-dispatch.png)

### Partial Batch Returns & Contractor Onboarding (EN / मराठी)
![Partial Batch Returns & Contractor Onboarding](screenshots/02-returns-and-contractors.png)
---

## Local Development Overview

1. **Backend:** Python 3.12+, Django 6, Django REST Framework — uses SQLite automatically when `DATABASE_URL` is unset and PostgreSQL in production[cite: 46, 47].
2. **Frontend:** Node.js 20+, React 19, Vite — connects to the REST API via `VITE_API_BASE_URL` and compiles as an installable PWA[cite: 44, 45].

