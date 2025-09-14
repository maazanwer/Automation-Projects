# Employee Task Automation Dashboard

## Tools & Workflow
- **Airtable** → Backend (employee task database)
- **n8n** → Automation (fetch, clean, validate data, send alerts)
- **Google Sheets** → Middleware (storage + Power BI connector)
- **Power BI** → Frontend dashboard (insights & visuals)

## Workflow Steps
1. Employee task data stored in **Airtable**.
2. **n8n** automation runs daily at 8 AM:
   - Fetches records from Airtable.
   - Checks for missing values, duplicates, and priority flags.
   - Sends **email alerts** (with HTML tables) if high-priority tasks are due.
   - Pushes clean data into Google Sheets.
3. **Power BI** pulls data from Google Sheets:
   - KPI Cards → Total Tasks, Tasks Completed %, High Priority Tasks.
   - Graphs → Task Status Breakdown, Priority vs Completion, Deadlines Timeline.
   - Clean **beige background** with Meri Sehat colors (blue, green, yellow).


## Key Features
- Automated daily data sync (Airtable → n8n → Google Sheets → Power BI).
- Duplicate & missing value detection.
- Email alerts with HTML tables.
- Visual KPIs for management overview.

## Why This Matters
- Shows ability to connect **backend to frontend** with automation.
- Demonstrates skills in **n8n, Airtable, Power BI, and workflow design**.
- Real-world case: Employee task tracking & alerting for management.
