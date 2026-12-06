# Kalpana Solar — System Architecture

High-level technical overview of the Kalpana Solar platform, module organization, and domain concepts.

---

## 1. System Overview

**Kalpana Solar** is a React + Express + MongoDB web application organized around three operational areas:

- **CRM** — 16-stage solar lead workflow (`Lead` → `Documents Sent`), stage history, notes, customer documents, payments/balances, staff attendance, shop orders, and service complaints
- **Stock & BOM** — Inventory catalog, Load Item Groups (BOM kits), and Purchase / Sales / Expense vouchers
- **Admin & Quotations** — User and permission management, quotation templates, and the Solar Quotation Generator

Unauthenticated visitors are routed to `/login`; authenticated users enter `/crm` with sidebar navigation tailored to their assigned role and permissions. The sidebar **Website** link opens the external company website ([https://kalpanasolar.com/](https://kalpanasolar.com/)).

---

## 2. High-Level Topology

- **Frontend (`frontend/`)**: React 19 SPA built with Vite 8 and Tailwind CSS 3, using React Router for protected module routes and lazy-loaded page chunks (`vendor-react` and `vendor-ui` shared bundles).
- **Backend (`backend/`)**: Express 4 REST API connected to MongoDB via Mongoose 8, with response compression, environment-configured CORS, and centralized error formatting.
- **Media & Notifications**: Cloudinary for customer document/image storage and Nodemailer (SMTP) for transactional notifications.

---

## 3. Repository Structure

```
Kalpana-CRM/
├── README.md
├── env.example
├── start.bat
├── docs/
│   ├── ARCHITECTURE.md
│   └── PROJECT_HISTORY.md
├── backend/
│   ├── package.json
│   ├── .env.example
│   └── src/
│       ├── server.js
│       ├── config/         # Database & Cloudinary setup
│       ├── constants/      # Domain constants (complaint categories)
│       ├── middleware/     # Access guards & file upload handling
│       ├── models/         # Mongoose domain models
│       ├── routes/         # Domain API routers
│       └── utils/          # Pagination, caching, mail, error & lead helpers
└── frontend/
    ├── README.md
    ├── package.json
    ├── .env.example
    ├── vite.config.js
    └── src/
        ├── main.jsx
        ├── App.jsx         # Route definitions & lazy loading
        ├── api/            # HTTP client & credential helpers
        ├── config/         # Environment config (VITE_API_URL)
        ├── constants/      # Complaint categories & bill formatting constants
        ├── context/        # AuthContext & DataCacheContext
        ├── components/     # Layout, Sidebar, ProtectedRoute, modals, pagination
        ├── pages/
        │   ├── auth/       # Login
        │   ├── admin/      # AdminDashboard, AdminQuotations
        │   ├── crm/        # Dashboard, Leads, FirstPaid, PendingBalance, Attendance, Complaints, Orders, Team, Users
        │   └── stock/      # StockDashboard, StockItems, LoadGroups, Vouchers
        └── utils/          # Role labels, receipt printing, session & API error helpers
```

---

## 4. Access Control Model

Access is enforced both on backend route middleware and frontend route guards:

| Role | Scope |
|------|-------|
| `admin` | Full system access, user/permission management, master inventory CRUD, bulk deletes |
| `stock_manager` | Full CRM lead access, read-only team view, stock dashboard and sales vouchers |
| `manager` | Full CRM lead access, stage progression, assignment, read-only team view |
| `user` (Employee) | Assigned leads, payments, documents, and own attendance |

### Per-Employee Capability Toggles
Admins can grant non-admin accounts access to specific operational portals via User Management:
- **Service Complaints access** — Enables access to `/crm/complaints` for assigned tickets
- **Quotation Generator access** — Enables access to `/admin/quotations`

---

## 5. Domain Collections

Ten Mongoose models represent the core business entities:

| Collection | Responsibility |
|------------|----------------|
| `User` | Accounts, roles, employee codes, reward points, active status, capability toggles |
| `Lead` | 16-stage customer pipeline, technical equipment specs, referral name, plant cost, payments, notes, stage history, and 15 customer document slots |
| `Quotation` | Saved solar estimates (`systemDetails`, `paymentSplit`, optional/additional line items, totals) |
| `QuotationTemplate` | Admin-defined reusable quotation templates |
| `StockItem` | Inventory items, units, stock counts, minimum thresholds, and pricing |
| `StockVoucher` | Purchase (`PV-`), Sales (`SV-`), and Expense (`EV-`) vouchers |
| `LoadItemGroup` | Pre-configured solar BOM kits by kW load and system type |
| `Complaint` | Service tickets (`CP-`) across 23 solar issue categories |
| `Order` | Shop order inquiries (`ORD-`) and fulfillment status |
| `Attendance` | Daily employee attendance logs (check-in, check-out, punches) |

### Lead Pipeline Stages (16 Stages)

```
Lead → Calling → Visit → Filing → Loan Filing → Loan Process → Loan Release
  → Installation → Kesco Filing → 30% Applied → Meter Install → Connection
  → Subsidy Apply → 30% Release → Subsidy Release → Documents Sent
```

---

## 6. Core Business Workflows

- **Quotation Generator (`/admin/quotations`)**:
  - Calculates **Base System Cost + Optional/Additional Items = Grand Total**, updating the 70% booking advance and 30% post-installation split automatically.
  - Supports saving to history, WhatsApp/Email sharing, and synchronous browser printing for mobile and desktop PDF export.
- **Payments & Balances (`/crm/first-paid`, `/crm/pending-balance`)**:
  - Tracks installment payments (`cash` / `account`) against lead plant cost and generates printable customer receipts/statements.
- **Inventory & Vouchers (`/stock/*`)**:
  - Purchase and Sales vouchers update item quantities atomically in batch operations; deleting a voucher reverses its stock delta.
- **Customer Documents (`/crm/leads/:id`)**:
  - Supports 15 document categories (KYC, utility bills, geo-tagged installation photos, certificates, agreements, quotations, receipts, and invoices). Images are optimized on upload; PDFs are served via authorized delivery links.
- **Points Gamification**:
  - Advancing a lead awards points based on stage turnaround time and updates the CRM leaderboard.

---

## 7. Environment & Deployment

All environment-specific settings (database connection, signing keys, CORS origins, Cloudinary credentials, SMTP settings, and `VITE_API_URL`) are injected via environment variables. Refer to [`env.example`](../env.example), [`backend/.env.example`](../backend/.env.example), and [`frontend/.env.example`](../frontend/.env.example).

- **Backend**: Run `npm install` and `npm start` inside `backend/`.
- **Frontend**: Run `npm install` and `npm run build` inside `frontend/`, serving `frontend/dist/` with SPA fallback routing (`/* → index.html`).
