📊 Sales Data Pipeline - n8n Workflow

 📖 Overview

This project is a sales data processing pipeline built using n8n as part of the n8n Foundations Course (Section 2).

The workflow retrieves sales order data from an API, processes and filters the orders, generates regional sales analytics, creates a CSV report, and sends the processed data and reports to external endpoints for validation.

---

🚀 Features

- Fetches sales order data using an HTTP Request.
- Splits incoming orders into individual items.
- Calculates the total value of each order.
- Filters delivered orders.
- Generates regional sales summaries.
- Renames fields for a cleaner report.
- Aggregates processed data.
- Converts the final report into CSV format.
- Sends processed orders, regional analysis, and reports through API endpoints.

---

🛠 Technologies Used

- n8n
- HTTP Request
- JSON Processing
- API Authentication (HTTP Header Authentication)
- CSV File Generation

---

📌 Workflow Architecture

```text
Manual Trigger
      │
      ▼
Get Sales Data
      │
      ▼
Split Orders
      │
      ▼
Calculate Order Totals
      │
      ├──────────────► Aggregate Orders ─────► Send Orders
      │
      ▼
Filter Delivered Orders
      │
      ▼
Summarize by Region
      │
      ▼
Rename Fields
      │
      ├──────────────► Aggregate Regions ───► Send Analysis
      │
      ▼
Add Report Metadata
      │
      ▼
Convert to CSV
      │
      ▼
Send Report
```

---

📂 Nodes Used

- Manual Trigger
- HTTP Request
- Split Out
- Set
- Aggregate
- IF
- Summarize
- Rename Keys
- Convert to File
- HTTP Request (POST)

---

📚 Skills Learned

- Building multi-branch workflows
- REST API integration
- HTTP Header Authentication
- Data transformation
- Data aggregation
- Conditional logic (IF)
- Report generation
- CSV conversion
- API-based report submission

---

 🎯 Learning Outcome

This project demonstrates how to build a complete sales data pipeline using n8n by combining API requests, data processing, filtering, aggregation, report generation, and automated report delivery.

---

👨‍💻 Author

G. Sugunthan

- GitHub: https://github.com/Sugunthan-tech
- Learning Journey: AI Automation | Python | n8n | APIs

---

📖 Course

Project completed as part of the **n8n Foundations Course – Section 2: Sales Data Pipeline**.
