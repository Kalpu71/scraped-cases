# Scraped Cases

A collection of **50 scraped Indian High Court cases** from the eCourts platform. Each case is identified by its **CNR (Case Number Record)** and stored in its own directory.

## Data Source

All case data has been scraped from the [eCourts Services](https://ecourts.gov.in/) portal, covering High Courts across multiple Indian states.

## Courts Covered

| Code | Court |
|------|-------|
| APHC | High Court of Andhra Pradesh |
| GJHC | High Court of Gujarat |
| HCBM | High Court of Bombay |
| HCMA | High Court of Madras |
| JKHC | High Court of Jammu & Kashmir |
| KAHC | High Court of Karnataka |
| MLHC | High Court of Meghalaya |
| ODHC | High Court of Odisha |
| PHHC | High Court of Punjab & Haryana |
| WBCH | High Court of Calcutta (West Bengal) |

## Directory Structure

Each case folder (named by CNR number) contains the following files:

```
<CNR_NUMBER>/
├── raw.json              # Raw scraped data directly from eCourts
├── structured.json       # Cleaned and structured case data
├── summary.json          # AI-generated case summary and order summaries
├── screenshot_1.jpg      # Screenshot of the case page on eCourts
├── Save_as_HTML_1.html   # Saved HTML of the case page
└── orders/               # Court order PDFs
    ├── DD-MM-YYYY.pdf    # Each order named by its date
    └── ...
```

### File Descriptions

- **`raw.json`** — The unprocessed data as scraped from the eCourts website, including case details, petitioner/respondent info, hearing history, and order metadata.

- **`structured.json`** — Parsed and organized version of the raw data with clearly separated fields:
  - Filing and registration details (number, date)
  - Case status (stage, disposition, coram, bench type)
  - Petitioners and respondents with their advocates
  - Applicable acts and sections
  - Hearing history with dates, judges, and purposes
  - Order metadata (number, judge, date)
  - Document filings and objections
  - Case category classification

- **`summary.json`** — AI-generated summaries containing:
  - Overall case narrative summary
  - Per-order summaries with extracted details (judges, parties, precedents cited, advocates)

- **`screenshot_1.jpg`** — Visual capture of the case page from the eCourts portal.

- **`Save_as_HTML_1.html`** — Full HTML snapshot of the case page for offline reference.

- **`orders/`** — Directory containing the actual court order PDFs, each named by the date the order was passed (format: `DD-MM-YYYY.pdf`).

## Case Count by Court

| Court | Cases |
|-------|-------|
| ODHC (Odisha) | 13 |
| HCMA (Madras) | 10 |
| WBCH (Calcutta) | 8 |
| PHHC (Punjab & Haryana) | 6 |
| JKHC (Jammu & Kashmir) | 4 |
| GJHC (Gujarat) | 3 |
| MLHC (Meghalaya) | 2 |
| APHC (Andhra Pradesh) | 1 |
| HCBM (Bombay) | 1 |
| KAHC (Karnataka) | 1 |
| **Total** | **50** |
