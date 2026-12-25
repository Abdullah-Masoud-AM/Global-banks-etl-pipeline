# Global-banks-etl-pipeline
End-to-end Python ETL pipeline that scrapes global bank market capitalization data, converts currencies (USD, GBP, EUR, INR), and loads it into CSV and SQLite with logging and SQL queries.


# Largest Global Banks — ETL Pipeline

An end-to-end **Extract, Transform, Load (ETL)** pipeline built in Python that scrapes market capitalization data for the world's largest banks, converts valuations into multiple currencies, exports the results to CSV and SQLite, logs execution progress, and runs analytical SQL queries.

## Overview

The pipeline automates the following workflow:

1. **Logging (`log_progress`)**: Records timestamped progress messages throughout each stage of execution[cite: 2].
2. **Extraction (`extract`)**: Fetches an archived Wikipedia snapshot of *List of largest banks*, locates the **"By market capitalization"** table using `BeautifulSoup`, cleans market cap values (removing `$` and commas), and loads `Name` and `MC_USD_Billion` into a `pandas` DataFrame[cite: 2].
3. **Transformation (`transform`)**: Reads currency exchange rates (`GBP`, `EUR`, `INR`) from `exchange_rate.csv` and adds `MC_GBP_Billion`, `MC_EUR_Billion`, and `MC_INR_Billion` columns rounded to two decimal places[cite: 2].
4. **Loading (`load_to_csv` & `load_to_db`)**: Saves the transformed dataset to `Largest_banks_data.csv` and writes it to the `Largest_banks` table inside the SQLite database `Banks.db`[cite: 1, 2].
5. **Querying (`run_queries`)**: Executes SQL queries against `Banks.db` (such as viewing all records, calculating average market cap in GBP, and listing top banks) and closes the database connection[cite: 1, 2].

## Repository Contents

* **ETL Notebook (`.ipynb`)**: Contains the modular Python functions (`log_progress`, `extract`, `transform`, `load_to_csv`, `load_to_db`, `run_queries`) and end-to-end pipeline execution[cite: 2].
* **`Banks.db`**: SQLite database storing the `Largest_banks` table with market capitalization figures across USD, GBP, EUR, and INR[cite: 1, 2].
* **`exchange_rate.csv`**: Exchange rate lookup table used during currency conversion[cite: 2].
* **`Data_Frame.csv`**: CSV data file associated with DataFrame exports.
* **`etl_project_log.txt`**: Execution log tracking timestamps and status messages across extraction, transformation, loading, and querying steps[cite: 3].

## Tech Stack

* **Python** (`pandas`, `requests`, `beautifulsoup4`, `sqlite3`, `datetime`)[cite: 2]
* **SQLite** for local relational storage and SQL querying[cite: 1, 2]
