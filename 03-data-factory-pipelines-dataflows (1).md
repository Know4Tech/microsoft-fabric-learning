# 🏭 Data Integration and Transformation with Data Factory in Microsoft Fabric

> Session notes covering Data Factory in Microsoft Fabric — including Data Pipelines, Dataflow Gen2, Copy Job, Apache Airflow, and Copilot integration.

---

## 📚 Table of Contents

- [What is Data Factory in Microsoft Fabric?](#what-is-data-factory-in-microsoft-fabric)
- [Data Pipelines](#data-pipelines)
  - [Copy Data Activity](#copy-data-activity)
  - [Copy Data Assistant](#copy-data-assistant)
  - [Parameters and Expressions](#parameters-and-expressions)
  - [Pipelines with Materialized Views](#pipelines-with-materialized-views)
  - [Monitor Pipeline Runs](#monitor-data-pipeline-runs)
- [Dataflow Gen2](#dataflow-gen2)
  - [Get Data for Your Dataflow](#get-data-for-your-dataflow)
  - [Incremental Refresh](#incremental-refresh-in-dataflow-gen2)
  - [Fast Copy](#fast-copy)
  - [Integrate Dataflows Gen2 and Pipelines](#integrate-dataflows-gen2-and-pipelines)
  - [CI/CD and GIT Integration](#set-up-dataflow-gen2-with-cicd-and-git-integration)
- [Copy Job](#copy-job)
- [Apache Airflow Jobs](#apache-airflow-jobs)
- [Copilot in Data Factory](#copilot-in-data-factory)
- [Key Concepts Glossary](#key-concepts-glossary)
- [Personal Notes & Reflections](#personal-notes--reflections)

---

## What is Data Factory in Microsoft Fabric?

**Data Factory** is Microsoft Fabric's data integration and transformation platform. It is built on top of **OneLake** and powered by **AI-powered Intelligence**.

It consists of three core pillars:

```
┌─────────────────────┐    ┌─────────────────────────────┐    ┌──────────────────────────┐
│  Best-in-class      │    │     Core Capabilities       │    │  Deployment &            │
│  Connectivity       │───▶│  ┌─────────────────────┐   │───▶│  Observability           │
│                     │    │  │   Data Movement      │   │    │                          │
│  - Salesforce       │    │  ├─────────────────────┤   │    │  - Monitoring            │
│  - SQL Server       │    │  │   Orchestration      │   │    │  - CI/CD                 │
│  - SharePoint       │    │  ├─────────────────────┤   │    │  - Deployment Pipelines  │
│  - Oracle           │    │  │   Transformation     │   │    │  - Synapse Analytics     │
│  - Azure Services   │    │  └─────────────────────┘   │    │  - Snowflake             │
└─────────────────────┘    └─────────────────────────────┘    └──────────────────────────┘
                                        │
                              ☁️ OneLake (unified storage)
                                        │
                          🤖 AI-powered Intelligence
```

---

## Data Pipelines

**Data Pipelines** are low-code **data orchestration** tools — an evolution of **Azure Data Factory** pipelines.

**Key features:**
- **Rich library of activities** — Copy data, Notebook, Dataflow, Lookup, SQL Script, Stored procedure, If condition, For each, Email, Teams, and more
- **Integrated with Fabric CI/CD** — version control and deployment support
- **Jumpstart with Copy Assistant** — guided wizard for quick setup
- **Pipeline templates** — pre-built patterns for common scenarios

> 💡 **Think of a Pipeline as a workflow manager** — it connects and sequences multiple activities together, like: look up a table → iterate over folders → copy data → validate schema → send a Teams notification.

---

### Copy Data Activity

The **Copy Data activity** is the most fundamental activity in a pipeline. It ingests data from an external source into a Lakehouse file or table.

**What it does:**
- Ingest data from an external source into a **Lakehouse file or table**
- Can be combined with other activities to create a **repeatable data ingestion process**
- Has **built-in connectors** for access to hundreds of data stores

**Copy Data wizard steps:**
```
1. Choose data source
2. Connect to data source  ← (select file, format settings, preview data)
3. Choose data destination
4. Connect to data destination
5. Review + save
```

**Supported file settings when connecting:**
| Setting | Example value |
|---|---|
| File format | DelimitedText (CSV) |
| Column delimiter | Comma |
| Row delimiter | Line feed (`\n`) |
| First row as header | ✅ Yes |

---

### Copy Data Assistant

The **Copy Data Assistant** is a **guided copy wizard** to easily ingest data from various sources to desired destinations — no coding needed.

**How to access it:**
- In a pipeline, click **"Copy data" → "Use copy assistant"**
- Or from the pipeline home screen, choose **"Copy data assistant"**

**Starting options:**
| Option | Description |
|---|---|
| **Pipeline activity** | Automate data orchestration using rich no-code activities |
| **Copy data assistant** | Follow guided steps to copy data into Microsoft Fabric |
| **Practice with sample data** | Quickly build a pipeline using a predefined template |
| **Templates** | Generate a new data pipeline using a predefined scenario |

**Available sample datasets include:**
- COVID-19 Data Lake (CSV, JSON, Parquet)
- NYC Taxi - Green (Parquet)
- Diabetes (Parquet)
- Public Holidays (Parquet)
- Retail Data Model from Wide World Importers (Parquet)

**Supported data source categories:**
`All categories | Workspace | Azure | Database | File | Generic protocol | NoSQL | Services and apps`

---

### Parameters and Expressions

**Parameters and expressions** allow you to build flexible, reusable pipelines without hard-coding values.

**Why use them?**
- Build more flexible **ETL or ELT** solutions
- **Minimize hard coding** in your pipeline logic
- **Pass external values** into pipelines at runtime

**How parameter values are interpreted:**

| Parameter value | Result |
|---|---|
| `"parameters"` | The literal string `parameters` is returned |
| `"parameters[1]"` | The literal string `parameters[1]` is returned |
| `"@@"` | A 1-character string containing `@` is returned |
| `" @"` | A 2-character string containing ` @` is returned |

> 💡 **Use `@` expressions** to dynamically reference pipeline parameters, system variables, or function outputs at runtime. For example: `@pipeline().parameters.fileName`

---

### Pipelines with Materialized Views

A **materialized view** is an aggregation query over a source table (or over another materialized view). It represents a **single summarize statement**.

**Two types of materialized views:**
- **Empty materialized view** — starts fresh, no historical data backfill
- **Materialized view based on existing records** — includes historical data from the source table

**Kusto query language example for referencing a materialized view named `ViewName`:**
```kusto
cluster('cluster1').database('db').ViewName
cluster('cluster1').database('*').ViewName
database('*').ViewName
database('DB*').ViewName
database('*').materialized_view('ViewName')
database('DB*').materialized_view('ViewName')
```

---

### Monitor Data Pipeline Runs

The **Monitoring Hub** lets you track all pipeline runs across your workspaces.

**What you can do:**
- **Export your monitoring data**
- **View performance details** for each activity run

**Run statuses available:**
- ✅ Succeeded
- ❌ Failed
- 🔵 In progress
- ⬜ Not started
- ⭕ Cancelled
- ⚪ Unknown

**Filter options:** Item name, Item type, Status, Start time, Submitted by, Location

**Copy data details panel shows:**
| Metric | Example value |
|---|---|
| Source | Azure Blob Storage |
| Destination | Lakehouse |
| Data read | 394,593 KB |
| Data written | 298,931 KB |
| Files read / written | 1 / 1 |
| Rows read / written | 69,557 / 69,557 |
| Status | ✅ Succeeded |

---

## Dataflow Gen2

**Dataflow Gen2** is the next generation of **Power BI Dataflows** — a low-code tool for ETL and ELT built on **Power Query Online**.

**Key capabilities:**
- **Low-code ETL & ELT** — visual transformation interface
- **Rich library of transformations** — filter, merge, pivot, group, and more
- **Scalable data flows** — handles large datasets efficiently
- **Output data destinations** — write results to Azure SQL Database, Data Warehouse, Lakehouse, and more

> 💡 **Dataflow Gen2 vs Pipelines:** Dataflows are best for **data transformation** (cleaning, reshaping). Pipelines are best for **orchestration** (sequencing and scheduling multiple tasks). They work best together!

---

### Get Data for Your Dataflow

Dataflows (Gen2) connect to data sources and perform transformations in **Power Query Online**.

**How to add a data source:** Click `Get data` in the ribbon

**Available new sources (quick access):**
- Excel workbook
- Dataflows
- SQL Server database
- Text/CSV
- Web page
- Blank query
- More... (hundreds of additional connectors)

**Full source chooser categories:**
`All | Workspace | Azure | Database | File | + more`

---

### Incremental Refresh in Dataflow Gen2

> ⚠️ **Preview feature**

**Incremental refresh** allows your dataflow to only process **new or updated data** instead of reloading everything from scratch each time.

**Benefits:**
- ⏱️ Reduce refresh times
- 🔒 Enhance reliability
- 💡 Minimize resource usage

**Configuration settings:**
| Setting | Example |
|---|---|
| Filter column | `OrderDate` (Date/DateTime column) |
| Extract data from the past | `2 Weeks` |
| Bucket size | `Day` |
| Detect new data by | `ModifiedDate` column changes |

**Supported destinations for incremental refresh:**
- Fabric Warehouse
- Azure SQL Database
- Azure Synapse Analytics

---

### Fast Copy

**Fast Copy** is a performance optimization feature in Dataflow Gen2 that automatically scales processing for large datasets.

**Key points:**
- Ingest **terabytes of data** with the easy experience of dataflows
- Uses the **scalable back-end of the pipeline Copy Activity** under the hood
- Dataflows **automatically switch** to the fast copy back-end when data size exceeds a threshold — no manual action needed

> 💡 **You get the simplicity of Dataflows + the raw power of pipeline Copy Activity** — the best of both worlds, automatically.

---

### Integrate Dataflows Gen2 and Pipelines

You can embed a **Dataflow Gen2** as an activity inside a **Pipeline** — useful when you need to perform additional operations on transformed data.

**Common activities in Data Engineering / Data Factory pipelines:**
- Copy data
- Incorporate Dataflow
- Add Notebook
- Get metadata
- Execute a script or stored procedure

**Scheduling options for pipeline runs:**
- By the minute
- Hourly
- Daily
- Weekly
- Monthly

---

### Set Up Dataflow Gen2 with CI/CD and GIT Integration

> ⚠️ **Preview feature**

When creating a new Dataflow Gen2, you can enable **Git integration** to connect it to a version-controlled repository.

**What this enables:**
- Create, edit, and manage dataflows in a **Git repository** connected to your Fabric workspace
- **Automate deployment** of dataflows from your workspace to other workspaces
- Use Fabric settings and scheduler to **refresh and edit** settings for Dataflow Gen2

**How to enable:** Check the box `"Enable Git integration and deployment pipeline scenarios (preview)"` when creating a new Dataflow Gen2.

---

## Copy Job

**Copy Job** is a dedicated tool for large-scale, incremental data copying — designed for high-throughput scenarios.

**Key features:**
- **Incremental copying** with minimal manual intervention
- **Full flexibility** to control your data movement
- **Large-scale parallelism** — maximizes data transfer throughput

**Copy Job wizard steps:**
```
1. Choose data source
2. Choose data
3. Choose data destination
4. Map to destination
5. Settings
6. Review + save
```

**Example summary:**
| | Source | Destination |
|---|---|---|
| **Connection** | Azure SQL Database | Mylakehouse (Lakehouse) |
| **Number of tables** | 10 | 10 |

> 💡 **Copy Job vs Copy Data Activity:** Copy Job is better for ongoing, large-scale replication (like database mirroring). Copy Data Activity is better for one-time or scheduled pipeline steps.

---

## Apache Airflow Jobs

**Apache Airflow Jobs** in Microsoft Fabric is the next generation of Data Factory's **Workflow Orchestration Manager**.

**What it offers:**
- A **SaaS-like experience** to run DAGs in a fully managed Apache Airflow environment
- Write your DAG files in Python and run them directly in Fabric

**Example DAG (helloworld.py):**
```python
from datetime import datetime
from airflow import DAG
from airflow.operators.bash import BashOperator

# Define default arguments
default_args = {
    'owner': 'airflow',
    'depends_on_past': False,
    'start_date': datetime(2023, 5, 1),
    'email_on_failure': False,
    'email_on_retry': False,
    'retries': 1
}

# Instantiate the DAG object
with DAG(
    'hello_world_dag',
    default_args=default_args,
    description='A simple Hello World DAG',
    schedule_interval=None,
    catchup=False
) as dag:
    # Define the tasks
    hello_task = BashOperator(
        task_id='hello_world_task',
        bash_command='echo "Hello, World!"'
    )

    hello_task
```

> 💡 **DAG = Directed Acyclic Graph** — a way of defining task dependencies. Task A must complete before Task B starts, etc.

---

## Copilot in Data Factory

**Copilot** is Microsoft's AI assistant integrated directly into Data Factory for intelligent pipeline and dataflow creation.

**What Copilot can do:**
- 💬 **Chat to describe data transformations** in natural language — Copilot generates the pipeline steps
- 🤖 **Tap into Azure OpenAI** capabilities as data transformation steps
- 📅 **Schedule, run, and manage** dataflows using natural language commands

**Example Copilot interaction:**
> *"Source connection of 'copy0' (Copy) is 'demosql-blogdemo' (AzureSqlDatabase); Destination connection of 'copy0' (Copy) is 'LakehouseDemo' (Lakehouse)"*

> 💡 This means instead of manually configuring each field in a Copy activity, you can describe what you want in plain English and Copilot sets it up for you.

---

## Key Concepts Glossary

| Term | Definition |
|---|---|
| **Data Factory** | Microsoft Fabric's data integration and transformation platform |
| **Data Pipeline** | Low-code orchestration tool for sequencing and automating data activities |
| **Copy Data Activity** | A pipeline activity that moves data from a source to a destination |
| **Copy Assistant** | Guided wizard for setting up copy activities without writing code |
| **Copy Job** | A large-scale incremental data copying tool with high parallelism |
| **Dataflow Gen2** | Next-gen Power BI Dataflows — low-code ETL/ELT using Power Query Online |
| **Power Query Online** | Microsoft's low-code data transformation interface |
| **Incremental Refresh** | Only processing new/updated data instead of full reloads |
| **Fast Copy** | Automatic backend optimization for large-scale dataflow processing |
| **Materialized View** | A pre-computed aggregation query stored for faster query performance |
| **Parameters** | Dynamic values passed into pipelines to avoid hard-coding |
| **Expressions** | `@`-prefixed formulas used in pipelines to reference dynamic values |
| **Apache Airflow** | Open-source workflow orchestration platform using Python DAGs |
| **DAG** | Directed Acyclic Graph — defines task ordering and dependencies |
| **Copilot** | AI assistant in Fabric that generates pipeline/dataflow steps from natural language |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build, test, deploy |
| **ELT** | Extract, Load, Transform — load raw data first, then transform at destination |
| **Kusto** | Query language used for Azure Data Explorer / Real-Time Analytics |
| **Monitoring Hub** | Central dashboard to track pipeline run statuses across workspaces |

---

## Personal Notes & Reflections

> *(Add your own notes, questions, and reflections here)*

**Things to explore further:**
- [ ] What is the difference between ETL and ELT in practice?
- [ ] When should I use a Pipeline vs a Dataflow Gen2?
- [ ] How does Fast Copy decide when to switch back-ends automatically?
- [ ] How do I connect Apache Airflow to external systems in Fabric?
- [ ] Can Copilot generate entire multi-step pipelines from scratch?

---

*Last updated: April 2026*
