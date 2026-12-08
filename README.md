# CivicAI — Citizen Grievance Management & Public Accountability (Prototype)

A frontend-only hackathon prototype built with React, Vite, JavaScript, Lucide icons and Recharts.
All data is fictional and stored in the browser (localStorage). There is no backend, no real
authentication, and no real AI — the analyser is a transparent, rule-based simulation.

## Run locally

```bash
npm install
npm run dev
```

Then open the printed local URL (usually http://localhost:5173).

## Demo credentials

- Password (both portals): `civicdemo`
- Demo OTP: `123456`
- Sample complaint ID: `CIV-2026-1042`

## What's inside

- **Landing page** with feature overview and demo-access details.
- **Citizen Portal** — dashboard, complaint registration (department, category, location, demo GPS,
  attachments, validation, unique IDs, acknowledgement), complaint tracking with status timelines,
  feedback on resolved cases, public projects with budgets/expenditure, transparency query form,
  FAQ, and a language selector (English / Hindi / Tamil demo labels).
- **Officials Portal** — overview dashboard with charts, complaint search/filtering, detailed
  complaint view with assignment/status/remarks/resolution actions, simulated AI analyser
  (department, category, priority, urgency, keywords, explanation), SLA monitoring with escalation,
  missed-call conversion, evidence review, district hotspot map, funds & project monitoring with
  discrepancy alerts and tender CSV export, reports with CSV download, audit history, and six
  role-based navigation previews (Department Staff → System Administrator).

Both portals share the same demo records, so a complaint registered as a citizen appears in the
officials queue. Use "Reset demo data" in the officials Audit page to restore the seed data.

All names, departments, districts, projects, budgets and statistics are fictional and for
demonstration only.
