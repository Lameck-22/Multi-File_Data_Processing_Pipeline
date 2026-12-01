# Multi-File Data Processing Pipeline

An automated ETL (Extract, Transform, Load) pipeline built in Python to discover, validate, clean, and consolidate daily Point-of-Sale (POS) transaction CSV files from Soko Fresh Supermarkets branches across Nairobi, Mombasa, Kisumu, and Nakuru.

## 📋 Problem Statement

Every night, branch till systems export daily sales data into a shared directory. However, raw exports frequently contain operational anomalies:
* Missing or blank required fields.
* Invalid numerical entries (zero or negative quantities/prices).
* Duplicate transaction IDs caused by system retries across different days/files.
* Schema drift (a recent POS upgrade renamed a column in newer exports).

This pipeline automates the ingestion process—isolating trustworthy records for the finance team while generating an auditable, row-level rejection log and operational summary so branch managers can resolve data issues at the source.

---

## ✨ Key Features

* **Dynamic File Discovery:** Uses `pathlib.Path.glob` to automatically locate and chronologically sort all matching `transactions_*.csv` files without requiring code changes as new files arrive.
* **Schema Validation & Alias Mapping:** Validates headers using Python `set` operations and handles known POS column renames gracefully.
* **Multi-Reason Row Auditing:** Evaluates every row for blank fields, invalid numbers, and cross-file duplicate `transaction_id`s—capturing *all* failure reasons per record rather than failing on the first error.
* **Pure-Python Data Cleaning:** Strips whitespace, casts numeric fields to integers, and computes `line_total` using standard library data structures (`dict`, `set`, and comprehensions) without heavy third-party dependencies.
* **100% Data Accountability:** Guarantees zero silent data loss (`Total Rows Read == Accepted Rows + Rejected Rows`).

---

## 📂 Project Structure

```text
Multi-File_Data_Processing_Pipeline/
├── data/                                # Input directory for daily branch CSVs
│   └── transactions_YYYY-MM-DD.csv
├── output/                              # Generated pipeline artifacts
│   ├── consolidated_transactions.csv    # Clean, deduplicated valid records
│   ├── rejected_transactions.csv        # Invalid rows with source tracking & failure reasons
│   └── summary.txt                      # Operational run summary
├── pipeline.py                          # Main ETL pipeline script
├── requirements.txt                     # Python dependencies
└── README.md                            # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites
* Python 3.8 or higher

### Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Multi-File_Data_Processing_Pipeline
   ```

2. **(Optional) Set up a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Run the pipeline:**
   Place your `transactions_*.csv` files inside the `data/` folder and execute:
   ```bash
   python pipeline.py
   ```

---

## 🛠️ Pipeline Architecture & Design Decisions

1. **Ingestion (`discover_files` & `read_transactions`)**
   * Scans `data/` for `transactions_*.csv` sorted chronologically.
   * Reads rows using Python's `csv` module while injecting metadata (`source_file` and `line_number`) into every record for downstream traceability.

2. **Schema Validation (`validate_columns`)**
   * **Design Decision — Known Alias Mapping vs. Full File Rejection:** When the POS upgrade altered a column name, rejecting the entire file would block valid branch revenue from reaching finance reports. Instead, `validate_columns` uses `set` difference checks to verify required columns and maps known legacy/upgraded column aliases to the canonical schema. If an unrecognized or missing required column remains after alias resolution, the file is safely rejected.

3. **Validation & Deduplication (`find_problems`)**
   * Tracks `seen_ids` in a `set` across all files processed in a single run.
   * Checks for missing values, non-positive quantities/prices, and duplicate transaction IDs, returning a complete list of every validation rule violated by a given row.

4. **Transformation (`clean_row`)**
   * Uses dictionary/list comprehensions to strip leading/trailing whitespace, converts `quantity` and `unit_price` to `int`, and appends a calculated `line_total` (`quantity * unit_price`).

5. **Outputs & Reconciliation (`build_summary`)**
   * **`output/consolidated_transactions.csv`**: Contains all clean, unique transactions along with their `source_file`.
   * **`output/rejected_transactions.csv`**: Contains every refused row with its `source_file`, `line_number`, and all rejection reasons joined into a single audit column.
   * **`output/summary.txt`**: Prints to the console and saves a reconciliation report detailing files processed, rows read, accepted vs. rejected counts, and top rejection reasons.
