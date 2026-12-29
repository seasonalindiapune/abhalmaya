# Abhalmaya — NGO Management & Donor Transparency Portal

A responsive, single-page NGO Management and Donor Transparency platform built with **HTML5**, **Tailwind CSS**, **Chart.js**, **Lucide Icons**, and **Vanilla ES6+ JavaScript**, with optional serverless **Google Drive Database Sync** via Google Apps Script.

## Features

- **Separate Mobile Number + OTP Logins**
  - **Donor Portal Login** (existing donor login + new donor registration)
  - **NGO Admin Login** (restricted to authorized committee mobile numbers)
- **All Major UPI Options**
  - Google Pay (`GPay`), PhonePe, Paytm UPI, BHIM UPI, Amazon Pay, CRED UPI, WhatsApp Pay, VPA handle chips, dynamic **Scan QR Code**, and `upi://pay` mobile deep links
  - Also supports Debit/Credit Card, Net Banking, Wallets, and **Monthly Recurring AutoPay**
- **Instant Donation Receipts & 80G Tax Exemption Certificates**
  - Print / Save as PDF or download `.txt` receipt and CSV contribution reports
- **Full Fund Utilisation Transparency**
  - Supported students list (`Eligible`, `Approved`, `Completed`) with itemised college fee receipts, vendor bills, and field photographs
- **NGO Admin Console with Role-Based Access Control (RBAC)**
  - Preconfigured roles: `Super Admin`, `Finance Officer`, and `Program Coordinator`
  - Granular permission matrix, admin authorization, and searchable **Audit Log**
  - Projects & Budgets, Offline Donation Recording, Expense & Proof Uploads, Student Approvals, Stakeholder Directory, and Financial Reports
- **Client / Server Database via Google Drive**
  - Automatic browser `localStorage` client persistence
  - One-click JSON backup export/import (`abhalmaya_db.json`)
  - Optional serverless cloud sync using `backend/google_apps_script/Code.gs`

## Demo Login Accounts

| Role | Name | Mobile Number | Access |
| :--- | :--- | :--- | :--- |
| Donor | Ravi Mundhe | `9822045120` | Donate, Monthly AutoPay, History, 80G Receipts |
| Super Admin | Dr. Madhukar Kulkarni | `9823011223` | Full rights + RBAC + Settings + GDrive DB |
| Finance Officer | Meera Deshmukh | `9850022334` | Donations, Expense Verification, Reports |
| Program Coordinator | Neha Joshi | `9765033445` | Projects, Student Approvals, Reports |

## Repository Structure

```text
abhalmaya-ngo-portal/
├── index.html                         # Standalone app with embedded images (GitHub Pages ready)
├── src/
│   └── abhalmaya_portal_source.html   # Clean source referencing ../assets/*.jpg
├── assets/                            # Optimized JPEG images used across the portal
├── backend/
│   └── google_apps_script/
│       └── Code.gs                    # Google Drive JSON DB Web App endpoint
├── docs/
│   └── ARCHITECTURE.md                # Full technical & code walkthrough
├── .github/workflows/
│   └── deploy-pages.yml               # Automated GitHub Pages deployment
├── package.json
├── .gitignore
├── LICENSE
└── README.md
```

## Quick Start & GitHub Pages Deployment

1. Create a new repository on GitHub (e.g., `abhalmaya-ngo-portal`).
2. Extract and push these files to the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Abhalmaya NGO Portal v2"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/abhalmaya-ngo-portal.git
   git push -u origin main
   ```
3. In GitHub, open **Settings → Pages → Source**, select **GitHub Actions** (or **Deploy from a branch → `main` / `(root)`**). Your site will be live at `https://YOUR_USERNAME.github.io/abhalmaya-ngo-portal/`.

## Connecting Google Drive Database (`Code.gs`)

1. Open [script.google.com](https://script.google.com/) and create a new project.
2. Paste `backend/google_apps_script/Code.gs` and optionally set `FOLDER_ID`.
3. Click **Deploy → New deployment → Web app** (*Execute as*: **Me**, *Who has access*: **Anyone**).
4. Copy the Web App URL into the portal under **Admin → Settings & GDrive DB** and click **Save & Sync to GDrive**.
