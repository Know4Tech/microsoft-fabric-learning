# 🔄 OneLake Shortcut Transformations

> Session notes covering OneLake Shortcut Transformations — a Public Preview feature that brings AI-powered transformations directly into OneLake shortcuts.

---

## 📚 Table of Contents

- [What are OneLake Shortcut Transformations?](#what-are-onelake-shortcut-transformations)
- [How It Works — Step by Step](#how-it-works--step-by-step)
  - [Step 1: Browse the Lakehouse](#step-1-browse-the-lakehouse)
  - [Step 2: Create a New Shortcut](#step-2-create-a-new-shortcut)
  - [Step 3: Select a Data Source](#step-3-select-a-data-source)
  - [Step 4: Browse and Select Data](#step-4-browse-and-select-data)
  - [Step 5: Apply Transformation (Optional)](#step-5-apply-transformation-optional)
  - [Step 6: Review and Create](#step-6-review-and-create)
- [Shortcut Sources Available](#shortcut-sources-available)
- [Key Concepts](#key-concepts)
- [Personal Notes & Reflections](#personal-notes--reflections)

---

## What are OneLake Shortcut Transformations?

> ⚠️ **Status: Public Preview** — This feature is still being rolled out and may change.

**OneLake Shortcut Transformations** extend the standard Shortcut feature by allowing you to apply an **AI-powered transformation** as data flows from the source folder to the destination folder in OneLake — without moving or copying the original data.

### Standard Shortcut vs Shortcut with AI Transform

| | Standard Shortcut | Shortcut + AI Transform |
|---|---|---|
| **What it does** | Creates a pointer from source → destination | Creates a pointer AND applies a transformation |
| **Data movement** | None | None (transformed view only) |
| **Destination format** | Same as source | Converted (e.g., CSV → Delta table) |
| **Auto-sync** | ✅ Yes | ✅ Yes — tracks all changes automatically |
| **Use case** | Reference data as-is | Reference data in a query-ready format |

```
Standard:   Source Folder ──shortcut──────────────▶ Destination Folder (OneLake)

With AI:    Source Folder ──shortcut + AI Transform▶ Destination Folder f(x) (OneLake)
```

**Key benefits:**
- AI Transformations are **built directly into OneLake** — no extra tools needed
- Simply shortcut to a source folder and **add a transformation definition**
- Destination **automatically tracks all changes** in the source and stays in sync

---

## How It Works — Step by Step

### Step 1: Browse the Lakehouse

In your Lakehouse Explorer you can see your structure. In this example:

```
support_call_transcripts
├── Tables
│   └── customerreturns
└── Files
    ├── daily_sales        ← shortcut folder (highlighted in blue/green)
    ├── original_transcripts
    └── redacted_transcripts
```

- The **`daily_sales`** folder contains raw CSV files (e.g., `509.csv`, `510.csv`)
- Each CSV contains sales transaction data with columns like:
  `ProductKey, SalesTerritoryKey, CustomerKey, PromotionKey, ordermonth, orderyear, orderday, OrderQuantity, SalesAmount, TaxAmt, Freight, TotalProductCost, SaleYear, ...`

---

### Step 2: Create a New Shortcut

Right-click on a folder in the Files section → select **"New shortcut"**

This opens the **New shortcut** dialog.

---

### Step 3: Select a Data Source

The shortcut wizard shows two categories of sources:

**Internal sources:**
| Source | Platform |
|---|---|
| Microsoft OneLake | Fabric |

**External sources:**
| Source | Platform |
|---|---|
| Amazon S3 | AWS |
| Amazon S3 Compatible | Generic Connector |
| Azure Data Lake Storage Gen2 | Azure |
| Google Cloud Storage | GCP |
| Azure Blob Storage *(Preview)* | Azure Blob |

> 💡 In this example, we select **Microsoft OneLake** to shortcut data from another Lakehouse within Fabric.

---

### Step 4: Browse and Select Data

After selecting the source type, you browse your OneLake catalog to find the data:

- You can filter by: **All**, **Endorsed in your org**, **My data**, **Favorites**
- Each item shows: Name, Type, Capacity Region, Owner, Location, Endorsement

In this example we navigate to:
```
support_call_transcripts → Files → daily_sales
```
Which contains:
- `509.csv` — modified Thu, 15 May 2025
- `510.csv` — modified Thu, 15 May 2025

✅ Select the `daily_sales` folder → click **Next**

---

### Step 5: Apply Transformation (Optional)

This is where **Shortcut Transformations** come in!

Since the source data is CSV but Delta format is preferred for querying, the system shows:

> **🤖 Auto-transform applied — Transform from CSV to Delta**
> *"Data was auto-transformed since it was in the wrong format. You can revert changes if you don't want to apply the transform."*

**Transform settings:**
| Setting | Value |
|---|---|
| **Delimiter** | Comma |
| **Use first row as headers** | On ✅ |
| **Connect to access data** | Create new connection |

You can also click **"Revert changes"** if you want to keep the original CSV format instead.

---

### Step 6: Review and Create

The final confirmation screen shows a summary before creating:

| Field | Value |
|---|---|
| **Shortcut location** | `support_call_transcripts > Tables` |
| **Target file format** | CSV |
| **Source file format** | Delta table |
| **Shortcut Name** | `daily_sales` |
| **Source** | `support_call_transcripts > Files > daily_sales` |
| **Status** | Yet to create |

Click **"Create"** — the shortcut is now live and will automatically sync with the source! 🎉

---

## Shortcut Sources Available

When creating a new shortcut you can connect to:

```
Internal (within Fabric)
└── Microsoft OneLake

External (outside Fabric)
├── Amazon S3 (AWS)
├── Amazon S3 Compatible (Generic)
├── Azure Data Lake Storage Gen2
├── Google Cloud Storage (GCP)
└── Azure Blob Storage (Preview)
```

---

## Key Concepts

| Term | Definition |
|---|---|
| **Shortcut Transformation** | An extension of shortcuts that applies an AI transformation as data flows from source to destination |
| **Auto-transform** | Automatic detection and conversion of file formats (e.g., CSV → Delta) during shortcut creation |
| **Delta table** | The target format — columnar, ACID-compliant, and optimized for querying in Fabric |
| **CSV** | Comma-Separated Values — a common raw data format, not optimized for analytics queries |
| **Delimiter** | The character used to separate values in a CSV file (usually a comma `,`) |
| **OneLake catalog** | The central directory of all data assets within your Microsoft Fabric environment |
| **Endorsed data** | Data assets that have been officially validated or certified within your organization |
| **Shortcut location** | Where the shortcut (and transformed data) will appear in the destination Lakehouse |

---

## Personal Notes & Reflections

> *(Add your own notes, questions, and reflections here)*

**Things to explore further:**
- [ ] What other transformation types are available beyond CSV → Delta?
- [ ] How does auto-sync work when new CSV files are added to the source folder?
- [ ] What happens if the source CSV schema changes — does the Delta shortcut update automatically?
- [ ] Can transformations be applied to non-CSV formats (e.g., JSON, Parquet)?

---

*Last updated: April 2026*
