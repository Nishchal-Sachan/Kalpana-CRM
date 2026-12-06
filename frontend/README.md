# Kalpana Solar — Frontend

React 19 + Vite 8 single-page application for the Kalpana Solar CRM, Inventory, and Quotation platform.

## Tech Stack

- **React 19** + **React Router 7**
- **Vite 8** + **Tailwind CSS 3**
- **Axios**, **Lucide React**, **react-hot-toast**

## Environment Setup

Copy `.env.example` to `.env` for local development (or `.env.production` for production builds):

```env
VITE_API_URL=http://localhost:5000/api
```

`VITE_API_URL` is required at build/runtime; never commit `.env` files.

## Available Scripts

```bash
npm install
npm run dev       # Start local development server
npm run build     # Build production bundle into dist/
npm run preview   # Preview built bundle locally
npm run lint      # Run ESLint
```

## Main Folders

- `src/pages/auth/` — Sign-in page
- `src/pages/crm/` — Dashboard, leads, lead detail, payments, attendance, complaints, orders, team, users
- `src/pages/stock/` — Inventory, load groups (BOM), and vouchers
- `src/pages/admin/` — Admin dashboard and solar quotation generator
- `src/components/` — Shared layout, sidebar, route guards, pagination, and printable modals
- `src/context/` — Application auth and client-side data state
