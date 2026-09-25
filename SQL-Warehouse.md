# SQL Warehouse

The SQL Warehouse provides an in-browser SQL analysis environment.

## Core Workflow

```text
Dataset
 ↓
SQL Table
 ↓
Write Query
 ↓
Execute
 ↓
Inspect Result
 ↓
Save Query
 ↓
Export / Reuse
```

## SQL Features

### Query Execution

Users can write and execute SQL queries against the active analytical data.

### Saved Queries

Queries can be saved with custom names.

### Query History

Recently executed queries are retained during the session.

The history can record:

* SQL
* Execution duration
* Timestamp

### Auto Refresh

Queries can be executed automatically at a configured interval.

### Data Quality

SQL automation is integrated with data-quality checks.

### ETL

The SQL environment is connected to an ETL-oriented workflow for repeatable data preparation.

## Example SQL

```sql
SELECT
    category,
    SUM(revenue) AS total_revenue
FROM data
GROUP BY category
ORDER BY total_revenue DESC;
```
