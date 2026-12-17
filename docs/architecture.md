# System Architecture — Bidwai Centering Plates Management System

## 1. High-Level Overview

The **Bidwai Centering Plates** system is a mobile-first **Progressive Web App (PWA)** engineered to manage shuttering/centering plate inventory, contractor site dispatches, partial batch returns, pro-rata daily rental billing, and contractor payments from a single unified platform[cite: 44, 45].

Designed specifically for on-site and yard operations, the application replaces error-prone manual registers with an **immutable append-only rental ledger**, automated daily/monthly rent calculations, photo proof capture via mobile cameras, and bilingual **English / Marathi (`मराठी`)** statements shareable directly over WhatsApp[cite: 44, 45].

---

## 2. System Topology

```text
+-----------------------------------------------------------------------+
|                        Client Tier (Mobile / Desktop)                 |
|   React 19 + Vite PWA • Service Worker Caching • EN/मराठी i18n Engine  |
+-----------------------------------+-----------------------------------+
                                    | HTTPS / REST API (JSON + Multipart)
                                    | Authorization: Bearer <JWT>
                                    v
+-----------------------------------------------------------------------+
|                     Application Tier (Django 6 + DRF)                 |
|  +---------------+  +---------------+  +------------+  +-----------+  |
|  |   accounts    |  |   customers   |  | inventory  |  |   sales   |  |
|  | (Auth & OTP)  |  | (Contractors) |  |  (Plates)  |  | (Rentals) |  |
|  +---------------+  +---------------+  +------------+  +-----------+  |
+-----------------+-----------------------------------+-----------------+
                  |                                   |
                  v                                   v
+-----------------------------------+ +---------------------------------+
|   Data Tier (Neon PostgreSQL)     | |   Media Tier (Cloudinary CDN)   |
|  • Relational Ledger & Audit Log  | |  • Tempo & Signature Photos     |
|  • Atomic Yard Stock Locks        | |  • Automated Signal Cleanup     |
+-----------------------------------+ +---------------------------------+
```

---

## 3. Technology Stack

| Layer | Technologies | Architectural Role |
| :--- | :--- | :--- |
| **Frontend PWA** | React 19, Vite, `vite-plugin-pwa`, React Router, Axios | Installable home-screen PWA, offline network detection, responsive sidebar/bottom-tab layout (`Dashboard`, `Finances`, `Settings`), full-screen proof lightbox |
| **Localization** | Custom React `LanguageContext` (`en.json` / `mr.json`) | Instant runtime switching between **English** and **Marathi (`मराठी`)** across UI controls, contractor ledgers, and formatted WhatsApp statements |
| **Backend API** | Django 6.0, Django REST Framework, `djangorestframework-simplejwt` | Stateless REST endpoints, nested contractor ledger serialization, database-level atomic transactions, custom authentication backend |
| **Database** | PostgreSQL on Neon (Production) / SQLite (Local Dev) | Environment-driven `dj-database-url` configuration with strict relational integrity across dispatches, returns, and payments |
| **Media & Assets** | Cloudinary (`django-cloudinary-storage`), Pillow, WhiteNoise | Persistent cloud storage for mobile camera uploads (loaded tempo photos, signed challan receipts, physical bill photos) with static asset compression |
| **Hosting** | Vercel (Frontend) & Render (Backend) | Decoupled CI/CD pipelines with environment-injected secrets and CORS allowlisting |

---

## 4. Core Architectural Pillars

### A. Functional Domain Separation
Backend Django apps are organized by **business capability** (`accounts`, `businesses`, `customers`, `inventory`, `sales`) and scoped cleanly to the **Bidwai Centering** workspace (`business_type="centering"`)[cite: 44, 45]:
* **Contractor Directory (`customers`):** Stores contractor profiles, mobile numbers, site addresses, and active plate holdings[cite: 44, 45].
* **Yard Stock Inventory (`inventory`):** Tracks total owned stock (`opening_stock`) and available yard stock (`remaining_bags`) for **New Plates** (₹40/month) and **Old Plates** (₹30/month)[cite: 44].
* **Rental & Finance Ledger (`sales`):** Manages outward dispatches (`RentalDispatch`), inward batch returns (`RentalReturn`), contractor rent payments (`ContractorPayment`), and physical bill photos (`ContractorBillPhoto`)[cite: 44, 45].

### B. Atomic Yard Stock & Pro-Rata Billing Engine
* **Concurrency & Stock Integrity:** Outward dispatches, dispatch edits, and partial batch returns execute inside `@transaction.atomic` blocks[cite: 45]. Issuing plates validates available yard stock before deducting quantities; logging returns restores undamaged plates (`quantity_returned - damaged_count`) while isolating bent or broken units[cite: 44, 45].
* **Immutable Ledger & Pro-Rata Daily Math:** Dispatches and returns are recorded as timestamped historical events[cite: 44]. Rent accrues on a pro-rata daily basis ($\text{Monthly Rate} \div 30$ — ₹1.333/day for New Plates and ₹1.00/day for Old Plates), locking in exact rent on returned batches while computing live running rent on plates remaining at the site[cite: 44, 45].
* **Account Settlement & Lifecycle Signals:** Tracks cumulative rent against payments (`Net Unpaid = Total Rent - Total Paid`) and automatically marks accounts settled once all plates are returned and unpaid dues reach ₹0.00[cite: 45]. Django `pre_delete`, `post_delete`, and `pre_save` signals restore unreturned yard stock if a contractor is deleted and purge orphaned proof photos from Cloudinary[cite: 45].

### C. Security, Access Control & Operator Attribution
* **Allowlist-Only Authentication:** Public self-registration is disabled[cite: 46]. Only pre-provisioned operator accounts (`GB0407`, `VB`, `AB`) can authenticate using either their username or 10-digit mobile number via a custom `UsernameOrPhoneBackend`[cite: 46].
* **24-Hour JWT Sessions:** Configured with 24-hour access token lifetimes so yard and site operators remain authenticated throughout a full workday without repeated logins.
* **Zero-Cost OTP Password Recovery:** Password resets generate a time-bound, single-use 6-digit OTP paired with a pre-formatted WhatsApp relay link (`wa.me`), eliminating third-party SMS gateway fees.
* **Operator Audit Signatures:** Every dispatch, return, and payment stamps the authenticated operator's signature tag (`~GB`, `~VB`, `~AB`) for transparent accountability[cite: 45].

### D. Field-First Mobile UX & Offline Resilience
* **PWA & Service Worker:** Pre-caches the application shell and static assets so the interface loads reliably on low-signal construction sites, displaying a live offline status banner when connectivity drops.
* **Two-Step Return Workflow:** Filters active contractors first and lists only that contractor's open batches sorted oldest-first, preventing selection errors during busy yard unloads[cite: 45].
* **Double-Submit Protection:** All mutation forms enforce `submitting` state locks to prevent duplicate entries on unstable cellular networks[cite: 45].
* **One-Tap WhatsApp Statements:** Synthesizes active plate holdings, date-wise dispatch logs, and net unpaid balances into localized English or Marathi summaries ready to share via WhatsApp[cite: 45].