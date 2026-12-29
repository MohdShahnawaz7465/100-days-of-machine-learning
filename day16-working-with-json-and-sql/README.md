# Day 16 — Working with JSON and SQL

Reading structured JSON data (local files and live API endpoints) and querying a MySQL database directly into a pandas DataFrame.

## What's Inside

| File | Description |
| --- | --- |
| [day16_json_and_sql.ipynb](day16_json_and_sql.ipynb) | 12 cells (9 code, 3 markdown) demonstrating `pd.read_json()` and `pd.read_sql_query()` |
| `train.json` | Recipe/ingredients JSON dataset (~13.1 MB) |

## Key Concepts & Walkthrough

- **Local JSON:** `pd.read_json('train.json')`.
- **Remote JSON API:** `pd.read_json('https://api.exchangerate-api.com/v4/latest/INR')` to load live currency exchange rates directly into a DataFrame.
- **SQL Querying:** Uses `mysql.connector.connect(host='localhost', user='root', password='', database='world')` and `pd.read_sql_query("SELECT * FROM countrylanguage", conn)`.

## Notes / Gotchas

- The SQL cells require a locally running MySQL server with the sample `world` database and `mysql-connector-python` installed.
- The remote exchange-rate call requires active internet access.

## Interview Quick-Hits

- **How do you handle deeply nested JSON in pandas?** `pd.read_json()` works best for flat arrays/objects; for nested payloads, load with Python's `json` module or `response.json()` and flatten with `pd.json_normalize()`.
- **Why prefer parameterized queries or SQLAlchemy with `pd.read_sql_query()`?** Prevents SQL injection and avoids pandas warnings about raw DBAPI2 connections.
