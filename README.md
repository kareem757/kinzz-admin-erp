# كنز - الإدارة | Kinz Admin ERP

Cross-platform desktop ERP for a digital marketing agency, built with **Tauri 2**, **React 18**, **TypeScript**, **Tailwind CSS**, and **SQLite** (offline-first local storage). Full **RTL Arabic** UI with the Cairo typeface.

## Features

- **نظرة عامة (Overview)**: KPI cards (revenue, expenses, net profit, active employees), expenses-breakdown doughnut chart, monthly income-vs-expenses line chart, and recent transactions.
- **الموظفين والرواتب (Employees & Salaries)**: employee CRUD, per-month salary payment tracking with year/month period selector.
- **الدخل والإيرادات (Income)**: client income CRUD with paid/pending status filters. Only *paid* incomes feed the accounting summary.
- **المصروفات والمشتريات (Expenses)**: categorized as expenses / purchases / fees with filter tabs.
- **الملخص المحاسبي (Accounting)**: dynamic monthly aggregation per year with annual totals row and **native CSV export** (file save dialog, UTF-8 BOM for Excel Arabic support). Net = Income - (Salaries + Expenses + Purchases + Fees).
- **العملاء المحتملين (Leads)**: pipeline CRUD (new / contacted / negotiation / won / lost).
- **إدارة المستخدمين (Users & RBAC)**: admin-only user management with route guards.

## Roles (RBAC)

| Role | Access |
|---|---|
| `admin` | Full system access |
| `accountant` | Employees, Income, Expenses, Accounting |
| `sales` | Leads only |

## Default login

```
Email:    admin@kinz.sa
Password: admin123
```

> Change this account or add your own users from **إدارة المستخدمين** after first login.

## Prerequisites

- Node.js 18+
- Rust (stable) - install via [rustup](https://rustup.rs)
- Tauri OS prerequisites: see [Tauri prerequisites](https://tauri.app/start/prerequisites/) (WebView2 on Windows, `webkit2gtk` on Linux, Xcode CLT on macOS)

## Run in development

```bash
npm install
npm run tauri dev
```

The SQLite database (`kinz.db`) is created automatically in the app config directory on first launch, with schema migrations and seed data applied.

## Build for production

```bash
# Recommended: generate proper app icons first from a 1024x1024 logo
npx tauri icon path/to/logo.png

npm run tauri build
```

Installers/bundles are produced under `src-tauri/target/release/bundle/`.

> The repository ships with a placeholder `src-tauri/icons/icon.png`. Run `npx tauri icon` before release builds so Windows (.ico) and macOS (.icns) icons are generated.

## Project structure

```
src/                    # React frontend (RTL Arabic)
  components/ui/        # shadcn/ui-style primitives (button, card, dialog, table, ...)
  components/layout/    # Right-side dark sidebar, top header, admin shell
  lib/                  # auth + RBAC, SQLite access layer, Arabic formatters
  pages/                # Overview, Employees, Income, Expenses, Accounting, Leads, Users, Login
src-tauri/              # Rust backend
  migrations/           # SQLite schema + seed data
  capabilities/         # Tauri v2 permissions (sql, dialog, fs)
```

## Data & offline behaviour

- All data persists locally in SQLite via `tauri-plugin-sql` - the app is fully functional offline.
- CSV reports are written to any local path via the native save dialog (`tauri-plugin-dialog` + `tauri-plugin-fs`).
- Native window controls (minimize / maximize / close) use standard OS decorations.
- To add Supabase sync later, mirror the tables in Supabase and add a sync layer around `src/lib/db.ts`.
