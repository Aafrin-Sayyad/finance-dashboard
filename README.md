# FinSight — Finance Dashboard

A clean, interactive finance dashboard built as a single-file React application.

## 🚀 Quick Start

No installation or build step required.

```bash
# Option 1: Just open in browser
open index.html

# Option 2: Serve locally (recommended for full feature support)
npx serve .
# or
python3 -m http.server 8080
```

Then visit `http://localhost:8080` (or whichever port).

---

## 📁 Project Structure

```
finance-dashboard/
└── index.html   # Entire app — HTML + React (via CDN) + Chart.js
```

The app uses:
- **React 18** (via CDN, no build step)
- **Chart.js 4** for visualizations
- **Google Fonts** (Syne, DM Mono, DM Sans)
- **localStorage** for data persistence

---

## ✅ Features

### 1. Dashboard Overview
- **4 summary cards** — Total Balance, Total Income, Total Expenses, Savings Rate
- **Balance Trend** — Line chart showing 6-month running balance
- **Spending Breakdown** — Doughnut chart + animated category bars

### 2. Transactions Section
- Full transaction list with Date, Description, Category, Type, Amount
- **Search** — filter by description or category keyword
- **Filter** — by type (income/expense) and category
- **Sort** — by date, type, or amount (ascending/descending)
- **CSV Export** — download all transactions as a CSV file

### 3. Role-Based UI (RBAC)
Switch roles via the sidebar dropdown:

| Role    | Capabilities                              |
|---------|-------------------------------------------|
| Admin   | View + Add + Edit + Delete transactions   |
| Viewer  | Read-only access, no mutation controls    |

No backend needed — role state is managed entirely on the frontend.

### 4. Insights Section
- **Top Spending Category** with percentage of total
- **Savings Rate** with contextual feedback
- **Average Transaction Size** and most frequent category
- **Monthly Comparison** — March vs February income, expense, net
- **Key Observations** — auto-generated text insights from data

### 5. State Management
All state is managed with React's built-in `useState` and `useEffect`:
- `transactions` — the full dataset, persisted to localStorage
- `role` — current user role (admin/viewer)
- `page` — active navigation tab
- Filter/sort/search state — local to the Transactions component

### 6. Data Persistence
Transactions are saved to **localStorage** automatically. Changes survive page refreshes.

---

## 🎨 Design Decisions

- **Aesthetic**: Dark, refined, financial-grade UI — not flashy, just clear
- **Typography**: Syne (headings) + DM Mono (numbers/code) + DM Sans (body)
- **Color system**: CSS variables for consistent theming
- **Responsive**: Works on mobile, tablet, and desktop (sidebar collapses on mobile)

---

## 🧪 Mock Data

20 pre-seeded transactions across March and February 2026, covering:
- Housing, Food, Transport, Entertainment, Healthcare, Shopping
- Salary, Freelance, Investment income

All data is editable via the Admin role.

---

## 💡 Assumptions Made

1. "Balance" starts at a $8,000 seed and is computed from transaction history
2. Insights compare only the two most recent months (Feb & Mar 2026)
3. Role switching is a frontend demo — no auth layer
4. Single-file approach chosen for zero-dependency portability

---

## 📦 Optional Enhancements Included

- ✅ Data persistence via localStorage
- ✅ CSV export
- ✅ Animations and transitions (cards, modal slide-up, bar animations)
- ✅ Empty state handling
- ✅ Responsive / mobile layout
