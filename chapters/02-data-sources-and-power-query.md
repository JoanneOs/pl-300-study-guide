
# Chapter 2 — Connecting to Data Sources and Power Query

**PL-300 | Microsoft Power BI Data Analyst Associate**

Before building a report, you need reliable, clean, and well-organized data. This chapter explains how to connect to data, choose storage modes, and prepare information using Power Query.

## Learning Objectives

By the end of this chapter, you should be able to:

- Connect to different data sources.
- Choose an appropriate storage mode.
- Configure credentials and privacy levels.
- Apply core Power Query transformations.
- Differentiate Merge and Append.
- Understand query folding, data profiling, parameters, and gateways.

## Table of Contents

- [2.1 Connecting to Data Sources](#21-connecting-to-data-sources)
- [2.2 Connectors vs. Storage Modes](#22-connectors-vs-storage-modes)
- [2.3 Choosing a Storage Mode](#23-choosing-a-storage-mode)
- [2.4 Credentials and Privacy Levels](#24-credentials-and-privacy-levels)
- [2.5 Introduction to Power Query](#25-introduction-to-power-query)
- [2.6 Merge vs. Append](#26-merge-vs-append)
- [2.7 Query Folding](#27-query-folding)
- [2.8 Data Profiling](#28-data-profiling)
- [2.9 Parameters](#29-parameters)
- [2.10 Data Gateways](#210-data-gateways)
- [2.11 Hands-On Lab](#211-hands-on-lab)
- [2.12 Common Exam Mistakes](#212-common-exam-mistakes)
- [2.13 PL-300 Quick Reference](#213-pl-300-quick-reference)
- [2.14 Knowledge Check](#214-knowledge-check)
- [2.15 Chapter Completion Checklist](#215-chapter-completion-checklist)
- [2.16 Official Learning Resources](#216-official-learning-resources)

---

## 2.1 Connecting to Data Sources

Power BI supports many types of data sources.

| Category | Examples |
| :--- | :--- |
| **Files** | Excel, CSV, JSON, PDF |
| **Databases** | SQL Server, MySQL, PostgreSQL, Oracle |
| **Cloud Services** | Azure SQL, SharePoint, Dataverse |
| **Online Services** | Salesforce, Google Analytics |
| **Existing Models** | Power BI semantic models |

### Running Example — Trailside Bikes

Trailside Bikes stores information in three different places:

- Monthly sales in **Excel**.
- Inventory in **SQL Server**.
- Employee schedules in **SharePoint**.

Instead of reviewing each source separately, the analyst brings relevant data together in Power BI.

### How to Connect

1. Open Power BI Desktop.
2. Select **Home → Get data**.
3. Choose the appropriate connector.
4. Provide the required connection information.
5. Select the required tables or files.
6. Choose **Load** or **Transform data**, when available.

- **Load:** Use the selected data with the chosen connection mode.
- **Transform data:** Review and prepare the data in Power Query first.

---

## 2.2 Connectors vs. Storage Modes

These are two different decisions.

| Concept | Question It Answers | Example |
| :--- | :--- | :--- |
| **Connector** | Where does the data come from? | SQL Server |
| **Storage Mode** | How does Power BI access the data? | Import or DirectQuery |

SQL Server, for example, supports both Import and DirectQuery.

Not every connector supports every storage mode.

> **Remember:** The connector identifies the source. The storage mode determines how Power BI accesses its data.

---

## 2.3 Choosing a Storage Mode

| Mode | How It Works | Main Consideration |
| :--- | :--- | :--- |
| **Import** | Stores a copy of the data in the model | Fast analysis; requires refresh to reflect source changes |
| **DirectQuery** | Queries the underlying source when needed | Depends on source performance |
| **Dual** | Can behave as Import or DirectQuery | Useful for dimension tables in composite models |
| **Direct Lake** | Accesses supported Delta tables in Fabric OneLake | Requires supported Fabric infrastructure |

### Import

Trailside Bikes sends a sales report every morning using the previous day's transactions.

Import is a good choice because the business does not need constantly updated data.

Imported data can be refreshed manually or on a schedule.

### DirectQuery

The inventory manager needs to check frequently changing stock levels in a SQL database.

DirectQuery may be appropriate because Power BI queries the database when visuals request data.

However, DirectQuery does not guarantee real-time results. Performance depends on the source, network, caching, and report configuration.

### Dual and Composite Models

A composite model can combine different storage modes or DirectQuery tables from different sources.

| Table | Storage Mode |
| :--- | :--- |
| Products | Dual |
| Inventory Transactions | DirectQuery |
| Monthly Budget | Import |

Setting a dimension table to Dual may improve performance, depending on the model design and supported data sources.

> **Exam Tip:** Import is often preferred when data freshness requirements allow it. Consider DirectQuery when importing data is impractical or source-level access is important.

---

## 2.4 Credentials and Privacy Levels

Power BI needs appropriate credentials to connect to protected data sources.

Review connection settings:

**File → Options and settings → Data source settings**

Credentials may include a database login, Windows authentication, or an organizational account, depending on the connector.

### Privacy Levels

| Level | Appropriate Use |
| :--- | :--- |
| **Public** | Openly available information |
| **Organizational** | Internal information shared within a trusted organization |
| **Private** | Sensitive or confidential information |

Privacy levels help prevent unintended data transfers when combining sources.

**Example:** Public weather information and confidential employee records should not automatically receive the same privacy classification.

> **Exam Tip:** Privacy levels protect data during source combinations. They are not the same as row-level security (RLS).

---

## 2.5 Introduction to Power Query

Power Query is used to prepare and transform data before analysis.

It uses the **M language**, which Power Query generates automatically as you perform transformations.

```mermaid
flowchart LR
    A[Data Source] --> B[Power Query]
    B --> C[Semantic Model]
    C --> D[Report]
```

Each transformation is recorded under **Applied Steps**.

You can review, modify, or remove steps without changing the original source file.

### Common Transformations

| Transformation | Example |
| :--- | :--- |
| Change Data Type | Convert quantity from text to number |
| Trim | Remove unnecessary spaces |
| Remove Columns | Exclude fields that are not needed |
| Filter Rows | Keep completed transactions |
| Replace Values | Standardize inconsistent product names |
| Remove Duplicates | Remove confirmed duplicate transactions |
| Split Column | Separate city and state |
| Group By | Calculate total quantity by product |
| Pivot | Turn category values into columns |
| Unpivot | Convert multiple columns into rows |

> **Remember:** Prepare the data in Power Query. Calculate business metrics using DAX.

---

## 2.6 Merge vs. Append

Both operations combine data, but they solve different problems.

| Merge | Append |
| :--- | :--- |
| Joins tables using matching values | Stacks rows from multiple tables |
| Similar to SQL JOIN | Similar to SQL UNION ALL |
| Adds related information | Combines additional records |

### Merge Example

Trailside Bikes has two tables.

**Inventory**

| ProductID | Stock |
| :--- | ---: |
| P01 | 25 |
| P02 | 40 |

**Products**

| ProductID | Product |
| :--- | :--- |
| P01 | Helmet |
| P02 | Bike Lock |

Merge both tables using ProductID, then expand the Product column.

**Result**

| ProductID | Stock | Product |
| :--- | ---: | :--- |
| P01 | 25 | Helmet |
| P02 | 40 | Bike Lock |

### Common Join Types

| Join Type | Result |
| :--- | :--- |
| **Left Outer** | All left-table rows and matching right-table information |
| **Right Outer** | All right-table rows and matching left-table information |
| **Inner** | Matching rows only |
| **Full Outer** | All rows from both tables |
| **Left Anti** | Left-table rows without a match |
| **Right Anti** | Right-table rows without a match |

Ensure matching columns have compatible data types. Also check for duplicate keys, which can unexpectedly increase the number of rows after expanding a merged table.

### Append Example

Trailside Bikes receives sales records from two stores.

```text
North Store Sales
        +
South Store Sales
        =
Combined Sales
```

Power Query matches appended columns by **column name**, not column position.

Missing columns receive null values.

> **Exam Tip:** Need additional product information? Merge. Need additional sales records? Append.

---

## 2.7 Query Folding

Query folding occurs when Power Query sends supported transformation operations to the underlying data source for processing.

### Example

The analyst needs completed bicycle orders from SQL Server.

Instead of retrieving every order and filtering locally, Power Query may translate the filter into a query such as:

```sql
SELECT *
FROM Orders
WHERE OrderStatus = 'Completed';
```

### Benefits

- Reduces unnecessary data transfers.
- Can improve refresh performance.
- Reduces local processing.

### Important Considerations

- Not every source supports query folding.
- Not every transformation can be folded.
- Some complex custom transformations can interrupt folding.
- **View Native Query**, when available, can help inspect folding.

> **Remember:** Let the data source perform supported processing whenever practical.

---

## 2.8 Data Profiling

Before cleaning data, understand its quality.

In Power Query Editor, select **View** and enable the profiling tools.

| Tool | Purpose |
| :--- | :--- |
| **Column Quality** | Identifies valid, empty, and error values |
| **Column Distribution** | Shows value frequency, distinct values, and unique values |
| **Column Profile** | Displays detailed statistics for a selected column |

### Distinct vs. Unique

Consider these product values:

```text
Helmet, Helmet, Bike Lock, Light
```

- **Distinct values:** 3 different products.
- **Unique values:** 2 products that appear exactly once.

### Example

Profiling the inventory table reveals:

- Missing ProductIDs.
- Negative stock quantities.
- Unexpected product categories.

These issues should be investigated before creating reports.

> **Exam Tip:** Power Query profiles the first 1,000 rows by default. Select profiling based on the entire dataset when you need complete results.

---

## 2.9 Parameters

A parameter is a configurable value that can be reused in a Power Query transformation.

### Example

Trailside Bikes wants to filter sales using a starting date.

Create a parameter named `StartDate`.

| Setting | Value |
| :--- | :--- |
| Name | StartDate |
| Type | Date |
| Current Value | January 1, 2026 |

The analyst can change the starting date without rewriting the query.

### Common Uses

- Changing file paths.
- Changing server or database names.
- Filtering data by dates.
- Configuring incremental refresh.

To create a parameter:

**Power Query → Home → Manage Parameters → New Parameter**

---

## 2.10 Data Gateways

A gateway provides a secure connection between Microsoft cloud services and supported data sources within a private network.

```mermaid
flowchart LR
    A[Local SQL Server] --> B[Data Gateway]
    B --> C[Power BI Service]
```

| Data Source | Gateway Typically Required? |
| :--- | :--- |
| Local SQL Server | Yes |
| Internal network file share | Yes |
| SharePoint Online | No |
| Publicly accessible Azure SQL | Usually no |

### Gateway Types

| Type | Purpose |
| :--- | :--- |
| **Personal** | Individual Power BI Import-model refreshes |
| **Standard** | Shared organizational connections, refresh, and supported DirectQuery scenarios |

Personal mode does not support DirectQuery.

> **Remember:** A gateway acts as a bridge when the Power BI Service cannot directly reach a supported data source.

---

## 2.11 Hands-On Lab

### Trailside Bikes — Combine Store Sales

**Objective:** Combine sales from two locations and add product details using Power Query.

### Step 1 — Create Three Tables

Open Power BI Desktop and use **Home → Enter data** to create each table.

**NorthSales**

| SaleID | ProductID | Quantity |
| :--- | :--- | ---: |
| S201 | P01 | 2 |
| S202 | P02 | 3 |

**SouthSales**

| SaleID | ProductID | Quantity |
| :--- | :--- | ---: |
| S203 | P01 | 1 |
| S204 | P03 | 4 |

**Products**

| ProductID | Product | UnitPrice |
| :--- | :--- | ---: |
| P01 | Helmet | 35 |
| P02 | Bike Lock | 20 |
| P03 | Light | 15 |

### Step 2 — Prepare the Data

Open **Transform data**.

- Set ProductID to Text in all three tables.
- Set Quantity to Whole Number.
- Set UnitPrice to Fixed Decimal Number.
- Trim ProductID in all three tables.

### Step 3 — Append Sales

1. Select **Append Queries as New**.
2. Combine NorthSales and SouthSales.
3. Name the new query `CombinedSales`.

Expected result: **4 rows**.

### Step 4 — Merge Product Information

1. Select CombinedSales.
2. Select Merge Queries.
3. Choose Products as the second table.
4. Match ProductID in both tables.
5. Select Left Outer as the join type.
6. Expand Product and UnitPrice.
7. Clear the original column name prefix option.

### Step 5 — Calculate Revenue

Select **Add Column → Custom Column**.

Name the column `Revenue`.

Enter this Power Query M expression:

```powerquery
[Quantity] * [UnitPrice]
```

Set Revenue to Fixed Decimal Number.

For this exercise, assume the product prices are fixed.

### Expected Results

| SaleID | Product | Quantity | Revenue |
| :--- | :--- | ---: | ---: |
| S201 | Helmet | 2 | $70 |
| S202 | Bike Lock | 3 | $60 |
| S203 | Helmet | 1 | $35 |
| S204 | Light | 4 | $60 |
| **Total** | | **10** | **$225** |

### Challenge

Create a reference of CombinedSales and name it `ProductRevenue`.

Use **Group By** to calculate the sum of Revenue for each product.

| Product | Total Revenue |
| :--- | ---: |
| Helmet | $105 |
| Bike Lock | $60 |
| Light | $60 |

**Highest-revenue product: Helmet.**

Select **Close & Apply** when finished.

---

## 2.12 Common Exam Mistakes

| Incorrect Assumption | Correct Understanding |
| :--- | :--- |
| DirectQuery is always faster | Performance depends on the source and report |
| Import data updates automatically | Imported data requires refresh |
| Merge and Append are interchangeable | Merge joins related information; Append stacks records |
| Appended columns match by position | Power Query matches column names |
| All transformations support folding | Folding depends on the connector and transformation |
| Profiling always checks every row | The default is the first 1,000 rows |
| Every data source requires a gateway | Directly accessible cloud sources usually do not |

---

## 2.13 PL-300 Quick Reference

| If the question asks about... | Think... |
| :--- | :--- |
| Fast analysis using stored data | Import |
| Querying the underlying source | DirectQuery |
| Fabric OneLake Delta tables | Direct Lake |
| Combining different storage modes | Composite Model |
| Adding related information | Merge |
| Stacking records | Append |
| Finding unmatched records | Anti Join |
| Converting columns into rows | Unpivot |
| Delegating transformations to the source | Query Folding |
| Identifying missing or error values | Column Quality |
| Finding distinct and unique values | Column Distribution |
| Changing a configurable query value | Parameter |
| Connecting to an internal database | Gateway |

---

## 2.14 Knowledge Check

Try answering these questions before reviewing the answers.

### Question 1

A company needs fast reports and accepts a nightly data refresh. Which storage mode should it use?

- A. DirectQuery
- B. Import
- C. Gateway
- D. Dual

### Question 2

An analyst needs to combine twelve monthly sales files into one table. Which operation should be used?

- A. Merge
- B. Pivot
- C. Append
- D. Split Column

### Question 3

Which join identifies sales records that have no matching product, when Sales is the left table?

- A. Left Anti
- B. Inner
- C. Left Outer
- D. Full Outer

### Question 4

Power Query sends a filtering operation to SQL Server for processing. What is this called?

- A. Incremental refresh
- B. Query folding
- C. DAX evaluation
- D. Data profiling

### Question 5

Which profiling tool identifies valid, empty, and error values?

- A. Column Quality
- B. Column Distribution
- C. Merge Queries
- D. Parameter

### Question 6

An Excel source file changes location every month. What could make the query easier to maintain?

- A. Measure
- B. Dashboard
- C. Parameter
- D. Relationship

### Question 7

Power BI Service must refresh data from an internal SQL Server that it cannot directly access. What is required?

- A. Slicer
- B. Gateway
- C. Calculated column
- D. Bookmark

### Question 8

Which operation converts separate January, February, and March columns into month and sales-value rows?

- A. Pivot
- B. Merge
- C. Unpivot
- D. Group By

### Question 9

Two tables have the same column names but different column positions. What happens when they are appended?

- A. Columns match by position
- B. Columns match by name
- C. Both tables are deleted
- D. Append is not supported

### Question 10

An analyst needs to access confidential organizational data alongside a public data source. Which configuration helps prevent unintended information transfers?

- A. Report theme
- B. Bookmarks
- C. Privacy levels
- D. Visual interactions

### Answer Key

<details>
<summary>Click to reveal the answers</summary>

| Question | Answer | Explanation |
| :--- | :--- | :--- |
| 1 | **B** | Import provides fast reporting when scheduled refresh is sufficient. |
| 2 | **C** | Append stacks records from multiple tables. |
| 3 | **A** | Left Anti returns left-table rows without a match. |
| 4 | **B** | Query folding delegates supported transformations to the source. |
| 5 | **A** | Column Quality identifies valid, empty, and error values. |
| 6 | **C** | Parameters make query values configurable. |
| 7 | **B** | A gateway connects the Service to supported private-network sources. |
| 8 | **C** | Unpivot converts columns into rows. |
| 9 | **B** | Append matches columns by their names. |
| 10 | **C** | Privacy levels help prevent unintended information transfers. |

</details>

**Personal study goal: Score at least 9 out of 10 before moving forward.**

---

## 2.15 Chapter Completion Checklist

- [ ] I can connect Power BI to different data sources.
- [ ] I understand connectors and storage modes.
- [ ] I can explain Import, DirectQuery, Dual, and Direct Lake.
- [ ] I understand credentials and privacy levels.
- [ ] I can distinguish Merge and Append.
- [ ] I understand common join types.
- [ ] I can explain query folding.
- [ ] I can use Power Query profiling tools.
- [ ] I understand parameters and gateways.
- [ ] I completed the Trailside Bikes lab.
- [ ] I completed the knowledge check.

---

## 2.16 Official Learning Resources

- [Official PL-300 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Power BI Storage Modes](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-storage-mode)
- [Composite Models](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-composite-models)
- [Query Folding](https://learn.microsoft.com/en-us/power-query/query-folding-basics)
- [Data Profiling Tools](https://learn.microsoft.com/en-us/power-query/data-profiling-tools)
- [Merge Queries](https://learn.microsoft.com/en-us/power-query/merge-queries-overview)
- [Append Queries](https://learn.microsoft.com/en-us/power-query/append-queries)
- [Privacy Levels](https://learn.microsoft.com/en-us/power-query/privacy-levels)
- [Personal and Standard Gateways](https://learn.microsoft.com/en-us/power-bi/connect-data/service-gateway-personal-mode)

---

## What's Next?

**Chapter 3 — Data Cleaning, Transformation, and Query Optimization**

We will work with messy datasets, missing values, duplicate records, advanced transformations, and performance optimization.

---

*An independent PL-300 learning resource for aspiring data analysts. Examples and practice questions are original educational materials, not actual Microsoft certification exam questions.*
