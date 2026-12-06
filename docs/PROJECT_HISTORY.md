# Kalpana Solar — Project Changelog & Milestones

Chronological summary of major product features, architectural improvements, and operational fixes in **Kalpana Solar**.

---

## Chronological Milestones

### 1. Initial Foundation & Core Modules (July–August 2026)
- Built the core MERN stack architecture (React + Vite frontend, Express + MongoDB backend) with role-based access control (`Admin`, `Stock Manager`, `Manager`, `Employee`).
- Implemented CRM lead management, team points leaderboard, stock catalog & voucher accounting (`Purchase`, `Sales`, `Expense`), attendance tracking, shop orders, and service complaints.
- Added initial Solar Quotation templates and the `AdminQuotations` builder with history and print views.

### 2. Payments, Documents & Inventory BOMs (September–October 2026)
- Integrated Cloudinary document/image handling for leads and stock items.
- Added **First Paid** and **Pending Balance** CRM modules with payment installment tracking (`cash` / `account`) and printable customer receipts/statements.
- Added **Load Item Groups** (BOM kits) for standardized solar system packages.

### 3. Rebranding & CRM Workflow Expansion (November 2026)
- Completed Kalpana Solar rebranding across CRM, receipts, quotations, and dashboards (`#4758da` brand palette).
- Expanded customer documents from 6 to **15 upload slots** (adding `signature`, `systemGeoTagPhoto`, `inverterGeoTagPhoto`, `dcrCertificate`, `modelAgreement`, `quotation`, `paymentReceipt`, `taxInvoice`, and `miscellaneousPaper`).
- Updated the lead pipeline to **16 stages** (adding `Connection` and `30% Release`, updating `30% Applied` and `Documents Sent`).
- Focused the web application directly on the CRM portal (`/` → `/login` / `/crm`) and redirected the sidebar **Website** link to `https://kalpanasolar.com/`.
- Aligned the Quotation Generator with client requirements (Residential/Commercial & On-Grid/Hybrid/Off-Grid presets, structure/wiring options, company bank/GST details, WhatsApp/Email sharing, and plain-text referral handling on leads).
- Added per-employee **Quotation Generator access** toggles in User Management alongside **Service Complaints access**.

### 4. Production Reliability, Performance & Mobile Fixes (Late November–December 2026)
- **Customer Document Viewing:** Fixed PDF viewing issues by generating signed Cloudinary delivery URLs on upload and retrieval so browser PDF viewers load uploaded documents cleanly.
- **Quotation Mobile Print & Optional Items:** Made optional/additional items render directly on the quotation and contribute to the grand total and 70%/30% split; fixed mobile PDF printing by invoking browser print synchronously inside the tap gesture.
- **User Management & Compatibility:** Fixed modal scrolling on smaller viewports, updated table state in place on edit, and added a fallback hash implementation for non-HTTPS local testing.
- **Performance Tuning:** Added server-side pagination and lean projections on list endpoints, consolidated Vite vendor bundles to reduce chunk request overhead, deferred route preloading until post-login, and added lazy stock picker loading in Quotations.
- **Repository Hygiene:** Removed local setup scripts from Git tracking and updated `.gitignore` rules and project documentation.

---

For high-level setup and module overviews, see [`../README.md`](../README.md) and [`ARCHITECTURE.md`](./ARCHITECTURE.md).
