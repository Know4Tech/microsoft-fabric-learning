# 🚀 My Microsoft Fabric Learning Journey

> A personal learning journal documenting my exploration of Microsoft Fabric, Data Engineering, and Apache Spark.

---

## 📚 Table of Contents

- [Overview of Data Engineering](#overview-of-data-engineering)
- [Lakehouse](#lakehouse)
  - [Lakehouse Overview](#lakehouse-overview)
  - [Table Section](#table-section)
  - [File Section](#file-section)
  - [Schemas](#schemas)
  - [Data Ingestion](#data-ingestion-into-lakehouse)
  - [Shortcuts](#shortcuts-in-lakehouse)
  - [Lakehouse as Streaming Sink](#lakehouse-as-streaming-sink)
  - [Monitoring Lakehouse](#monitor-lakehouse)
  - [Lakehouse Sharing](#lakehouse-sharing)
- [Spark Structured Streaming](#spark-structured-streaming)
- [Key Concepts Glossary](#key-concepts-glossary)

---

## Overview of Data Engineering

Data Engineering in Microsoft Fabric revolves around four core building blocks:

| Component | Purpose |
|---|---|
| **Lakehouse** | Store and manage structured and unstructured data in a single location |
| **Apache Spark Job Definition** | Submit batch/streaming jobs to a Spark cluster and apply transformation logic |
| **Notebook** | Create and share documents containing live code, equations, visualizations, and narrative text |
| **Data Pipeline** | Collect, process, and transform data from raw form to a format ready for analysis and decision-making |

---

## Lakehouse

### Lakehouse Overview

A **Lakehouse** is a unified data platform where you can store, manage, and analyze all your data in a single location — and easily share it across the entire enterprise.

**Key features:**
- ✅ Flexible and scalable — handles large data volumes of all types and sizes
- ✅ Built-in **SQL endpoint** that unlocks Data Warehouse capabilities on top of your Lakehouse with **no data movement**
- ✅ Addresses traditional Data Lake challenges by adding a **Delta Lake storage layer** directly on top of the cloud Data Lake

> 💡 **Think of it this way:** A Lakehouse combines the flexibility of a Data Lake (store anything) with the structure and query power of a Data Warehouse (SQL queries, ACID transactions).

---

### Table Section

The **Table section** is the managed, organized area within your Lakehouse.

- User-friendly representation of structured data
- Organized and governed to facilitate efficient data processing and analysis
- Contains all your tables, whether they were:
  - **Automatically generated** by Spark jobs or ingestion processes
  - **Explicitly created and registered** in the metastore

**Example table structure in a Lakehouse:**
```
wwilakehouse
├── Tables
│   ├── dimension_city
│   ├── dimension_customer
│   ├── dimension_date
│   ├── dimension_employee
│   ├── dimension_stock_item
│   └── fact_sale
└── Files
    └── wwi-raw-data
```

---

### File Section

The **File section** is the **unmanaged area** of your Lakehouse — think of it as the "landing zone."

- Where raw data first arrives before being processed
- Can hold files in formats like CSV, Parquet, JSON, etc.
- Data is ingested here from various external sources before transformation

> 💡 **Analogy:** If the Table section is your organized filing cabinet, the File section is your inbox — raw and unprocessed.

---

### Schemas

**Schemas** allow you to logically group tables together for:
- Better **data discovery**
- **Access control**
- Cleaner organization across teams or domains

**You can:**
- Store tables inside lakehouse schemas (e.g., `dbo`, `marketing`, `Contososervice`)
- Use **schema shortcuts** to bring in multiple tables from other sources

**Example:**
```
Bikestores
└── Tables
    ├── dbo
    │   ├── bicycle_sales_data
    │   ├── customers
    │   ├── inventory
    │   └── loyaltyprograms
    ├── Contososervice        ← Schema shortcut from another source
    │   ├── bicycles
    │   ├── maintenance_records
    │   └── owners
    └── marketing
```

---

### Data Ingestion into Lakehouse

You can ingest data into a Lakehouse through multiple methods:

| Method | Description |
|---|---|
| **Direct Upload** | Upload files directly from your computer |
| **Dataflows / Pipelines** | Connect to 200+ data sources, apply transformations, or copy petabyte-sized lakes |
| **Spark Code** | Use PySpark/Scala with available Spark libraries to connect to data sources |
| **Shortcuts** | Create pointers to existing data in OneLake or external storage — **no data movement required** |

> ⚠️ **Shortcuts behave exactly like hosted storage** — you can query and use the data as if it were physically there.

---

### Shortcuts in Lakehouse

**Shortcuts** allow you to reference data from other locations **without copying it**.

**Supported external storage sources:**
- `ADLS Gen2` (Azure Data Lake Storage Gen2)
- `AWS S3`
- Other Lakehouses and Workspaces within Microsoft Fabric

**Why use shortcuts?**
- Unify data from different Lakehouses and workspaces
- Zero data duplication — saves storage costs
- Changes in the source are immediately reflected

---

### Lakehouse as Streaming Sink

The Lakehouse can receive **real-time streaming data** using **Delta Lake** as the storage format.

**Delta Lake** is an open-source storage layer providing:
- **ACID transactions** (Atomicity, Consistency, Isolation, Durability)
- **Optimized Delta writes**
- **Optimized Write** (merges small files into larger ones)
- **Batching events** (groups incoming stream data efficiently)

**PySpark example — reading from Event Hubs and writing to Delta:**
```python
import pyspark.sql.functions as f
from pyspark.sql.types import *

# Read from Event Hub stream
df = spark \
  .readStream \
  .format("eventhubs") \
  .options(**ehConf) \
  .load()

# Define schema
Schema = StructType([
    StructField("column_name_01", StringType(), False),
    StructField("column_name_02", StringType(), False),
    StructField("column_name_03", DoubleType(), True),
    StructField("column_name_04", LongType(), True),
    StructField("column_name_05", LongType(), True)
])

# Transform and write to Delta table
rawData = df \
  .withColumn("bodyAsString", f.col("body").cast("string")) \
  .select(from_json("bodyAsString", Schema).alias("events")) \
  .select("events.*") \
  .writeStream \
  .format("delta") \
  .option("checkpointLocation", "Files/checkpoint") \
  .outputMode("append") \
  .toTable("deltaeventstable")
```

---

### Monitor Lakehouse

Starting from **Spark 3.1**, there is a built-in **Structured Streaming UI** to monitor your streaming jobs.

**Metrics you can track:**
| Metric | Description |
|---|---|
| **Input Rate** | How fast data is arriving |
| **Process Rate** | How fast data is being processed |
| **Input Rows** | Number of rows received |
| **Batch Duration** | Time taken per processing batch |
| **Operation Duration** | Total time for each streaming operation |

Access monitoring via: `Workspace → Notebook/Spark Job Definition → Recent Runs`

---

### Lakehouse Sharing

You can share your Lakehouse as a **data product** with other people in your organization.

**Sharing options:**
- Provide access **without adding users to your workspace**
- Grant access via:
  - **Spark** (direct read)
  - **SQL Endpoint** (SQL queries)
  - **Default semantic dataset** (Power BI reporting)
- Use **SQL Security** or custom permissions for SQL Endpoint access
- Discover accessible Lakehouses through the **OneLake catalog**

---

## Spark Structured Streaming

**Spark Structured Streaming** is a scalable, fault-tolerant stream processing engine built on Apache Spark.

**Core concept:** A live data stream is treated as a **table** where new data is continuously appended as new rows.

**How it works:**

```
Input Data Stream → Input Table → Query (Processing) → Results Table → External Datastore
```

1. New data arrives continuously from a stream source
2. It's appended to a virtual **Input Table**
3. A **Query** (transformation/aggregation) runs on it
4. Results are written to a **Results Table**
5. Output is sent to an **External Datastore** (e.g., Delta Lake, database, file system)

**Key advantage:** You write the same batch-style queries (SQL, DataFrame API) and Spark handles the streaming complexity for you.

---

## Key Concepts Glossary

| Term | Definition |
|---|---|
| **ETL** | Extract, Transform, Load — the process of pulling data from sources, cleaning/reshaping it, and loading it to a destination |
| **Apache Spark** | Open-source distributed data processing engine for large-scale batch and streaming workloads |
| **Microsoft Fabric** | Microsoft's unified analytics platform combining data engineering, science, and BI |
| **Delta Lake** | Open-source storage layer adding ACID transactions and reliability to cloud data lakes |
| **Lakehouse** | A hybrid architecture combining the flexibility of a Data Lake with the querying power of a Data Warehouse |
| **Data Pipeline** | Automated workflow that moves and transforms data from source to destination |
| **OneLake** | Microsoft Fabric's unified data lake — one central storage for all data in Fabric |
| **Metastore** | A catalog that tracks metadata about tables (schema, location, format) |
| **ACID** | Atomicity, Consistency, Isolation, Durability — properties ensuring reliable database transactions |
| **ADLS Gen2** | Azure Data Lake Storage Gen2 — Microsoft's scalable cloud storage for analytics |
| **Structured Streaming** | Spark's API for processing real-time streaming data using batch-like queries |
| **Schema** | A logical grouping/namespace for organizing related tables |
| **Shortcut** | A Fabric feature to reference external data without copying it into the Lakehouse |
| **SQL Endpoint** | A connection point that allows SQL queries to be run directly against Lakehouse tables |
| **Semantic Model** | A business-layer model that maps data for Power BI reporting |
| **PySpark** | Python API for Apache Spark |
| **Parquet** | A columnar storage file format optimized for big data processing |

---

## 📝 Notes & Personal Reflections

> *(Add your own notes, questions, and reflections here as you learn)*

---

## 🔗 Resources

- [Microsoft Fabric Documentation](https://learn.microsoft.com/en-us/fabric/)
- [Apache Spark Documentation](https://spark.apache.org/docs/latest/)
- [Delta Lake Documentation](https://docs.delta.io/latest/index.html)

---

*Last updated: April 2026*
