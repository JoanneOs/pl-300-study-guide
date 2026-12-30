# Chapter 3 — Data Cleaning, Transformation, and Query Optimization

**PL-300 | Microsoft Power BI Data Analyst Associate**

Before analyzing fleet performance, you need reliable data. In this chapter, we will use Power Query to clean, transform, and organize **TriWay Transportation LLC** trucking and Amazon Relay-style records for reporting.

## Learning Objectives

By the end of this chapter, you should be able to:

- Identify and resolve data quality issues in transportation records.
- Select appropriate data types for load IDs, tractor IDs, facility codes, mileage, and settlements.
- Handle missing values, duplicates, and conversion errors.
- Create conditional and custom columns for lane categories, total pay, and rate per mile (RPM).
- Restructure and summarize data with Group By, Pivot, and Unpivot.
- Understand Reference vs. Duplicate queries.
- Configure query loading and improve performance.
- Explain incremental refresh.

## Table of Contents

- [3.1 Why Data Preparation Matters](#31-why-data-preparation-matters)
- [3.2 Power Query Editor](#32-power-query-editor)
- [3.3 Data Types and Data Profiling](#33-data-types-and-data-profiling)
- [3.4 Cleaning Data and Handling Errors](#34-cleaning-data-and-handling-errors)
- [3.5 Conditional and Custom Columns](#35-conditional-and-custom-columns)
- [3.6 Group By](#36-group-by)
- [3.7 Restructuring Data](#37-restructuring-data)
- [3.8 Reference vs. Duplicate](#38-reference-vs-duplicate)
- [3.9 Query Dependencies and Loading](#39-query-dependencies-and-loading)
- [3.10 Query Optimization](#310-query-optimization)
- [3.11 Incremental Refresh](#311-incremental-refresh)
- [3.12 Hands-On Lab](#312-hands-on-lab)
- [3.13 PL-300 Exam Traps](#313-pl-300-exam-traps)
- [3.14 PL-300 Quick Reference](#314-pl-300-quick-reference)
- [3.15 Knowledge Check](#315-knowledge-check)
- [3.16 Chapter Completion Checklist](#316-chapter-completion-checklist)
- [3.17 Official Learning Resources](#317-official-learning-resources)

---

## 3.1 Why Data Preparation Matters

Real-world dispatch and settlement exports are rarely ready for analysis.

Common issues include:

- Missing settlement or base pay amounts.
- Duplicate load or tender records.
- Inconsistent facility codes, such as `SAT2` and `sat2`.
- Incorrect mileage, detention, or date formats.
- Unnecessary export columns.
- Canceled, rejected, or TONU loads mixed with completed loads.

### Running Example — TriWay Transportation LLC

TriWay Transportation LLC is a trucking company that works primarily with Amazon Relay.

To evaluate fleet performance, the company needs to answer questions such as:

- How much total pay does each tractor generate?
- Which lanes generate the highest revenue?
- How many loaded and deadhead miles are driven each month?
- What is the weighted average rate per mile (RPM)?
- Are fuel and operating expenses increasing?

Before building a dashboard, the underlying load records must be cleaned and validated.

```mermaid
flowchart LR
    A[Load and Settlement Exports] --> B[Power Query]
    B --> C[Clean Load Data]
    C --> D[Semantic Model]
    D --> E[Fleet Reports]
```

### Transportation Terminology

| Term | Meaning |
| :--- | :--- |
| Tractor | Truck used to pull a trailer |
| Lane | Route between an origin and a destination |
| Loaded Miles | Miles traveled while carrying a load |
| Deadhead Miles | Miles traveled without a load |
| Base Pay | Base transportation payment |
| Fuel Surcharge | Additional payment intended to account for fuel costs |
| Detention Pay | Compensation for qualifying waiting time |
| TONU | Truck Ordered Not Used |
| RPM | Rate per mile |

> **Note:** All load records, payment amounts, facility routes, and rates in this guide are fictional training examples. They do not represent actual company settlements or official Amazon Relay data structures.

---

## 3.2 Power Query Editor

Open Power Query Editor by selecting:

**Power BI Desktop → Home → Transform data**

| Area | Purpose |
| :--- | :--- |
| Queries Pane | Displays available queries |
| Data Preview | Shows data and transformation results |
| Query Settings | Displays query properties and applied steps |
| Applied Steps | Records each transformation in order |
| Formula Bar | Displays the M expression for the selected step |
| Advanced Editor | Allows you to view or edit the full M query |

### Example — Preparing Monthly Relay Loads

```text
Source
  ↓
Promoted Headers
  ↓
Changed Type
  ↓
Filtered Completed Loads
  ↓
Removed Duplicates
  ↓
Calculated TotalPay
```

When new settlement data is refreshed, Power Query evaluates these same transformation steps automatically.

> **Exam Tip:** Use Applied Steps to investigate the transformation history of a query.

---

## 3.3 Data Types and Data Profiling

Selecting appropriate data types helps prevent calculation, formatting, and relationship errors.

### Common Data Types

| Data Type | TriWay Example |
| :--- | :--- |
| Text | LoadID, TractorID, TrailerID, FacilityCode |
| Whole Number | LoadedMiles, DeadheadMiles, StopCount |
| Decimal Number | FuelGallons, MPG, RatePerMile |
| Fixed Decimal Number | BasePay, FuelSurcharge, DetentionPay, TotalPay |
| Date | DeliveryDate |
| Date/Time | PickupTimestamp, DeliveryTimestamp |
| True/False | IsDelivered |

### Important Example — Tractor and Facility Identifiers

If a tractor identifier is stored as:

```text
00125
```

Keep it as **Text**.

Converting it to a number drops the leading zeros and changes it to `125`.

The same principle applies to trailer identifiers, ZIP codes, and facility codes.

### Using Locale

A pickup date such as `03/04/2026` can mean March 4 or April 3, depending on regional settings.

Use **Change Type → Using Locale** when imported dates or numbers follow a different regional format.

### Data Profiling

In Power Query Editor, open the **View** tab to enable profiling tools.

| Tool | Purpose |
| :--- | :--- |
| Column Quality | Identifies valid, empty, and error values |
| Column Distribution | Shows frequencies, distinct values, and unique values |
| Column Profile | Provides detailed column statistics |

- **Distinct:** Total number of different values.
- **Unique:** Values that appear only once.

### TriWay Example

The analyst profiles the `BasePay` column before calculating revenue and discovers missing payment values.

These records should be investigated before including them in a validated financial report.

> **Exam Tip:** Data profiling defaults to the first 1,000 rows. Switch the status bar setting to the entire dataset when auditing complete settlement exports.

---

## 3.4 Cleaning Data and Handling Errors

### Common Cleaning Operations

| Problem | Transformation |
| :--- | :--- |
| Extra spaces in facility or city names | Trim |
| Non-printable export characters | Clean |
| Inconsistent capitalization | Uppercase or Lowercase |
| Incorrect status labels | Replace Values |
| Unnecessary export columns | Remove Columns |
| Confirmed duplicate tenders | Remove Duplicates |
| Invalid records | Filter or investigate errors |

### Example — Standardizing Facility Codes

| Before | After |
| :--- | :--- |
| sat2 | SAT2 |
| Sat2 | SAT2 |
| SAT2 | SAT2 |

Apply Trim and Uppercase so reports group every load for the same facility together.

### Missing Values vs. Errors vs. Zeros

| Issue | TriWay Example | Possible Action |
| :--- | :--- | :--- |
| Null | Missing settlement amount | Investigate against settlement records |
| Error | Text such as `PENDING` or `N/A` in a numeric pay column | Isolate with Keep Errors and review |
| Zero | Valid $0 detention or layover payment | Keep it when accurate |

> **Important:** A missing settlement is not the same as a zero-dollar load. Replacing nulls or errors with zero without verification can produce incorrect fleet revenue and RPM.

### Error Handling Options

- **Keep Errors:** Isolate problematic rows for investigation.
- **Remove Errors:** Exclude invalid rows when justified by business rules.
- **Replace Errors:** Substitute an approved value according to business requirements.

### Troubleshooting Import Errors

| Problem | What to Check |
| :--- | :--- |
| Settlement file not found | File path or SharePoint location |
| Access denied | Credentials and permissions |
| Pay column not found | Renamed or removed source columns |
| Data conversion error | Source values, data type, and locale |

> **Remember:** Investigate invalid records before removing or replacing them.

---

## 3.5 Conditional and Custom Columns

### Custom Column

Select **Add Column → Custom Column** to calculate row-level metrics using M.

#### Total Miles

```powerquery
[LoadedMiles] + [DeadheadMiles]
```

Name the column `TotalMiles`.

#### Total Pay

```powerquery
[BasePay] + [FuelSurcharge] + [DetentionPay]
```

Name the column `TotalPay`.

This simplified example assumes these three payment components constitute the load's gross pay.

#### Rate Per Mile

```powerquery
if [TotalMiles] = null or [TotalMiles] <= 0
then null
else [TotalPay] / [TotalMiles]
```

Name the column `RatePerMile`.

Checking for null or nonpositive mileage prevents invalid rate calculations.

#### Lane

```powerquery
[OriginFacility] & " → " & [DestFacility]
```

Name the column `Lane`.

### Conditional Column

Select **Add Column → Conditional Column** to classify loads according to a business rule.

| Condition | Category |
| :--- | :--- |
| TotalMiles >= 250 | Long Haul |
| TotalMiles < 250 | Regional |

Equivalent M expression:

```powerquery
if [TotalMiles] >= 250
then "Long Haul"
else "Regional"
```

The 250-mile threshold is used for this exercise only.

### Power Query or DAX?

| Requirement | Recommended Approach |
| :--- | :--- |
| Tag each load as Long Haul or Regional | Power Query conditional column |
| Calculate TotalPay per load | Power Query custom column |
| Calculate TotalMiles per load | Power Query custom column |
| Calculate fleet revenue filtered by slicers | DAX measure |
| Calculate weighted fleet RPM | DAX measure |

> **Remember:** Power Query prepares row-level records. DAX measures calculate dynamic results based on report filters.

---

## 3.6 Group By

Group By summarizes records by one or more columns.

Select **Home → Group By**.

### Example — Revenue by Tractor

**Before:**

| TractorID | TotalPay |
| :--- | ---: |
| TR-01 | $715 |
| TR-02 | $715 |
| TR-01 | $300 |

**After grouping by TractorID:**

| TractorID | Total Pay | Load Count |
| :--- | ---: | ---: |
| TR-01 | $1,015 | 2 |
| TR-02 | $715 | 1 |

### Common Aggregations

| Aggregation | Transportation Example |
| :--- | :--- |
| Sum | Total load revenue |
| Average | Average load payment |
| Minimum | Lowest load payment |
| Maximum | Highest load payment |
| Count Rows | Number of load records |

> **Important:** Group By changes the level of detail, also called grain. Keep the load-level query if individual load audits are still required.

---

## 3.7 Restructuring Data

### Pivot vs. Unpivot

| Pivot | Unpivot |
| :--- | :--- |
| Converts category values into columns | Converts columns into rows |
| Creates a wider table | Creates a longer table |
| Useful for certain summary layouts | Useful for analytical tables |

### Unpivot Example — Monthly Fuel Expenses

TriWay tracks monthly fuel expenses for each tractor.

**Before:**

| TractorID | January | February |
| :--- | ---: | ---: |
| TR-01 | 2400 | 2600 |
| TR-02 | 2100 | 2300 |

Select `TractorID`, then choose:

**Transform → Unpivot Columns → Unpivot Other Columns**

Rename:

- `Attribute` to `Month`
- `Value` to `FuelCost`

**After:**

| TractorID | Month | FuelCost |
| :--- | :--- | ---: |
| TR-01 | January | 2400 |
| TR-01 | February | 2600 |
| TR-02 | January | 2100 |
| TR-02 | February | 2300 |

This structure makes it easier to compare expenses across tractors and reporting periods.

### Other Useful Transformations

| Transformation | Transportation Example |
| :--- | :--- |
| Transpose | Switch rows and columns in an exported spreadsheet |
| Promote Headers | Use the first row as column names |
| Merge | Add tractor or driver details to load records |
| Append | Combine weekly load CSV exports |
| Expand | Extract nested fields from JSON or record columns |
| Split Column | Separate SAT2-DFW6 into Origin and Destination |

> **Exam Tip:** When monthly values are stored in separate columns, consider Unpivot.

---

## 3.8 Reference vs. Duplicate

| Reference | Duplicate |
| :--- | :--- |
| Depends on the original query | Copies the existing query steps |
| Upstream edits flow into the reference | Later edits to the original steps do not affect the duplicate |
| Best for reusable cleaning logic | Best for independent query branches |

### TriWay Query Lineage

```mermaid
flowchart TD
    A[Loads_Raw] --> B[Loads_Staging]
    B --> C[Loads_Errors]
    B --> D[Loads_Clean]
    D --> E[Tractor_Summary]
```

The analyst prepares the raw data once and creates separate queries for investigation, reporting, and summaries.

When upstream cleaning steps change, dependent reference queries use the updated results.

> **Exam Tip:** Reference reuses transformation logic, but it does not guarantee that the underlying source is queried only once during refresh.

---

## 3.9 Query Dependencies and Loading

Use **View → Query Dependencies** to inspect how queries connect and where transformations originate.

### Enable Load Settings

| Query | Enable Load? |
| :--- | :--- |
| Loads_Raw | No |
| Loads_Staging | No |
| Loads_Errors | Usually no |
| Loads_Clean | Yes |
| Tractors | Yes |
| Drivers | Yes |
| Calendar | Yes |

Right-click a query to toggle **Enable Load**.

Disabling load keeps staging tables out of the semantic model without breaking downstream referenced queries.

> **Remember:** Load only the tables needed for reporting and analysis.

---

## 3.10 Query Optimization

Efficient transformations can reduce refresh time and model size.

### Recommended Practices

- Select only the necessary data.
- Filter unnecessary rows early.
- Remove unused columns.
- Set appropriate data types.
- Preserve query folding where practical.
- Delay expensive operations until unnecessary rows have been filtered.
- Use parameters to simplify maintenance.

The appropriate transformation order depends on the data source and business requirements.

### TriWay Example

Five years of load history are available, but the current report requires only the last twelve months.

Filtering the required dates early can reduce unnecessary processing.

### Query Folding Example

When connecting to a SQL database, Power Query may push a date filter back to the source.

The following SQL illustrates the type of operation a supported source might perform:

```sql
SELECT
    LoadID,
    DeliveryDate,
    TractorID,
    TotalMiles,
    TotalPay
FROM RelayLoads
WHERE DeliveryDate >= '2026-01-01';
```

Instead of retrieving every record before filtering, the database can perform the filtering first.

Not all connectors or transformations support query folding.

### Parameters

| Parameter | Purpose |
| :--- | :--- |
| FilePath | Location of the load spreadsheet |
| ServerName | Transportation database server |
| StartDate | Beginning of the reporting period |

> **Exam Tip:** Hiding an imported column does not reduce its model storage. Remove unnecessary columns before loading.

---

## 3.11 Incremental Refresh

Incremental refresh retains historical data while refreshing a configured recent period.

### TriWay Example

| Setting | Example |
| :--- | :--- |
| Historical data to retain | 5 years |
| Recent data to refresh | Last 30 days |

### Basic Configuration

1. Create two Date/Time parameters named `RangeStart` and `RangeEnd`.
2. Filter the timestamp column using both parameters.
3. Select **Close & Apply**.
4. Configure the incremental refresh policy.
5. Publish the semantic model.
6. Run the initial refresh in Power BI Service.

Example filter logic:

```powerquery
[DeliveryTimestamp] >= RangeStart
and [DeliveryTimestamp] < RangeEnd
```

Use an inclusive boundary on only one side of the range to avoid overlapping partitions.

The initial refresh may take longer because Power BI establishes the historical partitions.

Subsequent refreshes process the configured recent period.

> **Important:** Make sure the refresh window accounts for late settlement adjustments, fuel reconciliations, and detention disputes.

> **Exam Tip:** `RangeStart` and `RangeEnd` are case-sensitive and must use Date/Time.

---

## 3.12 Hands-On Lab

### TriWay Transportation — Relay Settlement Cleanup

**Objective:** Clean transportation load records, isolate pending payments, calculate total miles, total pay, and RPM, and summarize performance by tractor.

**Estimated time:** 25–35 minutes.

### Step 1 — Enter Raw Data

Open Power BI Desktop.

Select **Home → Enter data**.

Name the table `Loads_Raw`.

| LoadID | TractorID | OriginFacility | DestFacility | LoadedMiles | DeadheadMiles | BasePay | FuelSurcharge | DetentionPay | Status |
| :--- | :--- | :--- | :--- | ---: | ---: | :--- | ---: | ---: | :--- |
| VR-101 | TR-01 | SAT2 | DFW6 | 265 | 15 | 620 | 95 | 0 | Completed |
| VR-102 | TR-02 | dfw6 | IAH3 | 235 | 10 | 580 | 85 | 50 | Completed |
| VR-103 | TR-01 | SAT2 | AUS1 | 78 | 12 | 260 | 40 | 0 | Completed |
| VR-102 | TR-02 | dfw6 | IAH3 | 235 | 10 | 580 | 85 | 50 | Completed |
| VR-104 | TR-02 | IAH3 | SAT2 | 190 | 15 | PENDING | 70 | 0 | Completed |
| VR-105 | TR-01 | SAT2 | DFW6 | 0 | 20 | 150 | 0 | 0 | TONU |

Keep `BasePay` as Text initially so `PENDING` remains visible for error isolation.

### Step 2 — Create Loads_Staging

Right-click `Loads_Raw` and select **Reference**.

Rename the query `Loads_Staging`.

Apply the following transformations:

1. Filter `Status` to retain Completed loads.
2. Apply Trim and Uppercase to `OriginFacility` and `DestFacility`.
3. Remove the confirmed duplicate VR-102 record.
4. Set `LoadedMiles` and `DeadheadMiles` to Whole Number.
5. Set `BasePay`, `FuelSurcharge`, and `DetentionPay` to Fixed Decimal Number.

The value `PENDING` produces a conversion error.

The TONU record is excluded because this exercise analyzes completed-haul performance.

In an actual financial report, valid TONU payments and associated expenses should still be accounted for separately.

### Step 3 — Isolate Errors

Create a reference of `Loads_Staging`.

Rename the query `Loads_Errors`.

Select the `BasePay` column and choose **Keep Errors**.

**Expected result:**

| LoadID | TractorID | BasePay |
| :--- | :--- | :--- |
| VR-104 | TR-02 | Error |

The pending payment should be investigated against settlement records before replacing or permanently excluding the value.

### Step 4 — Build Clean Loads

Create another reference of `Loads_Staging`.

Rename the query `Loads_Clean`.

Select `BasePay` and choose **Remove Errors**.

For this exercise, the unresolved payment record is excluded from the validated dataset.

Add the following custom columns.

#### TotalMiles

```powerquery
[LoadedMiles] + [DeadheadMiles]
```

Data type: **Whole Number**

#### TotalPay

```powerquery
[BasePay] + [FuelSurcharge] + [DetentionPay]
```

Data type: **Fixed Decimal Number**

#### RatePerMile

```powerquery
if [TotalMiles] = null or [TotalMiles] <= 0
then null
else [TotalPay] / [TotalMiles]
```

Data type: **Decimal Number**

#### Lane

```powerquery
[OriginFacility] & " → " & [DestFacility]
```

Data type: **Text**

### Expected Clean Results

| LoadID | TractorID | Lane | TotalMiles | TotalPay | RatePerMile |
| :--- | :--- | :--- | ---: | ---: | ---: |
| VR-101 | TR-01 | SAT2 → DFW6 | 280 | $715 | $2.55 |
| VR-102 | TR-02 | DFW6 → IAH3 | 245 | $715 | $2.92 |
| VR-103 | TR-01 | SAT2 → AUS1 | 90 | $300 | $3.33 |

### Validate Your Results

| Metric | Expected Result |
| :--- | ---: |
| Original records | 6 |
| Duplicate records excluded | 1 |
| TONU records excluded | 1 |
| Pending payment records excluded | 1 |
| Validated completed loads | 3 |
| Total loaded miles | 578 |
| Total deadhead miles | 37 |
| Total miles | 615 |
| Total pay | $1,730 |
| Weighted fleet RPM | $2.81 |

### Calculate Weighted Fleet RPM

```text
Weighted Fleet RPM = Total Pay / Total Miles

$1,730 / 615 = $2.81 per mile
```

Avoid averaging the individual load RPM values when calculating overall fleet RPM.

The correct weighted calculation divides total pay by total miles.

The $1,730 represents validated completed-haul revenue, not complete company revenue or profit.

### Step 5 — Summarize by Tractor

Create a reference of `Loads_Clean`.

Rename it `Tractor_Summary`.

Select **Home → Group By → Advanced**.

Group by `TractorID`.

| New Column | Operation | Source Column |
| :--- | :--- | :--- |
| TotalPay | Sum | TotalPay |
| TotalMiles | Sum | TotalMiles |
| LoadCount | Count Rows | Not required |

**Expected results:**

| TractorID | TotalPay | TotalMiles | LoadCount |
| :--- | ---: | ---: | ---: |
| TR-01 | $1,015 | 370 | 2 |
| TR-02 | $715 | 245 | 1 |
| **Total** | **$1,730** | **615** | **3** |

### Step 6 — Challenge

In `Loads_Clean`, create a conditional column called `HaulCategory`.

```powerquery
if [TotalMiles] >= 250
then "Long Haul"
else "Regional"
```

Expected results:

- Long Haul: 1 load.
- Regional: 2 loads.

Create another conditional column called `RPMCategory`.

```powerquery
if [RatePerMile] >= 3
then "High RPM"
else "Standard RPM"
```

Expected results:

- High RPM: 1 load.
- Standard RPM: 2 loads.

These thresholds are fictional and used for training.

A high RPM does not automatically mean a load is profitable because operating expenses must also be considered.

### Final Query Structure

```mermaid
flowchart TD
    A[Loads_Raw] --> B[Loads_Staging]
    B --> C[Loads_Errors]
    B --> D[Loads_Clean]
    D --> E[Tractor_Summary]
```

Disable Load for:

- `Loads_Raw`
- `Loads_Staging`
- `Loads_Errors`

Enable Load for `Loads_Clean`.

Loading `Tractor_Summary` is optional for this exercise.

Select **Close & Apply**.

---

## 3.13 PL-300 Exam Traps

| Common Mistake | Correct Understanding |
| :--- | :--- |
| Hiding a column reduces model size | Remove unnecessary columns in Power Query |
| Missing payments should always become zero | Investigate nulls and errors before replacing |
| Reference guarantees a single source scan | Reference reuses logic but may result in multiple source evaluations |
| Disabling load breaks dependent queries | Referenced queries still work |
| Pivot converts columns into rows | Unpivot converts columns into rows |
| Incremental refresh uses Date parameters | RangeStart and RangeEnd require Date/Time |
| Data profiling checks every row by default | It defaults to the first 1,000 rows |
| Averaging individual load RPM gives fleet RPM | Divide total pay by total miles |
| Total revenue equals profit | Profit requires accounting for expenses |

---

## 3.14 PL-300 Quick Reference

| If the question asks about... | Think... |
| :--- | :--- |
| Reviewing transformation history | Applied Steps |
| Preserving leading zeros | Text data type |
| Correcting regional date formats | Using Locale |
| Removing extra spaces | Trim |
| Removing non-printable characters | Clean |
| Standardizing facility names | Uppercase or Replace Values |
| Investigating invalid payment rows | Keep Errors |
| Rule-based haul categories | Conditional Column |
| Row-level payment or mileage calculations | Custom Column |
| Summarizing pay by tractor | Group By |
| Converting monthly fuel columns into rows | Unpivot |
| Joining tractor or driver details | Merge |
| Combining weekly CSV exports | Append |
| Reusing cleaning logic | Reference |
| Creating independent query steps | Duplicate |
| Keeping staging tables out of the model | Disable Load |
| Reducing unnecessary processing | Filter early |
| Pushing supported transformations to the source | Query Folding |
| Refreshing recent partitions | Incremental Refresh |

---

## 3.15 Knowledge Check

Try answering all questions before revealing the answer key.

### Question 1

A TractorID contains leading zeros that must be preserved. Which data type should you use?

- A. Whole Number
- B. Decimal Number
- C. Text
- D. Date

### Question 2

BasePay contains text such as `PENDING`. You want to isolate those records for investigation. What should you use?

- A. Keep Errors
- B. Remove Columns
- C. Replace with zero
- D. Hide the column

### Question 3

A settlement spreadsheet contains dates in a different regional format. Which feature should you use?

- A. Merge Queries
- B. Using Locale
- C. Append Queries
- D. Group By

### Question 4

TriWay wants to summarize total pay by TractorID. Which transformation should be used?

- A. Split Column
- B. Transpose
- C. Group By
- D. Trim

### Question 5

Monthly fuel expenses are stored in twelve separate columns. Which transformation creates Month and FuelCost columns?

- A. Pivot
- B. Unpivot
- C. Merge
- D. Remove Duplicates

### Question 6

Three summary queries need to reuse the same load-cleaning logic so upstream changes flow into all three. What should you create?

- A. Duplicate queries
- B. Calculated tables
- C. Reference queries
- D. Separate CSV files

### Question 7

Loads_Staging feeds other queries but should not load into the semantic model. What should you do?

- A. Disable Load
- B. Delete the query
- C. Hide the report page
- D. Create a measure

### Question 8

Five years of load records exist, but the report requires only the last twelve months. What should you do?

- A. Load everything and hide old dates
- B. Filter dates early
- C. Add calculated columns
- D. Duplicate the table

### Question 9

TriWay keeps historical loads and only needs to refresh recent records. Which feature should be considered?

- A. Row-Level Security
- B. Bookmark
- C. Conditional Formatting
- D. Incremental Refresh

### Question 10

Which parameters define the incremental refresh window?

- A. StartDate and EndDate
- B. RangeStart and RangeEnd
- C. MinDate and MaxDate
- D. RefreshStart and RefreshEnd

### Bonus Question

With validated TotalPay of $1,730 and TotalMiles of 615, what is the weighted fleet RPM, rounded to two decimal places?

- A. $2.50
- B. $2.81
- C. $2.93
- D. $3.15

<details>
<summary><strong>Click to reveal answers and explanations</strong></summary>

| Question | Answer | Explanation |
| :---: | :---: | :--- |
| 1 | C | Text preserves leading zeros. |
| 2 | A | Keep Errors isolates invalid records for review. |
| 3 | B | Using Locale applies the appropriate regional format. |
| 4 | C | Group By aggregates records by TractorID. |
| 5 | B | Unpivot converts wide columns into rows. |
| 6 | C | Reference queries use upstream transformation results. |
| 7 | A | Disable Load keeps staging queries out of the semantic model. |
| 8 | B | Filtering early reduces unnecessary processing. |
| 9 | D | Incremental refresh retains history and refreshes recent partitions. |
| 10 | B | RangeStart and RangeEnd are required Date/Time parameters. |
| Bonus | B | $1,730 divided by 615 equals approximately $2.81 per mile. |

**Study goal:** Score at least 9 out of 10 before moving forward.

These are original educational practice questions, not actual Microsoft certification exam questions.

</details>

---

## 3.16 Chapter Completion Checklist

- [ ] I can navigate Power Query Editor.
- [ ] I understand data types and data profiling.
- [ ] I can handle missing values, errors, and duplicates.
- [ ] I can create conditional and custom columns.
- [ ] I can use Group By, Pivot, and Unpivot.
- [ ] I understand Reference vs. Duplicate.
- [ ] I can configure Enable Load and Query Dependencies.
- [ ] I understand query optimization and incremental refresh.
- [ ] I completed the TriWay Relay Settlement lab.
- [ ] I verified total pay of $1,730.
- [ ] I verified total mileage of 615 miles.
- [ ] I calculated weighted fleet RPM of $2.81.
- [ ] I completed the knowledge check.

---

## 3.17 Official Learning Resources

- [Official PL-300 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Power Query Best Practices](https://learn.microsoft.com/en-us/power-query/best-practices)
- [Power Query Data Types](https://learn.microsoft.com/en-us/power-query/data-types)
- [Dealing with Errors](https://learn.microsoft.com/en-us/power-query/dealing-with-errors)
- [Unpivot Columns](https://learn.microsoft.com/en-us/power-query/unpivot-column)
- [Referencing Power Query Queries](https://learn.microsoft.com/en-us/power-bi/guidance/power-query-referenced-queries)
- [Configure Incremental Refresh](https://learn.microsoft.com/en-us/power-bi/connect-data/incremental-refresh-configure)

---

**Next Chapter:** Chapter 4 — Data Modeling, Relationships, and Star Schema

[Back to Top](#chapter-3--data-cleaning-transformation-and-query-optimization)
