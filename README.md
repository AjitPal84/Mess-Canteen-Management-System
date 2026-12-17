# CampusBite — Mess & Canteen Management System

![Version](https://img.shields.io/badge/version-2.4.1-EA580C?style=flat-square)
![Status](https://img.shields.io/badge/status-In%20Active%20Development-F59E0B?style=flat-square)
![Frontend](https://img.shields.io/badge/frontend-React%2018%20%2B%20Vite%20%2B%20Tailwind-3B82F6?style=flat-square)
![Backend](https://img.shields.io/badge/backend-Node.js%20%2B%20Express%20%2B%20JWT-16A34A?style=flat-square)
![Database](https://img.shields.io/badge/database-MongoDB%20%7C%20JSON%20Fallback-047857?style=flat-square)
![Theme](https://img.shields.io/badge/default%20theme-Light%20Mode-F3F4F6?style=flat-square)
![Currency](https://img.shields.io/badge/currency-INR%20(%E2%82%B9)-0F766E?style=flat-square)

**CampusBite** is a full-stack campus dining management platform designed to replace manual mess registers, paper meal tokens, and cash-based queues with automated QR meal attendance, cashless canteen pre-ordering, advance meal opt-outs and leave rebates, real-time inventory control, official circular notices, analytics, and grievance tracking.

---

## Table of Contents

1. [Project Goals & Target KPIs](#1-project-goals--target-kpis)
2. [Current Build Status](#2-current-build-status)
3. [Design System & Theme Tokens](#3-design-system--theme-tokens)
4. [Authentication & Multi-Role Registration](#4-authentication--multi-role-registration)
5. [Student / Employee Portal (10 Pages)](#5-student--employee-portal-10-pages)
6. [Staff & Kitchen Counter Portal (6 Pages)](#6-staff--kitchen-counter-portal-6-pages)
7. [Admin / Manager Portal (10 Pages)](#7-admin--manager-portal-10-pages)
8. [Official Notices & Circulars System](#8-official-notices--circulars-system)
9. [Architecture & Tech Stack](#9-architecture--tech-stack)
10. [Folder Structure](#10-folder-structure)
11. [REST API Reference](#11-rest-api-reference)
12. [Pre-Seeded Demo Data & Credentials](#12-pre-seeded-demo-data--credentials)
13. [Local Setup & Run Guide](#13-local-setup--run-guide)
14. [Deployment Notes (Vercel & MongoDB)](#14-deployment-notes-vercel--mongodb)
15. [Screenshots](#15-screenshots)
16. [Known Issues & Next-Pass Checklist](#16-known-issues--next-pass-checklist)
17. [Author & License](#17-author--license)

---

## 1. Project Goals & Target KPIs

### Core Goal
Build a centralized, automated digital platform that replaces manual registers, paper coupon books, and cash transactions with seamless **meal tracking, inventory control, billing, notices, and feedback management**.

### Detailed Objectives
- **Operational & Administrative:** Eliminate manual paperwork, prevent proxy/duplicate meal entry via QR scanning, cut food waste through advance meal opt-outs and leaves, and automate monthly fee/rebate calculations.
- **Inventory & Financial:** Track raw materials in real time with low-stock alerts, log vendor invoices and daily grocery expenses to compute exact **cost per plate**, enable cashless prepaid wallet / UPI mock transactions, and generate daily/weekly/monthly P&L reports.
- **User Experience:** Enable zero-wait canteen pre-ordering with live digital token tracking, transparent weekly menus with nutrition/allergen details, a self-service billing/leave portal, and an instant meal rating & grievance loop.
- **Security & Scalability:** Enforce strict Role-Based Access Control (RBAC) across `student`, `staff`, and `admin`, maintain timestamped audit logs for critical actions, and handle peak lunch/dinner rush windows smoothly.

### Target Measurable Outcomes (KPIs)
| Metric | Target |
| --- | --- |
| Average entry/pickup queue time reduction | **50–70%** (via QR meal pass & digital tokens) |
| Daily surplus food waste reduction | **20–30%** (via pre-meal opt-outs & leave tracking) |
| Monthly billing & rebate calculation accuracy | **100%** (zero manual reconciliation errors) |

---

## 2. Current Build Status

| Module | Scope | Status |
| --- | --- | --- |
| **Multi-Role Login (`/login`)** | 3-role login tabs (`Student`, `Staff`, `Admin`) + demo quick-fill + QR mobile modal | Visually Verified |
| **Role-Wide Registration (`/register?role=...`)** | Student self-signup active; Staff & Admin registration + auth codes queued | In Progress (Next Pass) |
| **Student / Employee Portal** | 10 pages (`/student/*`) | Visually Verified on `localhost:5173` |
| **Staff & Kitchen Counter Portal** | 6 pages (`/staff/*`) | Specified / Pending Verification Pass |
| **Admin / Manager Portal** | 10 pages (`/admin/*`) | Specified / Pending Verification Pass |
| **Login & UI Polish Fixes** | Tab truncation, leading input icon padding, notice preview rendering | Queued (Next Pass) |

---

## 3. Design System & Theme Tokens

Built **Light Mode by default** with an optional **Dark Mode toggle** inside Profile/Settings, styled consistently across Student, Staff, and Admin portals:

| Token | Value | Usage |
| --- | --- | --- |
| Canvas Background | `#F7F8FA` / `#F5F6F8` | Page background |
| Card Surface | `#FFFFFF` (`1px solid #E5E7EB`, `12px` radius) | Panels, KPI cards, tables |
| Primary Brand Accent | `#EA580C` (hover `#C2410C`, tint `#FFF7ED`) | Active sidebar pills, primary CTAs |
| Success / Optimal / Approved | `#16A34A` (bg `#DCFCE7`) | Open counter, approved scan, paid |
| Warning / Low / Pending | `#D97706` (bg `#FEF3C7`) | Preparing, moderate crowd, low stock |
| Danger / Critical / Denied | `#DC2626` (bg `#FEE2E2`) | Duplicate scan, critical stock, rejected |
| Typography | `#111827` / `#4B5563` / `#6B7280` | Primary / secondary / muted copy |
| Responsive Behavior | Desktop-first + collapsible drawer `< 1024px` | Laptop, tablet, and mobile viewports |

---

## 4. Authentication & Multi-Role Registration

### Login Page (`/login`)
Split-screen layout with a campus dining overview panel on the left and a 3-tab role switcher card on the right:

1. **Student / Employee Tab:**
   - Inputs: `ID / Roll Number / Email` and `Password` (with visibility toggle).
   - Options: `Remember me` (`localStorage` vs `sessionStorage`), `Forgot Password?`, `"Register Account"` link (`/register?role=student`).
   - Alternate Flow: **`Scan QR Code to Login via Mobile App`** modal with mock pairing QR, countdown timer, and `"Simulate Mobile Confirmation"` demo button.
   - Redirects to `/student/dashboard`.
2. **Staff & Kitchen Counter Tab:**
   - Inputs: `Staff ID / Email`, `Password`, **`Assigned Counter / Station`** (`Counter #1 - Main Mess Hall & Canteen`, `Counter #2 - Block-B Entry Gate`, `Counter #3 - Canteen Express KDS`, `Prep Kitchen Terminal`), and **`Shift Slot`** (`Morning / Breakfast`, `Afternoon / Lunch`, `Evening / Snacks`, `Night / Dinner`).
   - Logs shift check-in into the audit trail and stores active counter/shift in session context.
   - Includes `"Register Account"` link (`/register?role=staff`) in the next-pass update.
   - Redirects to `/staff/scanner`.
3. **Admin / Manager Tab:**
   - Inputs: `Admin ID / Official Email`, `Password`, and masked **`4-Digit Security PIN / 2FA Code`**.
   - Verifies per-admin chosen PIN (with legacy seeded fallback `1234`) and logs access in the audit trail.
   - Includes `"Register Account"` link (`/register?role=admin`) in the next-pass update.
   - Redirects to `/admin/dashboard`.

**Auth Guards:** Backend rejects logins when credentials belong to a different role tab (prompting the user to switch tabs) and blocks suspended accounts. One-click **Quick Demo Auto-Fill** buttons sit beneath the form for fast testing.

### Registration Page (`/register`) — *Student Live; Staff & Admin Queued*
Reads `?role=student|staff|admin` and mirrors the 3-tab switcher:
- **Student / Employee:** Full Name, Roll No / Employee ID, Email, Phone, Hostel Block (`Block-A`, `Block-B`, `Block-C`, `Day Scholar`), Room No, Diet (`Veg` / `Non-Veg`), Password + Confirm. Initializes with `₹0` wallet and auto-generated QR Meal Pass token.
- **Staff & Kitchen *(next pass)*:** Full Name, Staff ID, Email, Phone, Assigned Counter, Shift Slot, Designation (`Counter Operator`, `Kitchen Chef`, `QR Gate Staff`, `Shift Supervisor`), **Staff Authorization Code** (`STAFF-2026`), Password + Confirm.
- **Admin / Manager *(next pass)*:** Full Name, Admin ID, Official Email, Phone, Designation (`Mess Manager`, `Assistant Superintendent`, `Chief Mess Superintendent`, `Accounts Officer`), **Choose & Confirm 4-Digit Security PIN**, **Admin Authorization Code** (`ADMIN-2026`), Password + Confirm.

### Forgot Password (`/forgot-password`)
2-step password reset flow: enter ID/Email → displays simulated demo verification OTP → set new hashed password.

---

## 5. Student / Employee Portal (10 Pages)

> **Shared Shell:** Fixed left sidebar with assigned hostel mess hall badge + global topbar with search bar, live meal session pill (`Lunch Counter: Open • 12:30 PM – 2:30 PM`), notification bell dropdown, date, avatar menu (`Profile & Settings`, `Light/Dark Mode`, `Logout`).

| # | Page | Route | Key Functionalities |
| --- | --- | --- | --- |
| 1 | **Dashboard** | `/student/dashboard` | Greeting & active meal token banner; **4 KPI Cards** (Wallet Balance w/ `+ Quick Recharge` modal, Meal Status w/ `Skip Meal / Leave Request`, expandable live `QRCodeSVG` Digital Meal Pass, 5s-polled Active Canteen Order progress bar); Today's Mess Menu (`Completed` / `Serving Now` / `Upcoming`, crowd level `Low/Moderate/High`, `"Opt-out of Tomorrow's Lunch"` toggle); Canteen Express Live Specials (4 items w/ `+ Add` to cart); Mess Leave & Rebates summary; interactive 5-star Quick Meal Rating widget; Latest Pinned Notice strip |
| 2 | **Mess Menu & Schedule** | `/student/menu` | **Weekly Calendar Grid (Mon–Sun)** vs **Day View** toggle; filters (`All`, `Vegetarian`, `Non-Vegetarian`, `Special Meals`); timings, kcal, allergen chips (`Dairy`, `Gluten`, `Nuts`), star ratings; per-slot Opt-In / Opt-Out toggle locked after configurable cutoff (default 2 hrs pre-meal); **Download Weekly Menu PDF** (`jsPDF`) |
| 3 | **Canteen Pre-Order** | `/student/canteen` | **Browse Menu tab:** Category tabs (`All`, `Snacks`, `Wraps & Rolls`, `Sandwiches`, `Meals`, `Beverages`, `Desserts`), search, `Veg Only` toggle, sort (`Popular`, `Price`, `Rating`, `Prep Time`), `Sold Out` disabled state, sticky Cart Drawer (qty steppers, cooking notes, configurable GST/packaging, **Prepaid Wallet** vs **UPI/QR Mock** checkout), unique `#C-XXX` Digital Token generation. **My Orders & Live Tracker tab:** `Placed → Preparing → Ready for Pickup → Served` 5s-polled stepper, history table, cancel while `new` (auto wallet refund), 1-click Reorder, PDF receipt |
| 4 | **Mess Leave & Rebates** | `/student/leave` | KPI strip (Approved Days, Pending Requests, Total Earned Rebate, configurable Daily Rate `₹80/day`); Leave Application Form (date range, `All Meals` or individual slots, reason dropdown, notes, **live Estimated Rebate Calculator**, 12-hr advance notice validation); Leave History Table (`Pending`/`Approved`/`Rejected`, Admin remarks, cancel pending requests) |
| 5 | **Wallet & Transactions** | `/student/wallet` | Hero Balance Card (available balance, Monthly Spent, Rebates Credited, Total Top-Ups, ID); **Quick Recharge Modal** (`₹200`/`₹500`/`₹1,000`/`₹2,000`/custom via mock UPI, Card, Net Banking); Transaction Ledger (filter by `Top-Up`, `Canteen Order`, `Meal Deduction`, `Leave Rebate`, `Refund`, date range, Ref/Token search, running balance, color-coded `+₹`/`-₹`, **PDF Statement & CSV export**) |
| 6 | **Feedback & Complaints** | `/student/feedback` | **Rate Today's Meals tab:** Slot selector, 1–5 star rating, quick tags (`Great Taste`, `Hygienic`, `Good Portion`, `Hot Served`, `Needs Less Oil`, `Too Salty`), review text. **File & Track Complaint tab:** Category (`Food Quality`, `Hygiene`, `Staff Behavior`, `Water/Utility`, `Billing Issue`, `Other`), Priority (`Low`/`Medium`/`High`), description, optional compressed **Base64 image evidence**, **`Submit Anonymously`** toggle, ticket tracker (`Open`/`Investigating`/`Resolved`) with Admin reply display |
| 7 | **Billing & Receipts** | `/student/billing` | **Monthly Mess Bills tab:** Invoice ID, month, base fee, meals eaten, leave rebate deduction (`-₹`), canteen dues, net payable, status (`Paid`/`Unpaid`/`Overdue`), **`Pay from Wallet`**, branded **PDF Invoice download** (`jsPDF` + `jspdf-autotable`). **Canteen & Top-Up Receipts tab:** Searchable history with 1-click PDF download |
| 8 | **Notices & Circulars** | `/student/notices` | Read-only official image circular feed targeted at `all` or `student` (pinned first); category chips (`Decorum`, `News`, `Updates`, `Quality Check`, `Hygiene`, `Menu Change`), search by title/Ref No., expiry badge, `Unread` / `Acknowledged` status; **`NoticeViewerModal` lightbox** with zoom (`+ / - / Fit`), image download, and `Mark as Read / Acknowledge` |
| 9 | **Help & Support** | `/student/support` | Searchable FAQ accordion (QR pass, leave cutoff, rebate math, order cancellation, lost ID/password); **Offline Rule-Based CampusBite Quick Assistant** (answers live DB queries like *"What's for lunch?"*, *"My wallet balance?"*, *"Leave rebate rules?"*, *"Active orders?"* with zero external API key required); contact cards (Superintendent, Counter Helpdesk, Hostel Rep) & ticket shortcut |
| 10 | **Profile & Settings** | `/student/profile` | Profile photo upload (Base64), edit phone, hostel block, room number, diet preference (`Veg`/`Non-Veg`), allergy tags, permanent QR Meal Pass viewer, Change Password form, **Light/Dark Mode toggle**, Logout |

---

## 6. Staff & Kitchen Counter Portal (6 Pages)

> **Status:** Included in project specification and pending dedicated verification pass.
> **Shared Shell:** Left sidebar (`Staff Portal`) with live badge counts for KDS orders, inventory warnings, and unread notices; topbar showing active session pill, assigned counter/station badge, operator online indicator, and quick Logout.

| # | Page | Route | Key Functionalities |
| --- | --- | --- | --- |
| 1 | **QR Meal Scanner** | `/staff/scanner` | **4 KPI Cards:** Meals Served (`X / Expected` + progress bar), Diet Breakdown (`Veg` vs `Non-Veg`), Canteen Orders (`Preparing` / `Ready`), live ticking Session Time Remaining countdown. **Camera Viewport (`html5-qrcode`)** with safe try/catch fallback if no webcam, Enable/Stop toggle, targeting reticle, active meal slot selector, and **Manual Entry (`Roll No / Token ID`)**. **3-State Instant Result Card:** Green `SCAN APPROVED` (photo, name, diet, token, audio beep), Red `ALREADY SCANNED` (prior time & counter), Red `DENIED` (active leave, opt-out, suspended, or invalid ID). Scrollable **`Recent Scans`** feed + compact live-polled **KDS Queue** + **`Kitchen Inventory Quick Alerts`** panel |
| 2 | **Order Queue (KDS)** | `/staff/orders` | Full-screen **4-column Kanban Kitchen Display System**: `New Orders` (`Accept Order` / `Cancel w/ Refund`) → `Preparing` (`Mark Ready`, pushes live student notification) → `Ready for Pickup` (`Mark Served`) → `Served Today` history table. Color-coded elapsed wait timers (amber `> 10 min`, red `> 18 min`), bold highlighted cooking notes, 5s auto-refresh toggle, Web Audio chime toggle, token search, fullscreen monitor mode |
| 3 | **Today's Prep Count** | `/staff/prep` | Live food-waste prevention calculator by meal slot and date (`Today` / `Tomorrow`): **`Total Enrolled − Approved Leaves − Opt-Outs = Exact Plates to Cook`** with Veg/Non-Veg and hostel block breakdown; **Portion Estimator Table** scaling Rice (kg), Dal (L), Roti (pcs), Paneer (kg) linearly to headcount with `Prep Started` / `Ready for Service` checkboxes; **Print Prep Sheet** (`window.print()`) & Broadcast Ready/Delay status |
| 4 | **Inventory Stock Alerts** | `/staff/inventory` | Read-focused operational view (no deletion or vendor pricing edits) with status filters (`All`, `Critical`, `Low Stock`, `Optimal`), **`Log Daily Usage`** (deducts qty tagged by meal slot and auto-triggers alerts if threshold crossed), and **`Request Restock / Flag Shortage`** (sends urgent alert straight to Admin dashboard) |
| 5 | **Notices & Circulars** | `/staff/notices` | Read-only official image notices targeted at `all` or `staff` (hygiene, hairnet/gloves SOPs, timings, decorum); category filters, search, `NoticeViewerModal` zoom lightbox, image download, Acknowledge tracking |
| 6 | **Counter Settings** | `/staff/settings` | Switch active counter/station, view read-only meal timings, scanner preferences (audio beep, auto-focus manual input, Front/Rear camera, token printout preview, KDS polling interval `5s`/`10s`/`15s`), **Shift Handover Notes** log across shifts, Light/Dark toggle, Clock Out & Logout |

---

## 7. Admin / Manager Portal (10 Pages)

> **Status:** Included in project specification and pending dedicated verification pass.
> **Shared Shell:** Left sidebar (`Admin & Management Portal`) with live pending leave, open grievance, and notice counters; global topbar with search across students/inventory/reports/menu/notices, `All Mess Halls: Operational` pill, alert bell, date, and Chief Mess Superintendent menu.

| # | Page | Route | Key Functionalities |
| --- | --- | --- | --- |
| 1 | **Overview Dashboard** | `/admin/dashboard` | **5 KPI Cards:** Today's Revenue (Mess/Canteen split + `% vs last week`), Total Meals Served (Breakfast/Lunch/Dinner breakdown), Pending Leave Applications (estimated rebate liability `₹`), Inventory Status (low/critical count & top item names), Average Food Rating (`★`, review count, sentiment). **`Weekly Footfall & Revenue Trends`** (`Recharts` dual Y-axis `ComposedChart`, `7d`/`30d`, Download Report), **`Pending Leave & Rebate Approvals`** inline `Approve`/`Reject` table, **`Inventory & Vendor Stock Warning`** table (`Reorder Now`/`Restock`/`View Details`), **`Recent Grievances & Feedback`** cards (`Resolve`/`Investigate`), **`Current Menu Spotlight`** (live plates served, waste `%`, quick shortcuts) |
| 2 | **Menu & Price Management** | `/admin/menu` | **Weekly Mess Menu tab:** Day selector (`Mon–Sun`), slot editor (dishes, timings, Veg/Non-Veg, kcal, allergens, Special Meal toggle, `Copy Day` helper). **Canteen Items & Prices tab:** Full CRUD table/grid, price `₹`, prep time, category, Veg/Non-Veg, description, `In Stock / Sold Out` toggle, `Featured on Specials` toggle, **Base64 image upload** with live preview, Edit/Duplicate/Delete (confirm dialog) |
| 3 | **Inventory & Vendors** | `/admin/inventory` | **Stock Inventory tab:** Full CRUD, min threshold, auto `Critical`/`Low`/`Optimal` status, unit price, assigned vendor, staff shortage flags, **`Restock (+)` modal** (logs invoice, updates stock & auto-posts to expense ledger). **Vendor Directory tab:** Supplier CRUD (contact, phone, email, address, total spent). **Restock & Purchase Log tab:** Timestamped invoice history + CSV export |
| 4 | **Leave & Rebates** | `/admin/leaves` | Filter by status, hostel block, date range, and student; **Bulk Checkbox Selection + `Bulk Approve`**; inline `Approve` / `Reject` (with reason modal); approval auto-updates student rebate ledger and immediately removes student from that date's **Prep Count**; summary strip showing total rebate liability & daily rate |
| 5 | **User Directory** | `/admin/users` | **3 tabs:** `Students / Employees`, `Staff & Kitchen`, `Admins`. Search & filters; **`Add User` modal**; **`Import Students (CSV)`** client-side parser with sample CSV template; Profile Drawer (wallet, meals eaten, dues, leaves, recent scans); Edit, **Manual Wallet Credit/Debit** (reason required, audit logged), Reset Password, `Suspend / Activate` toggle |
| 6 | **Billing & Accounts** | `/admin/billing` | **KPI Strip:** Total Revenue, Mess Fees Collected, Canteen Sales, Outstanding Dues, Vendor Expenses, Net Surplus/Margin. **3 tabs:** `Student Monthly Bills` (idempotent **`Generate Monthly Bills`** engine computing `Base Fee − Approved Leave Rebates = Net Payable`, Mark Paid Cash/Bank, PDF Invoice), `Expense Ledger & Cost/Plate` (live `(Grocery + Overhead) / Total Meals` calculator + manual entries for Salary, Electricity, Maintenance, Gas), `Wallet Transactions`. CSV/PDF export |
| 7 | **Grievances & Feedback** | `/admin/feedback` | **Analytics Row:** Overall Rating `★`, Recharts Rating Trend bar chart, ratings by meal slot, sentiment breakdown. **Complaints Inbox:** Filter by status/priority/category, preserves Anonymous flag, zoom modal for attached evidence photo, change status/priority, post **Admin Reply** (immediately visible to student), `Mark Resolved` |
| 8 | **Notices & Circulars** | `/admin/notices` | **Full publishing control:** `+ Upload New Notice` modal (Title, auto-suggested Ref No., Category, Target Audience `all`/`student`/`staff`, required **drag-and-drop PNG/JPG/WEBP circular image upload**, caption, optional Expiry Date, `Pin to Top`, `Publish Immediately`). Table/Grid management view showing thumbnails, audience/category pills, **read/acknowledge counter (`X / Y read`)**, `Active`/`Pinned`/`Hidden`/`Expired` status, Preview/Edit/Pin/Toggle Visibility/Delete |
| 9 | **Reports & Analytics** | `/admin/reports` | Date range (`7 Days`, `30 Days`, `This Quarter`, `Custom`). **4 Recharts Visualizations:** Mess vs Canteen Revenue Split (Donut), Peak Dining Hours Footfall Curve (Area), Food Waste Saved `%` Trend (Bar: planned vs opt-out saved vs actual), Top 10 Best-Selling Canteen Items (Horizontal Bar). Summary Financial P&L Table + 1-click **Export Full Report (PDF)** & **Export Raw Data (CSV)** |
| 10 | **System Settings** | `/admin/settings` | **General:** Institution/campus name, mess hall names, helpdesk email/phone, currency (`₹`). **Timings & Cutoff Rules:** Editable Breakfast/Lunch/Snacks/Dinner times, leave/opt-out cutoff window (hours), daily rebate rate (`₹/day`), default monthly mess fee. **Security & Access:** Change Admin password, update 4-digit Admin PIN, Light/Dark default, searchable read-only **`Audit Trail Log Viewer`** (logins, wallet edits, leave approvals, inventory changes, notice uploads, bill generation). **Maintenance:** `Reset Demo Seed Data` with strong confirmation |

---

## 8. Official Notices & Circulars System

CampusBite models real university/organization **image-based circular sheets** rather than plain text posts:
- **Admin Upload:** Drag-and-drop official PNG/JPG/WEBP circular poster (client-resized & saved as Base64 Data URL for Vercel compatibility) with circular ref number (e.g., `CB/2026/12-01`), category, expiry date, pin option, and audience targeting (`all`, `student`, `staff`).
- **Role-Scoped Delivery:** Newly published notices immediately surface on the **Student** and/or **Staff** `Notices & Circulars` page and increment their sidebar unread badge.
- **Interactive Viewing & Tracking:** Full-screen `NoticeViewerModal` supports zoom (`+ / - / Fit`), image download, and `Mark as Read / Acknowledge` (updating Admin's read count `X / Y users read`).

---

## 9. Architecture & Tech Stack

### Core Stack
- **Frontend:** `react@18.3.1`, `react-dom@18.3.1`, `react-router-dom@6.28.0`, `axios`, `lucide-react`, `recharts`, `jspdf`, `jspdf-autotable`, `qrcode.react`, `html5-qrcode`, `tailwindcss@3.4.15`, `postcss`, `autoprefixer`, `vite@5.4.11`
- **Backend:** `express@4.21.0`, `mongoose@8.8.0`, `cors`, `dotenv`, `bcryptjs`, `jsonwebtoken`, `multer`

### Architectural Highlights
- **Dual-Mode Zero-Crash Database Adapter:** Connects to **MongoDB (Mongoose)** when `MONGO_URI` is provided and reachable; otherwise automatically falls back to a persistent JSON file store (`server/data/localDb.json`) so 100% of CRUD operations persist locally out of the box.
- **Vercel-Safe Media Handling:** Resized **Base64 Data URLs** stored in the DB for menu photos, complaint evidence, profile photos, and circular notices—eliminating broken ephemeral disk uploads in serverless deployments.
- **Zero-Broken-Image Protection:** Clean `FoodThumb` SVG/gradient fallbacks for seeded canteen items.
- **Live Polling (5s):** Student active order tracker and Staff KDS order queue stay synced every 5 seconds with optional Web Audio chime alerts.
- **Audit Logging:** Every login, shift check-in, registration, wallet credit/debit, leave decision, restock, notice upload, and bill generation writes a timestamped entry.

---

## 10. Folder Structure

```text
mess-canteen-management/
├── package.json              # Root scripts: install-all, dev, seed, build
├── vercel.json               # SPA rewrites + /api serverless routing
├── .env.example
├── docs/
│   └── screenshots/          # Sanitized app screenshots
├── server/
│   ├── package.json
│   ├── server.js             # Express app (port 5000)
│   ├── config/db.js          # Mongoose + automatic localDb.json fallback
│   ├── middleware/auth.js    # JWT verify + authorizeRoles('student'|'staff'|'admin')
│   ├── models/schemas.js     # Mongoose schemas & collection mapping
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── studentRoutes.js
│   │   ├── canteenRoutes.js
│   │   ├── leaveRoutes.js
│   │   ├── walletRoutes.js
│   │   ├── feedbackRoutes.js
│   │   ├── staffRoutes.js
│   │   ├── inventoryRoutes.js
│   │   ├── noticeRoutes.js
│   │   ├── adminRoutes.js
│   │   └── billingRoutes.js
│   └── seed.js               # Idempotent seed + 4 SVG official notice circulars
└── client/
    ├── package.json
    ├── index.html
    ├── vite.config.js        # Dev server (port 5173) + /api proxy -> :5000
    ├── tailwind.config.js
    ├── postcss.config.js
    └── src/
        ├── main.jsx
        ├── App.jsx
        ├── index.css
        ├── api/client.js     # Axios instance w/ Bearer token & 401 redirect
        ├── context/          # AuthContext, ThemeContext (Light default), CartContext
        ├── utils/            # pdfGenerator.js (jsPDF), imageUtils.js (resize/SVG fallback)
        ├── components/       # Layout, Sidebar, Topbar, KpiCard, StatusBadge, Modal, DataTable, NoticeViewerModal, ConfirmDialog, ToastContainer, ProtectedRoute, FoodThumb
        └── pages/
            ├── auth/         # LoginPage, RegisterPage, ForgotPasswordPage
            ├── student/      # 9 pages (+ shared NoticesPage)
            ├── staff/        # 5 pages (+ shared NoticesPage)
            ├── admin/        # 9 pages (+ shared NoticesPage)
            └── shared/       # NoticesPage (role-aware read-only vs Admin upload/manage)
```

---

## 11. REST API Reference

All routes are prefixed with `/api`. Protected endpoints require `Authorization: Bearer <token>` and enforce `authorizeRoles(...)`.

| Domain | Endpoints |
| --- | --- |
| **Auth** | `POST /auth/login` · `POST /auth/register` · `POST /auth/forgot-password` · `POST /auth/reset-password` · `POST /auth/qr-demo-login` · `GET /auth/me` · `PUT /auth/profile` · `PUT /auth/password` |
| **Student & Canteen** | `GET /student/dashboard` · `GET /menu/weekly` · `POST /menu/optout` · `GET /canteen/items` · `POST /canteen/orders` · `GET /canteen/orders/my` · `PATCH /canteen/orders/:id/cancel` |
| **Leaves** | `POST /leaves` · `GET /leaves/my` · `DELETE /leaves/:id` · `GET /leaves` *(admin)* · `PATCH /leaves/:id/status` *(admin)* · `POST /leaves/bulk-approve` *(admin)* |
| **Wallet & Billing** | `GET /wallet/summary` · `POST /wallet/topup` · `GET /billing/my` · `POST /billing/:id/pay` · `GET /billing/all` *(admin)* · `POST /billing/generate` *(admin)* · `PATCH /billing/:id/mark-paid` *(admin)* · `GET /billing/expenses` *(admin)* · `POST /billing/expenses` *(admin)* |
| **Feedback** | `POST /feedback/rating` · `POST /feedback/complaint` · `GET /feedback/my` · `GET /feedback/all` *(admin)* · `PATCH /feedback/:id` *(admin)* |
| **Staff & KDS** | `GET /staff/dashboard` · `POST /staff/scan` · `GET /staff/scans` · `GET /staff/orders` · `PATCH /staff/orders/:id/status` · `GET /staff/prep-count` · `POST /staff/prep-status` · `POST /staff/inventory/usage` · `POST /staff/inventory/flag` · `GET /staff/shift-notes` · `POST /staff/shift-notes` |
| **Inventory & Vendors** | `GET /inventory` · `POST /inventory` *(admin)* · `PUT /inventory/:id` *(admin)* · `DELETE /inventory/:id` *(admin)* · `POST /inventory/:id/restock` *(admin)* · `GET /vendors` *(admin)* · `POST /vendors` *(admin)* · `PUT /vendors/:id` *(admin)* · `DELETE /vendors/:id` *(admin)* · `GET /inventory/purchases` *(admin)* |
| **Notices** | `GET /notices` · `GET /notices/unread-count` · `PATCH /notices/:id/acknowledge` · `POST /notices` *(admin)* · `PUT /notices/:id` *(admin)* · `DELETE /notices/:id` *(admin)* |
| **Admin** | `GET /admin/overview` · `POST /admin/menu/weekly` · `POST /admin/canteen/items` · `PUT /admin/canteen/items/:id` · `DELETE /admin/canteen/items/:id` · `GET /admin/users` · `POST /admin/users` · `POST /admin/users/import` · `PUT /admin/users/:id` · `POST /admin/users/:id/wallet-adjust` · `PATCH /admin/users/:id/status` · `GET /admin/reports` · `GET /admin/settings` · `PUT /admin/settings` · `GET /admin/audit-logs` · `POST /admin/reset-seed` |

---

## 12. Pre-Seeded Demo Data & Credentials

### Demo Login Accounts
| Role | ID / Email | Password | Extra Credential |
| --- | --- | --- | --- |
| **Student / Employee** | `2024CS042` / `student@campusbite.edu` | `password123` | Wallet: `₹1,420.50`, Token: `#L-482` |
| **Staff & Kitchen** | `STAFF001` / `staff@campusbite.edu` | `password123` | Select Counter & Shift |
| **Admin / Manager** | `ADMIN001` / `admin@campusbite.edu` | `password123` | 4-Digit PIN: `1234` |

**Elevated Registration Authorization Codes *(next pass)*:**
- Staff: `STAFF-2026` (`process.env.STAFF_REG_CODE`)
- Admin: `ADMIN-2026` (`process.env.ADMIN_REG_CODE`)

### Seeded Records Summary
- **Users:** 12 students (Blocks A/B/C, mixed Veg/Non-Veg), 3 staff, 1 admin.
- **Menus & Orders:** 7-day weekly mess menu, 24 canteen items, 6 active/recent orders across `new`/`preparing`/`ready`/`served`.
- **Operations:** Today's meal scans, 6 leave/rebate requests, 10 inventory items (including Critical LPG Gas Cylinders & Low Cooking Oil/Paneer), 5 vendors + purchase log, 10+ wallet transactions, 2 monthly bills, 5 grievance tickets, 12 audit log entries.
- **4 Official Circular Image Notices (SVG):**
  1. `Notice: Mess Timings & Dining Hall Decorum` (`Decorum`, `all`, Pinned)
  2. `Weekly Hygiene & Food Quality Check Report` (`Quality Check`, `all`)
  3. `Mandatory Hairnet, Gloves & Kitchen SOP Circular` (`Hygiene`, `staff`)
  4. `Zero Food Waste Drive & Leave Opt-Out Reminder` (`Updates`, `student`)

---

## 13. Local Setup & Run Guide

### Prerequisites
- **Node.js v18+** and **npm**
- **Optional:** MongoDB (if unset or offline, the backend automatically switches to `server/data/localDb.json`)

### 1. Environment Variables
Copy `.env.example` to `.env` inside `server/` (or project root, matching your config):
```env
PORT=5000
MONGO_URI=
JWT_SECRET=replace_with_a_strong_secret
STAFF_REG_CODE=STAFF-2026
ADMIN_REG_CODE=ADMIN-2026
```

### 2. Install Dependencies
```bash
cd server && npm install
cd ../client && npm install
```

### 3. Seed & Start Backend (Port `5000`)
```bash
cd server
node seed.js
npm run dev
```

### 4. Start Frontend (Port `5173`)
In a separate terminal:
```bash
cd client
npm run dev
```

Open **`http://localhost:5173/login`** in your browser.

### Production Build Check
```bash
cd client
npm run build
```

---

## 14. Deployment Notes (Vercel & MongoDB)

- Connect a **MongoDB Atlas** connection string to `MONGO_URI` in Vercel environment variables for persistent cloud storage across serverless invocations.
- Set `JWT_SECRET`, `STAFF_REG_CODE`, and `ADMIN_REG_CODE` in deployment environment variables.
- Configure `vercel.json` for React SPA fallback routing and `/api` proxy routing.
- Replace mock UPI/Card/Net Banking checkout modals with live payment gateway webhooks (e.g., Razorpay) before processing real student funds.

---

## 15. Screenshots

Save sanitized screenshots into `docs/screenshots/` using the filenames below (avoid committing personal emails, phone numbers, or test photos).

### Authentication
| Student Login | Staff & Kitchen Login | Admin / Manager Login |
| :---: | :---: | :---: |
| <img width="1920" height="1080" alt="Screenshot (3778)" src="https://github.com/user-attachments/assets/6c7d57f7-abe8-4fba-9583-845c2f76cf2e" />
 | <img width="1920" height="1080" alt="Screenshot (3779)" src="https://github.com/user-attachments/assets/916f94d0-11a9-446f-b4ba-30ee23579f5d" />
 | <img width="1920" height="1080" alt="Screenshot (3780)" src="https://github.com/user-attachments/assets/be0d8ce2-7f90-4d54-9a58-db11c493eba2" />
 |

### Student Portal (Verified)
| Dashboard | Mess Menu & Schedule |
| :---: | :---: |
| <img width="1920" height="1080" alt="Screenshot (3767)" src="https://github.com/user-attachments/assets/8546d18f-68a2-49c6-bceb-ee9c16f6c9df" />
|<img width="1920" height="1080" alt="Screenshot (3768)" src="https://github.com/user-attachments/assets/5b538aac-c358-4d3b-995b-cff497be1a62" />
 |

| Canteen Pre-Order | Mess Leave & Rebates |
| :---: | :---: |
| <img width="1920" height="1080" alt="Screenshot (3769)" src="https://github.com/user-attachments/assets/a57764ca-1b43-4c1f-9692-65c28e0553d3" />
| <img width="1920" height="1080" alt="Screenshot (3770)" src="https://github.com/user-attachments/assets/673447ef-6ad5-4b70-a67f-3744ce682114" />
|

| Wallet & Transactions | Feedback & Complaints |
| :---: | :---: |
| <img width="1920" height="1080" alt="Screenshot (3771)" src="https://github.com/user-attachments/assets/d56187dc-654d-4a68-94e6-8aeadc49c288" />
| <img width="1920" height="1080" alt="Screenshot (3772)" src="https://github.com/user-attachments/assets/9646cbd5-963a-4917-a95d-c20ad5c80ae3" />
 |

| Billing & Receipts | Notices & Circulars |
| :---: | :---: |
| <img width="1920" height="1080" alt="Screenshot (3773)" src="https://github.com/user-attachments/assets/23cbe357-a61e-4d23-82ef-8b357b99a874" />
 |<img width="1920" height="1080" alt="Screenshot (3774)" src="https://github.com/user-attachments/assets/368ab887-aec9-4b96-bd66-ca0f7f933930" />
 |

| Help & Support | Profile & Settings |
| :---: | :---: |
| <img width="1920" height="1080" alt="Screenshot (3775)" src="https://github.com/user-attachments/assets/f48f1afa-ba92-45c9-9b0a-04a3613e3f56" />
 | <img width="1920" height="1080" alt="Screenshot (3776)" src="https://github.com/user-attachments/assets/14189c9e-fdcc-4807-b930-86ce66c8d67d" />
 |

### Staff & Admin Portals (Pending Capture After Next Verification Pass)
| Staff QR Scanner & KDS | Admin Overview Dashboard |
| :---: | :---: |
| ![Staff Dashboard](docs/screenshots/staff-scanner.png) | ![Admin Dashboard](docs/screenshots/admin-dashboard.png) |

---

## 16. Known Issues & Next-Pass Checklist

- [ ] **Fix Broken Notice Preview Images:** Repair SVG Data URI rendering on `/student/dashboard` and `/student/notices`.
- [ ] **Fix Input Left Padding:** Add `pl-10`/`pl-11` where leading Lucide icons overlap placeholder text on `/login`, `/student/canteen`, `/student/wallet`, `/student/notices`, and `/student/support`.
- [ ] **Fix Login Tab Truncation:** Prevent `Student / Employ...` ellipsis by keeping all three tab labels on one crisp line.
- [ ] **Complete Staff & Admin Registration:** Wire `/register?role=staff` and `/register?role=admin` with authorization codes (`STAFF-2026`, `ADMIN-2026`), per-admin 4-digit PIN checks, and `USER_REGISTER` audit entries.
- [ ] **Verify Staff Portal (All 6 Pages):** Capture screenshots & test QR scanning, duplicate/leave denial, KDS Kanban polling, Prep Count math, daily inventory usage deduction, and shift handover notes.
- [ ] **Verify Admin Portal (All 10 Pages):** Capture screenshots & test Recharts analytics, menu/canteen Base64 uploads, vendor restock → expense ledger sync, bulk leave approval → Prep Count sync, CSV user import, monthly bill generation, grievance replies, official circular notice image uploads, PDF/CSV exports, and audit trail logs.
- [ ] **Cloud Deployment:** Connect MongoDB Atlas and deploy frontend + API to Vercel.

---

## 17. Author & License

**Ajit Pal**
- GitHub: [github.com/AjitPal84](https://github.com/AjitPal84)
- LinkedIn: [linkedin.com/in/ajit-pal-5a4b242a9](https://www.linkedin.com/in/ajit-pal-5a4b242a9)

Built for educational, academic, and campus project demonstration purposes.
