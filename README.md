# SnackFlow — Order-to-Audit Management System

A full-stack prototype for a small packaged South Indian snacks manufacturer. It connects field sales, GST invoicing, dispatch, purchases, BOM-based production, stock movements, payments and audit reports.

## Stack
- React + Vite frontend
- Node.js + Express API
- SQLite (`better-sqlite3`) database
- JWT authentication with role checks
- PDFKit invoice generation
- CSV sales-register export

This stack is intentionally lightweight and can run locally on a modest laptop. SQLite is suitable for a single-factory prototype; a production multi-user deployment should move to PostgreSQL and add backups and stronger operational controls.

## Run locally
Requires Node.js 18 or newer and npm.

```bash
npm install
npm run dev
```

Open http://localhost:5173. The API runs on http://localhost:5000.

For a production build:

```bash
npm run build
npm start
```

The Express server serves the generated `dist` folder. Database and seed data are created automatically at `server/data/snackflow.sqlite`.

## Demo logins
All demo accounts use password `SnackFlow@123`.

| Role | Username |
|---|---|
| Owner | `owner` |
| Salesman A | `salesA` |
| Salesman B | `salesB` |
| Factory admin | `admin` |
| Production supervisor | `production` |
| Auditor | `auditor` |

Change the JWT secret using `JWT_SECRET` before any deployment. Demo credentials must also be changed before external use.

## Benchmark walkthrough
1. Sign in as admin and open **Purchases**. Record 60 kg Flour at ₹45/kg.
2. Open **Production**. The benchmark BOM values are prefilled: flour 40 kg, oil 10.5 L, spice 1.2 kg, pouches 194 pieces (188 good + 6 damaged), cartons 9. Record 188 good packets, 6 damaged, labour ₹1,200 and utilities ₹600. Post the run.
3. Check Inventory: flour 120 kg, oil 19.5 L, spice 3.8 kg, pouches 306, cartons 21, finished murukku 238 packets.
4. Sign in as `salesA` (or remain admin), create Retailer A order for 150 Murukku 200 g packets.
5. Admin approves, creates invoice and dispatches. Tamil Nadu supply uses CGST 2.5% + SGST 2.5%; invoice total ₹7,875. Finished stock becomes 88 packets.
6. Sign in as `salesB` and create Distributor B order for 120 packets. Admin approval is blocked with a 32-packet shortage.
7. In Payments, record ₹4,000 against Retailer A's invoice. Outstanding becomes ₹3,875.
8. Reports contains sales, purchases, stock, production and receivables. Export the sales register CSV.

## Benchmark calculations and assumptions
- Stock is ledger-derived: opening + receipts + production output − production issues − dispatches.
- Flour: 100 + 60 − 40 = 120 kg.
- Oil: 30 − 10.5 = 19.5 L.
- Spice: 5 − 1.2 = 3.8 kg.
- Pouches: 500 − 194 = 306 pieces. The 194 actual issues include 188 good packs and 6 damaged pouches.
- Cartons: 30 − 9 = 21 pieces.
- Finished murukku: 50 + 188 − 150 = 88 packets after dispatch.
- Yield variance: (188 − 200) / 200 = −6%, outside the 3% tolerance.
- Oil consumption variance: (10.5 − 10) / 10 = +5%, outside the 3% tolerance.
- Invoice: taxable ₹7,500; CGST ₹187.50; SGST ₹187.50; total ₹7,875.
- Outstanding: ₹7,875 − ₹4,000 = ₹3,875.
- Flour purchase is valued at ₹45/kg. The prototype stores weighted-average receipt valuation for inventory materials. The production form uses the benchmark's stated purchase rate for flour and master rates for the other materials.
- Run material cost = (40×₹45) + (10.5×₹140) + (1.2×₹200) + (194×₹2.50) + (9×₹15) = ₹4,665.
- Labour + gas/power = ₹1,800. Total run cost = ₹6,465. Cost per good packet = ₹6,465 / 188 = approximately ₹34.39.
- This is a prototype invoice for the exercise. Confirm current GST statutory rules, HSN applicability, invoice series and tax treatment with a qualified accountant before commercial use.

## Features mapped to the brief

### Must-have
- Login and role-based navigation for salesman, admin, production, owner and auditor
- Customer, product, raw-material and BOM masters (seeded)
- Mobile-friendly order entry and admin approval
- PDF GST invoice with intrastate CGST/SGST and interstate IGST logic
- BOM production run that posts raw-material issues and finished output
- Planned vs actual input values and yield variance
- Ledger-based inventory summary
- Sales register and CSV export

### Should-have
- Purchase receipt and supplier field
- Payments and invoice-level outstanding
- Cost per packet including labour and utilities
- Audit report screens
- Owner dashboard and low-stock status indicators

### Stretch / known gaps
- Offline order queue and automatic sync are not implemented.
- Batch/expiry and FEFO are not implemented.
- Tally XML, e-Invoice and e-Way Bill integrations are not implemented.
- Tamil UI, GPS route logging and automated production planning are not implemented.
- Excel export is CSV (Excel-compatible), not a formatted XLSX workbook.
- The auditor role is read-only at the UI/API level for operational transactions, but report endpoints are prototype-grade.
- Invoice cancellation/credit-note workflow and full immutable edit history need further hardening.
- Production BOM values are seeded for Murukku 200 g. Production input rows are captured per run; a full BOM versioning editor is future work.

## Important prototype limitations
This is a working internship prototype, not a production-ready ERP or a certified GST/accounting package. Before real deployment, add request validation, CSRF strategy if cookie auth is introduced, rate limiting, secure secret management, database backups, migration tooling, transaction tests, stricter authorization, pagination, and deployment monitoring.
