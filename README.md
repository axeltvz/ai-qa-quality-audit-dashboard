# AI Data Quality Audit & Reviewer Calibration Dashboard

End-to-end Quality Assurance and Business Intelligence project analyzing reviewer calibration, error severity trends across evaluation rounds, and production quality KPIs across **414 AI data contributors** and **15,877 production tasks**. Built using **Excel / Google Sheets**, **Python (Pandas)**, and **Looker Studio**.

🔗 **[View Interactive Looker Studio Dashboard](https://datastudio.google.com/reporting/394e7c3c-79b5-4028-8ad4-36b0904fffa3)**

---

## 📌 Business Context & Problem Statement
In large-scale AI data annotation pipelines, maintaining high ground-truth accuracy requires continuous quality auditing and reviewer calibration. Without centralized visibility into error patterns across evaluation rounds, minor and major rubric misinterpretations compound across production cycles, driving rework and lowering model training quality.

**Objective:** Consolidate raw QA audit logs and production KPIs, enforce strict PII anonymization and NDA governance, and build a two-page interactive BI dashboard to track calibration progress, root-cause defect categories, and contributor quality scores.

---

## 🛠️ Tech Stack & Workflow
1. **Data Structuring & Exploratory Analysis (Excel / Google Sheets):** Standardized audit log schemas, review statuses, and error taxonomies, and computed reviewer-level error severity distributions (`% of errors per reviewer`) for management reporting.
2. **ETL, PII Anonymization & Normalization (Python — Pandas):**
   - Built a deterministic ID mapping pipeline across worksheets (`Reviewer_01`–`Reviewer_XX`, `QC_Lead_01`–`QC_Lead_XX`, and `Trainer_001`–`Trainer_414`) to preserve referential integrity for cross-filtering without exposing Personally Identifiable Information (PII).
   - Standardized date formats (`YYYY-MM-DD`), enforced integer schemas on error counters, and stripped residual whitespace/empty records.
   - **NDA & Security Redaction:** Replaced internal annotation platform URLs (`Task Link`, `Reviews Tracker`) and private review documents (`Reviewer Notes`) with `"N/A"` to comply with Non-Disclosure Agreements (NDA) and decommissioned client environments.
3. **Interactive BI Reporting (Looker Studio):** Designed a two-page executive dashboard separating **QA Reviewer Calibration** (Page 1) from **Production Trainer Quality KPIs** (Page 2).

---

## 📊 Key Metrics & Analytical Findings

### 1. Reviewer Calibration & QA Audits (`164` Audits)
* **Audit Outcome Distribution:** **32.3%** achieved `First pass` approval (zero rework), **40.2%** `Passed with notes`, and **27.4%** required `Revise` due to rubric discrepancies.
* **Defect Volume Logged:** **44 Major Errors**, **137 Minor Errors**, and **100 General Comments** tracked across evaluation rounds to measure post-calibration error reduction.
* **Top Root-Cause Defect Categories:**
  * *Major Error Audits:* `Missing a minor error` (58 cases) and `Task-specific issue` (42 cases) accounted for the bulk of calibration gaps, followed by `Subjective issues penalized` (7) and `Misleading feedback` (4).
  * *Minor Error Audits:* `Missing a major error` (23 cases), `Misleading feedback` (6), `False FPSO` (5), and `Subjective issues penalized` (5).

### 2. Production Scale & Contributor Quality (`414` Trainers)
* **Production & Review Coverage:** **15,877** production tasks completed with **6,497** quality reviews audited (**51.0%** review coverage rate).
* **First-Pass Quality Benchmarks:** **75.1%** average First-Submission OK rate (`6,784` FSO tasks) and **11.4%** First-Pass Sign-Off rate (`1,104` FPSO tasks).
* **Production Error Footprint:** **817** total Major Errors, **10,368** Minor Errors, and **116** Lifetime Low-Quality (LQ) flags monitored across the active contributor pool.

---

## 🖼️ Dashboard Preview

### Page 1 — Reviewer Calibration & QA Audits
![Reviewer Calibration Dashboard](<img width="1261" height="837" alt="Page 1" src="https://github.com/user-attachments/assets/362a21e3-85ce-47aa-ada2-a34348f054a8" />
)

### Page 2 — Trainer Production & Quality KPIs
![Trainer Production KPIs](<img width="1252" height="826" alt="Page 2" src="https://github.com/user-attachments/assets/b165d2dc-7368-4165-981a-91c041dcfede" />
)

---

## 📂 Repository Structure
```text
ai-qa-quality-audit-dashboard/
├── README.md                                   # Project documentation, methodology & findings
├── data/
│   ├── reviewers_alignment_clean.csv           # Anonymized QA audit & round calibration logs
│   ├── chart_data_clean.csv                    # Normalized error severity & category dataset
│   └── trainer_production_metrics_clean.csv    # Anonymized production KPIs for 414 trainers
├── notebooks/
│   └── qa_data_anonymization_and_etl.ipynb     # Python (Pandas) PII anonymization & cleaning script
└── assets/
    ├── dashboard_overview.png                  # Looker Studio Page 1 preview
    └── trainer_kpis_detail.png                 # Looker Studio Page 2 preview
