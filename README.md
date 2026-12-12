# Loan Delinquency Prediction

Research notebook for forecasting credit union loan delinquency rates using NCUA Call Report data.

## Data

Quarterly NCUA 5300 Call Report ZIP files are stored in `data/raw/`.

Local derived files (not tracked in git):

- `data/extracted/` — unzipped Call Report folders
- `data/processed/` — prepared panel dataset (`credit_union_panel.parquet`)

Source: [NCUA Call Report Data](https://ncua.gov/analysis/credit-union-corporate-call-report-data)

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt