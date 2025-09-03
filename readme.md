
# Synthetic HR Data Governance & Quality Monitoring

> **Note:**  
> All data in this project is _synthetic_, generated for educational and demonstration purposes only. **No real employee or customer data is used.**

---

## 🎯 Project Overview

This project demonstrates core *data governance* practices using a synthetic Human Resources dataset.  
It covers the end-to-end workflow: data generation, quality rule enforcement, automated issue auditing, data lineage documentation, and business-friendly visualization.

---

## ✅ Key Features

- **Synthetic HR Data Generator**  
  Creates randomized, realistic HR records (employee IDs, names, emails, salary, department, join/exit dates, etc).

- **Automated Data Quality Checks**  
  Detects and logs:
  - Missing or invalid values
  - Duplicates
  - Schema mismatches
  - Outlier detection (e.g., salary, working years)
  
- **Data Issue Auditor & Log Table**  
  Each check writes timestamped issues to an "audit" table, creating a permanent record for future review.

- **Data Lineage Documentation**  
  Visualizes and explains data movement:
  - From generation (raw data)
  - Through cleaning and governance checks
  - Into an analytics-ready form
  - Onward to BI/dashboard

- **Power BI/Tableau Quality Dashboard**  
  Presents issue counts, trends, breakdowns by column/type, and improvement tracking—all using synthetic data.

---

## 🛠️ How It Works

1. **Generate Synthetic Data**  
   - Uses Python (Faker, pandas), Excel, or similar tools.
   - E.g., `generate_hr_data.py` script outputs `employees.csv`.

2. **Run Data Quality Checks**  
   - Python script or Jupyter notebook reads raw CSV, applies validation rules, and outputs both a "clean" file and an "issue log" table (CSV or SQL).

3. **Data Lineage & Doc**  
   - Diagram (draw.io, markdown, or Python's Mermaid) showing all transformations.

4. **Visualize in Power BI or Tableau**  
   - Import clean data and issue log for out-of-the-box governance monitoring.

---

## 🚀 Getting Started

1. Clone the repo
git clone git@github.com:SrujanSShetty/Data-Governance---People-Data.git

text
2. Generate HR Data
python generate_hr_data.py

text
3. Run Quality Checks
python run_quality_checks.py

text
4. Load `clean_employees.csv` and `issue_log.csv` into Power BI or Tableau dashboard.

---

## 🖼️ Example Dashboard

![Dashboard Screenshot](coming soon)

---

## 📂 Project Structure

.
├── generate_hr_data.py # Synthetic data generator
├── run_quality_checks.py # Validation/audit script
├── employees.csv # Raw synthetic data
├── clean_employees.csv # Cleaned, valid data
├── issue_log.csv # Detected issues and audit events
├── lineage.md / lineage_diagram.png # Data lineage documentation
├── powerbi_dashboard.pbix # Power BI dashboard file
├── dashboard_example.png # Screenshot of BI dashboard
└── README.md

text

---

## 💬 FAQ

> **Is the data safe to use publicly?**  
> Yes! This repo only uses _synthetic (fake)_ data, generated on-demand with open-source code.

> **What could I reuse from this project?**  
> - Data quality validation templates
> - Audit log models and dashboard ideas
> - Synthetic data generation for teaching or test environments

---

## 📧 Questions?

Feel free to open an issue or connect on [LinkedIn](https://linkedin.com/in/srujanshetty) if you’d like to discuss data governance, audit, or synthetic data best practices!

---