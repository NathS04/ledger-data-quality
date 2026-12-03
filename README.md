# Ledger Data Quality — Python and SQL Pipeline

> A personal portfolio project using 10,150 synthetic transactions to demonstrate financial-data ingestion, validation, reconciliation and exception reporting. Python and pandas standardise CSV and Excel exports into SQLite; control checks and screening rules produce inspectable CSV outputs.

[Portfolio — Future](https://future-nathaniel.pages.dev/) · [About Nathaniel Sebastian](https://github.com/NathS04)


`Python` · `SQL` · `SQLite` · `pandas` · `Reconciliation` · `Benford Screening` · `Data Controls` · `Power BI Ready`

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue.svg)](https://python.org)
[![CI](https://github.com/NathS04/ledger-data-quality/actions/workflows/ci.yml/badge.svg)](https://github.com/NathS04/ledger-data-quality/actions/workflows/ci.yml)

> **Scope:** All financial data and findings are synthetic. This is not a client engagement. Duplicate matches and Benford distributions are screening signals for investigation, not proof of fraud.

---

## Run and inspect the controls

In a Python 3.11+ virtual environment, install `requirements.txt` and run `python -m src.run_pipeline` from the repository root. Inspect the [reconciliation output](outputs/reconciliation.csv) and [findings summary](outputs/EXECUTIVE_FINDINGS.md) for the synthetic fixture.

The [upstream invoice desk handoff](#upstream-invoice-review-desk) adds one approved synthetic record. The [recorded result](https://github.com/NathS04/invoice-po-exception-desk/blob/main/portfolio-ledger/verification.json) shows **10,150 → 10,151 → 10,151** transactions before import, after import and after replay.

## 20-second project view

| Dimension | Details |
| :--- | :--- |
| **Input Data** | Generated CSV and Excel exports: 10,150 synthetic transactions with deliberately injected defects. |
| **Pipeline Architecture** | Python ingestion → standardisation & cleansing → SQLite database → data quality & control testing → anomaly detection → exception reporting. |
| **Data Controls** | Completeness (>95% threshold), uniqueness (transaction ID deduplication), referential integrity (vendor master reconciliation). |
| **Reconciliation** | Period ledger balance check reconciled against independent control totals within a strict **£0.01 tolerance**. |
| **Analytics & Screening** | Duplicate-payment candidates using repeated vendor ID, invoice number and amount; Benford leading-digit chi-square screening. |
| **Reporting Outputs** | Exception CSVs, KPI metrics, reconciliation detail and Benford frequencies. A guide explains how to build a Power BI dashboard from these outputs. |

---

## Why this matters

> **Technical data controls convert raw financial exports into decision-grade information.**

In technical consulting and solutions engineering, clients rarely present clean, ready-to-use data. The core challenge is not merely writing SQL queries, but building automated controls that verify data integrity, reconcile disjoint sources, and highlight exact operational anomalies so analysts and auditors know precisely where to investigate.

---

## Workflow

```mermaid
flowchart TD
    A[Raw CSV and Excel exports] --> B[Ingest]
    B --> C[Clean and standardise]
    C --> D[(SQLite ledger)]
    D --> E[Controls and reconciliation]
    D --> F[Duplicate and Benford screening]
    E --> G[Exception and KPI outputs]
    F --> G
    G --> H[Power BI Desktop]
```

---

## Audit & Analytics Value

| Audit objective | Analytics performed | Decision support |
|---|---|---|
| **Risk assessment** | Profiles missing critical fields, orphan vendors, duplicate-payment candidates, and unusual first-digit distributions. | Focuses walkthroughs, substantive procedures, and discussions with process owners on higher-risk populations. |
| **Controls testing** | Tests transaction completeness, transaction-ID uniqueness, and vendor-master referential integrity. | Helps assess whether data-entry, interface, and master-data controls need further testing or remediation. |
| **Financial-data reconciliation** | Compares actual totals by GL account with independent control totals using a £0.01 tolerance. | Establishes whether the ledger population can be relied upon and identifies accounts requiring reconciliation. |
| **Stakeholder decisions** | Produces KPIs, exception-level data, reconciliation detail, and a concise findings report. | Gives finance leadership and those charged with governance an evidence-led basis for prioritising remediation. |

---

## Audit Analytics Coverage

| Procedure | What it tests |
|---|---|
| **Completeness** | Critical transaction ID, vendor, date, and amount fields are populated. |
| **Uniqueness** | Transaction IDs appear only once. |
| **Referential integrity** | Every populated vendor ID exists in the vendor master. |
| **Reconciliation** | Actual GL-account totals tie to independently generated control totals within £0.01. |
| **Duplicate-payment screening** | Vendor, invoice number, and amount combinations are repeated. |
| **Benford screening** | First-digit frequencies are compared with Benford's expected distribution. |

---

## Quickstart & Local Execution

Python 3.11 or newer is recommended.

```bash
git clone https://github.com/NathS04/ledger-data-quality.git
cd ledger-data-quality

python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
python -m src.run_pipeline
python -m pytest -q
```

The run is deterministic: fixed random seeds regenerate 10,150 synthetic transactions with deliberately planted missing fields, orphan vendor references, duplicate-payment candidates, reconciliation differences, and an elevated digit-9 pattern. Run against the existing raw exports without regenerating them with:

```bash
python -m src.run_pipeline --no-regen
```

---

## Upstream invoice review desk

The [Invoice & PO Exception Desk](https://github.com/NathS04/invoice-po-exception-desk) matches invoices to POs, records reviewer decisions and exports approved rows for this pipeline. Follow its [two-repository quickstart](https://github.com/NathS04/invoice-po-exception-desk#quickstart--invoice-desk-to-ledger) for the synthetic handoff. Use a disposable clone of this ledger.

The desk adapter writes a `data/raw/transactions_desk_*.csv` input with the ledger columns below. The vendor ID must exist in `vendors.csv`, and the selected GL account must exist in `control_totals.csv`. The adapter writes a day-first date and GBP amount.

```csv
transaction_id,vendor_id,invoice_number,txn_date,amount,currency,gl_account,description
```

Use `python -m src.run_pipeline --no-regen` after staging. The ledger rebuilds SQLite from the raw inputs and records the staged filename as `__source_file`. The adapter reuses the same staged file and transaction ID for a same-content replay. A `desk_provenance_*.csv` sidecar links that ID to the desk batch, invoice record and PO. Its name sits outside the pipeline's `transactions_*` input pattern.

Read `outputs/reconciliation.csv` for the GL-account tie-out. The independent control total stays fixed when the synthetic payment is added, so the resulting variance is part of the demonstration.

---

## Findings and Outputs

- [`outputs/EXECUTIVE_FINDINGS.md`](outputs/EXECUTIVE_FINDINGS.md) — concise audit findings, risk interpretation, and recommended follow-up actions.
- `data/processed/ledger.db` — generated local SQLite database (not committed).
- `outputs/kpis.csv` — dashboard KPI row.
- `outputs/exceptions_report.csv` — consolidated transaction-level exceptions.
- `outputs/benford.csv` — observed and expected first-digit frequencies.
- `outputs/reconciliation.csv` — GL-account control-total tie-out detail.
- `src/queries.sql` — analyst queries for vendor spend, monthly trends, GL totals, duplicate payments, and orphan vendors.

---

## Power BI Desktop Integration

[`outputs/DASHBOARD.md`](outputs/DASHBOARD.md) contains the step-by-step Power BI Desktop build instructions. This repository includes reproducible source CSVs and dashboard build instructions; it does not include a completed `.pbix` dashboard. Connect Power BI Desktop to `outputs/kpis.csv`, `outputs/exceptions_report.csv`, and `outputs/benford.csv` or directly to `data/processed/ledger.db`.

---

## Interpretation and Limitations

- The data and findings are synthetic; they demonstrate an audit-analytics workflow rather than describe a real organisation.
- Duplicate matches are candidates for investigation, not confirmed duplicate payments.
- **Benford analysis is a screening method, not proof of fraud, error, or misconduct.** Interpret any unusual distribution with transaction-level evidence, business-process knowledge, and control evidence.
- The reconciliation tolerance is a demonstrative £0.01 and should be agreed with the engagement team for a real audit.

---

## Related Portfolio Work

- [Policy Copilot](https://github.com/NathS04/policy_copilot_submission) — Academic policy-question-answering prototype with evidence checks and evaluation
- [EventHub](https://github.com/NathS04/comp3011-cw1-api) — Academic FastAPI event and RSVP API with authentication and provenance
- [Search Engine Tool](https://github.com/NathS04/comp3011-cw2-api) — Web Crawler, Positional Inverted Index & TF-IDF Ranking Engine

