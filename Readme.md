# Project 2 — Multi-Source CSV ETL (Schema Normalization)

## Overview
This project demonstrates a common data engineering task:  
combining multiple CSV files from different sources with **inconsistent schemas** into a single, clean dataset.

The main focus is on **schema normalization, data consistency, and repeatable ETL logic**, not on data analysis or visualization.

---

## Problem Description
CSV files from different sources often contain:
- Different column names for the same meaning
- Different column orders
- Missing columns in some files
- Inconsistent date formats

Such datasets cannot be reliably analyzed or loaded into databases without proper transformation.

---

## Target Schema
All source files are normalized into the following schema:

| Column Name | Description |
|------------|-------------|
| `date` | Date of the event |
| `name` | Name of the entity |
| `production` | Numeric production value |

Each row represents **one event** with a consistent and predictable structure.

---

## Data Sources
This project uses multiple dummy CSV files to simulate real-world inconsistencies.

Example differences between sources:
- `date`, `tanggal`, `tgl`
- `employee_name`, `nama`, `nama_karyawan`
- `production`, `hasil`, `jumlah`

> Note: All CSV files in this repository are simplified dummy data  
> created solely to demonstrate ETL and schema normalization logic.

---

## ETL Approach

### Extract
- Load multiple CSV files from a directory using a file loop

### Transform
- Standardize column names using a predefined mapping
- Handle missing columns safely by filling with null values
- Normalize date formats into a consistent representation
- Ensure numeric columns are properly typed

### Load
- Combine all transformed records into a single dataset
- Output is ready for database ingestion or downstream analytics

---

## Project Structure
project-2-multi-source-csv-etl/
│
├── data/
│ ├── source_a.csv
│ ├── source_b.csv
│ └── source_c.csv
│
├── etl_pipeline.ipynb
└── README.md

---

## Engineering Focus
This project emphasizes:
- Schema-first design
- Repeatable and resilient ETL logic
- Safe handling of inconsistent real-world data
- Separation between data preparation and data analysis

---

## Outcome
The final dataset:
- Has a consistent schema across all records
- Is safe to load into relational databases
- Can be reused for analytics and reporting
- Eliminates ambiguity caused by inconsistent source formats

---

## Key Takeaway
> **Good data engineering ensures that downstream analysis is based on  
> clean, consistent, and trustworthy data.**