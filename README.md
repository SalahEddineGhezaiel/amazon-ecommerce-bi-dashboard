# Projet BI — Amazon India E-Commerce Sales

End-to-end Business Intelligence pipeline: **Python ETL (Google Colab) → star schema → Power BI dashboard**.
Academic project, 5ème ING Data Science & Génie Logiciel, 2026/2027 (Dr-Ing. Nedya Boufares).

## Dataset
- Source: [Kaggle — Unlock Profits with E-Commerce Sales Data](https://www.kaggle.com/datasets/thedevastator/unlock-profits-with-e-commerce-sales-data)
- File used: `Amazon Sale Report.csv` (128,975 orders × 24 columns, 31 March – 29 June 2022, INR).
  The other files of the Kaggle dataset (stock, price lists, P&L) are not used: they do not share a clean key with the orders and are not needed by the business requirements.

## Structure
```
data/raw/      raw Kaggle file, never modified (git-ignored, see download link above)
data/clean/    outputs of the notebook: star schema CSVs, quarantine, cleaning log, data dictionary
notebooks/     the Colab notebook (deliverable)
powerbi/       .pbix dashboard + PDF export
```

## Principles
- The raw file is read-only: re-running the notebook from scratch always produces the same outputs.
- BI, not ML: values keep their business units and labels (no scaling, no normalisation, no label encoding).
- No silent data loss: rejected rows go to a quarantine file with a reason; every cleaning step is logged.

## Run locally
```powershell
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
```
Then open the notebook in VS Code / Jupyter with the `.venv` kernel.

## Run on Google Colab
Upload the notebook, then upload `Amazon Sale Report.csv` when the setup cell asks for it (or mount Google Drive).
