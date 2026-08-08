# Multi-Source Schema Standardization Pipeline

> Standardizing inconsistent data structures from multiple sources into a single, predictable schema through repeatable ETL logic.

| Project | Details |
|----------|---------|
| **Business Domain** | Multi-Source Data Integration |
| **Project Type** | Schema Standardization Pipeline |
| **Primary Capability** | Data Integration & Schema Normalization |
| **Data Source** | Multiple CSV Files |
| **Architecture** | ETL |
| **Output** | Unified Analytics-Ready Dataset |
| **Status** | ✅ Completed |

---

# Overview

Operational data often comes from multiple systems, teams, or files that represent the same business information using different structures.

One source may use `date`, another `tanggal`, and another `tgl`. The same problem can occur with entity names, production values, column ordering, data types, and missing fields.

Although the underlying information has the same meaning, these structural differences prevent the datasets from being reliably combined or consumed by downstream systems.

This project demonstrates how multiple inconsistent CSV schemas can be standardized into a single, predictable data structure through a repeatable ETL pipeline.

---

# Business Problem

Data collected from different sources rarely follows the same schema.

Even when multiple datasets represent the same business process, they may contain:

- Different column names for the same business meaning
- Different column ordering
- Missing columns in some sources
- Inconsistent date formats
- Inconsistent numeric data types

For example, three sources may represent the same fields differently:

| Business Meaning | Source A | Source B | Source C |
|------------------|----------|----------|----------|
| Date | `date` | `tanggal` | `tgl` |
| Employee | `employee_name` | `nama` | `nama_karyawan` |
| Production | `production` | `hasil` | `jumlah` |

Without standardization, downstream processes must understand every source-specific schema individually.

This creates unnecessary complexity and makes reliable integration, database loading, and analytics more difficult.

---

# Solution

This project implements a schema-first ETL pipeline that maps multiple source structures into one predefined target schema.

The pipeline:

- Reads multiple CSV files from a directory
- Identifies source-specific column structures
- Maps different column names into standardized business fields
- Safely handles missing columns
- Normalizes date representations
- Enforces numeric data types
- Combines standardized records into one unified dataset

Instead of forcing downstream consumers to understand each source format, the pipeline creates a consistent data contract that all incoming records must follow.

---

# ETL Workflow

```text
          Source A CSV
          date
          employee_name
          production
                │
                │
          Source B CSV
          tanggal
          nama
          hasil
                │
                │
          Source C CSV
          tgl
          nama_karyawan
          jumlah
                │
                ▼
        ┌─────────────────┐
        │     Extract     │
        │  Read CSV Files │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Schema Mapping  │
        │ Source → Target │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │   Standardize   │
        │ Dates / Types / │
        │ Missing Columns │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │     Combine     │
        │ Standardized    │
        │    Records      │
        └────────┬────────┘
                 │
                 ▼
          Unified Dataset
```

---

# Target Schema

Instead of allowing every source to define its own downstream structure, the pipeline establishes a canonical target schema.

| Column | Description | Expected Type |
|--------|-------------|---------------|
| `date` | Date of the event | Date |
| `name` | Name of the entity | String |
| `production` | Production value | Numeric |

The transformation ensures that every output record follows this structure regardless of how the original source represents the data.

---

# Schema Mapping

Source-specific fields are translated into standardized business fields.

Example mapping:

```text
date
tanggal          ──────► date
tgl


employee_name
nama             ──────► name
nama_karyawan


production
hasil            ──────► production
jumlah
```

This separates the source representation from the downstream data model.

If another source follows a different naming convention, its fields can be mapped into the same target schema without changing the structure expected by downstream consumers.

---

# Engineering Decisions

## Why Schema-First Design?

The target structure is defined before individual sources are processed.

This creates a predictable output contract and prevents downstream systems from becoming dependent on source-specific naming conventions.

---

## Why Use Explicit Schema Mapping?

Automatically assuming that similarly positioned columns have the same meaning is unreliable.

Explicit mapping makes the relationship between source fields and standardized business fields clear and maintainable.

---

## Why Handle Missing Columns?

Not every source is guaranteed to provide every expected field.

Instead of allowing the pipeline to fail immediately because a column is absent, missing fields are safely represented as null values so the output schema remains consistent.

---

## Why Normalize Data Types?

Matching column names alone does not guarantee compatible data.

Dates and numeric values must also follow predictable types before datasets can be safely combined or loaded into downstream systems.

---

# Data Standardization

The transformation process standardizes both **structure** and **representation**.

### Column Names

Different source names are mapped into canonical field names.

```text
tanggal → date
nama_karyawan → name
hasil → production
```

### Missing Fields

Missing expected columns are created with null values to preserve the target schema.

### Dates

Different date representations are converted into a consistent date format.

### Numeric Values

Production values are converted into a consistent numeric type before datasets are combined.

---

# Input vs Output

## Before Standardization

```text
Source A
date | employee_name | production

Source B
tanggal | nama | hasil

Source C
tgl | nama_karyawan | jumlah
```

Each dataset is understandable individually, but downstream consumers must know the schema of every source.

## After Standardization

```text
date | name | production
```

All records now follow the same predictable structure regardless of their original source.

---

# Engineering Highlights

- Designed a canonical target schema for multi-source data integration
- Implemented explicit source-to-target schema mapping
- Standardized inconsistent column names across multiple CSV sources
- Safely handled missing fields while preserving output structure
- Normalized date and numeric representations
- Built repeatable ETL logic for combining heterogeneous datasets
- Produced a unified dataset ready for database ingestion or downstream analytics

---

# Outcome

The final dataset:

- Follows one consistent schema across all source records
- Removes source-specific naming ambiguity
- Provides predictable data types for downstream processing
- Can be loaded into relational databases
- Can be reused for analytics and reporting
- Reduces downstream dependency on individual source formats

The result is a reusable integration pattern where source differences are resolved during ingestion rather than repeatedly handled by downstream consumers.

---

# Tech Stack

| Component | Technology |
|-----------|------------|
| Programming | Python |
| Data Processing | Pandas |
| Source Format | CSV |
| Development | Jupyter Notebook |
| Output | Unified Standardized Dataset |

---

# Project Structure

```text
multi-source-schema-standardization/
│
├── data/
│   ├── source_a.csv
│   ├── source_b.csv
│   └── source_c.csv
│
├── etl_pipeline.ipynb
└── README.md
```

---

# Future Improvements

Potential extensions of this project include:

- External configuration files for source-to-target mappings
- Automated schema validation before transformation
- Error logging for invalid records
- Support for additional source formats
- Database or cloud warehouse loading
- Pipeline scheduling and monitoring

---

# Key Takeaway

Different sources do not need to look the same.

A reliable data pipeline ensures they **mean the same thing before downstream systems use them.**
