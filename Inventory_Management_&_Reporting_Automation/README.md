#  Inventory Management & Reporting Automation (n8n)

## Overview
This project is an **end-to-end inventory management automation workflow** built using [n8n](https://n8n.io/).  
It integrates **Google Sheets**, **WhatsApp**, and **Gmail** to streamline stock tracking, order logging, low-stock alerts, and weekly reporting — without manual intervention.

---

## Workflow Features

### 1. **Order Tracking**
- Trigger: New row added in `order_sheet`.
- Logs order details into `sale_sheet`.
- Sends WhatsApp notification with product details (ID, title, quantity, price).

### 2. **Inventory Update**
- Updates the `inventory_sheet` automatically by subtracting quantities after each order.
- Keeps inventory in sync with sales.

### 3. **Low Stock Alerts**
- Trigger: Row update in `inventory_sheet` (quantity changes).
- Checks if stock falls below `min_quantity` and the status is `completed`.
- If `auto_order = yes` → Sends supplier approval email (with Accept/Reject flow).
- If approved → Marks status as `completed` and sends confirmation.
- If rejected → Marks as `rejected`.

### 4. **Weekly Sales Report**
- Trigger: Scheduled every Monday at 8 AM.
- Fetches sales data from `sale_sheet`.
- Calculates:
  - Total orders
  - Total revenue
  - Average order value
  - Top-selling brand
  - Top-selling product
- Sends report summary via Gmail.

---

##  Files in this Repository
- `workflow.json` → Exported n8n workflow file (import into your n8n instance).
- `/screenshots/` → Visual screenshots of the workflow and sample outputs.
- `README.md` → Documentation.

---

##  Tools & Services
- **n8n** – Workflow automation
- **Google Sheets API** – Inventory & order storage
- **WhatsApp API** – Instant sales notifications
- **Gmail API** – Low-stock approvals & weekly reports

---

## Credentials Note
API keys and credentials (Google Sheets, WhatsApp, Gmail) are **not included** in this repo.  
To run this workflow:
1. Import `workflow.json` into your n8n instance.
2. Create your own credentials inside n8n for Google Sheets, WhatsApp, and Gmail.
3. Connect them to the respective nodes.

---

##  Highlights
- Automates **90% of manual inventory management**.
- Eliminates human errors in stock reconciliation.  
- Provides **real-time notifications** + **weekly insights**.  
- Scalable for small businesses, e-commerce, and retail.

---

**Maaz Anwer**  
Aspiring Data & Automation Specialist | Continuous Learner | Future-Ready Mindset  

