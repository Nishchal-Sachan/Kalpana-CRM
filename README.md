# Kalpana Solar

**Operations platform for solar installation businesses.**

Kalpana Solar brings CRM, lead tracking, customer payments & balance monitoring, document management, quotation generation, inventory & voucher control, staff attendance, shop orders, and service complaints into a single web application.

| | |
|---|---|
| **Architecture** | React SPA (Vite) + Express REST API + MongoDB |
| **External Website** | [https://kalpanasolar.com/](https://kalpanasolar.com/) |
| **Documentation** | [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) · [`docs/PROJECT_HISTORY.md`](docs/PROJECT_HISTORY.md) |

---

## Key Capabilities

- **16-Stage Solar Pipeline** — Track leads from initial inquiry through filing, loan processing, installation, KESCO/subsidy steps, and final completion (`Lead` → `Documents Sent`).
- **Customer Payments & Ledgers** — Record payments, monitor **First Paid** and **Pending Balance** accounts, and print payment receipts/statements.
- **Customer Documents** — Manage up to 15 customer document slots per lead (IDs, bills, geo-tagged photos, agreements, invoices, and certificates).
- **Solar Quotation Generator** — Create Residential/Commercial and On-Grid/Hybrid/Off-Grid estimates with optional/additional line items, automatic payment splits, quotation history, PDF printing, and WhatsApp/Email sharing.
- **Inventory & Vouchers** — Manage master stock items, Load Groups (BOM kits), and Purchase / Sales / Expense vouchers with printable bills.
- **Team, Attendance & Support** — Staff attendance tracking, points leaderboard, shop order inquiries, and admin-assigned service complaints.

---

## User Roles & Permissions

Access is controlled by user role plus admin-configurable feature toggles in **User Management**:

| Role | Summary |
|------|---------|
| **Admin** | Full system control, user & permission management, inventory catalog, bulk actions, and admin overview |
| **Stock Manager** | CRM lead visibility, team view, stock dashboard, and inventory/sales voucher operations |
| **Manager** | Full CRM lead visibility, stage progression, lead assignment, and read-only team view |
| **Employee** | Assigned leads, payments, documents, and own attendance; optional Complaints or Quotation access |

> **Per-Employee Toggles:** Admins can grant individual employees access to **Service Complaints** and the **Quotation Generator** from User Management.

---

## Application Modules

### CRM (`/crm/*`)
- **Dashboard (`/crm`)** — Pipeline overview, recent leads, and team leaderboard
- **Leads (`/crm/leads`, `/crm/leads/new`, `/crm/leads/:id`)** — Lead creation, stage transitions, notes, documents, and payments
- **First Paid (`/crm/first-paid`) & Pending Balance (`/crm/pending-balance`)** — Payment tracking and receipt printing
- **Attendance (`/crm/attendance`)** — Staff check-in/out and attendance management
- **Complaints (`/crm/complaints`) & Shop Orders (`/crm/orders`)** — Customer support tickets and order inquiries
- **Users (`/crm/users`) & Team (`/crm/team`)** — Account management and team directory

### Stock (`/stock/*`)
- **Stock Dashboard (`/stock`)** — Inventory valuation and low-stock alerts
- **Inventory (`/stock/items`) & Load Groups (`/stock/groups`)** — Catalog items and solar BOM packages
- **Vouchers (`/stock/voucher/*`, `/stock/vouchers`)** — Purchase, Sales, and Expense vouchers with bill previews

### Admin & Quotations (`/admin/*`)
- **Admin Panel (`/admin`)** — System summary and quotation templates
- **Quotation Generator (`/admin/quotations`)** — Estimate builder, optional/additional items, history, and PDF/share actions

---

## Repository Structure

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
│       ├── config/
│       ├── constants/
│       ├── middleware/
│       ├── models/
│       ├── routes/
│       └── utils/
└── frontend/
    ├── README.md
    ├── package.json
    ├── .env.example
    ├── vite.config.js
    └── src/
        ├── api/
        ├── components/
        ├── config/
        ├── constants/
        ├── context/
        ├── pages/
        └── utils/
```

---

## Getting Started

### Prerequisites

- **Node.js** 18+
- **MongoDB** database
- **Cloudinary** account (for document/image storage)
- **SMTP** credentials (optional, for email notifications)

### Installation & Configuration

```bash
git clone <repository-url>
cd Kalpana-CRM

cd backend  && npm install
cd ../frontend && npm install

cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

Fill in your environment variables in `backend/.env` and `frontend/.env` (see [`env.example`](env.example), [`backend/.env.example`](backend/.env.example), and [`frontend/.env.example`](frontend/.env.example)). Never commit `.env` files.

### Running Locally

```bash
# Terminal 1 — Backend API
cd backend && npm run dev

# Terminal 2 — Frontend App
cd frontend && npm run dev
```

On Windows, `start.bat` launches both servers.

### Production Build

```bash
cd frontend && npm run build
```

Deploy `frontend/dist/` to your static host with SPA fallback routing configured (`/* → index.html`), and run the backend service with `npm start` from `backend/`.

---

## Technology Stack

- **Frontend:** React 19, Vite 8, React Router 7, Tailwind CSS 3, Axios, Lucide React, react-hot-toast
- **Backend:** Node.js, Express 4, Mongoose 8, JWT authentication, compression, Multer, Sharp, Cloudinary, Nodemailer
