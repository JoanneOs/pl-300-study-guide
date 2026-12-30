# Chapter 4 — Data Modeling, Relationships, and Star Schema

**PL-300 | Microsoft Power BI Data Analyst Associate**

Cleaning the data is only half of the job. A good model makes the right numbers appear when a manager selects a tractor, date, or customer. A bad relationship can make a report look correct while quietly counting revenue twice.

**Exam domain:** Model the data (25–30%). **Priority: High** — table design, keys, cardinality, filter direction, date tables, and calculated columns/tables.

## Learning objectives

- Identify a fact table's grain and create dimensions.
- Choose the right relationship cardinality and filter direction.
- Use active/inactive relationships and role-playing dimensions.
- Create a Date table and configure useful model properties.
- Validate a model before writing complex DAX.

## 4.1 Grain: decide what one row means

At TriWay Transportation, the dispatch team records a row for each completed load. In a settlement table, one load might also have several payment adjustments. In an expenses table, one row might represent a single fuel purchase.

**Grain** is what one row represents. State it before building the model.

| Table | Grain | Type |
| :--- | :--- | :--- |
| Loads | One row per validated load | Fact |
| Expenses | One row per expense transaction | Fact |
| Tractors | One row per tractor | Dimension |
| Drivers | One row per driver | Dimension |
| Calendar | One row per date | Dimension |

Facts contain measurements and business events. Dimensions provide the labels, categories, and keys used to slice those facts. Two fact tables may share a dimension even though they have different grains.

> **Exam trap:** Joining each load to every fuel purchase for the same tractor can multiply revenue. Keep different grains in separate fact tables, and filter both with shared dimensions.

## 4.2 Star schema

~~~mermaid
flowchart TB
    T[DimTractor] --> L[FactLoads]
    D[DimDriver] --> L
    C[DimDate] --> L
    T --> E[FactExpenses]
    C --> E
~~~

The arrows illustrate the expected filter direction: dimensions filter fact tables.

A model with small descriptive dimensions and larger transactional facts is normally easier to understand and query than one wide table containing repeated descriptive columns. This does not mean every small model must have separate tables; choose a design appropriate to the reporting needs.

A snowflake dimension is split across related descriptive tables. In Power BI, flattening those descriptive attributes into a single dimension often makes relationships and report authoring simpler.

## 4.3 Appropriate keys

| Key | Example | Purpose |
| :--- | :--- | :--- |
| Dimension key | DimTractor[TractorID] | Identifies one tractor uniquely |
| Foreign key | FactLoads[TractorID] | Identifies which tractor handled a load |
| Surrogate key | FacilityKey = 101 | Generated unique identifier when a suitable natural key is unavailable |

Do not use a repeated label such as TractorStatus or City as a unique key. Ensure matching key data types, clean whitespace, and preserve significant leading zeros. Check missing or unmatched fact keys (a left anti join in Power Query is useful).

When building a dimension from a fact source, select the necessary descriptive fields, validate their uniqueness and consistency, and then remove confirmed duplicates. If conflicting values occur for one key, investigate the source rather than randomly discarding them.

## 4.4 Cardinality and cross-filter direction

| Cardinality | Meaning | Example |
| :--- | :--- | :--- |
| One-to-many (1:*) | A unique value relates to multiple matching rows | One tractor, many loads |
| Many-to-one (*:1) | Same relationship described from the fact table | Many loads belong to one tractor |
| One-to-one (1:1) | Each side contains unique matching keys | Two tables of unique tractor profiles |
| Many-to-many (*:*) | Both sides can repeat the join key | Requires careful design; sometimes an explicit bridge is better |

Start with **single-direction** filtering from dimensions to facts in a typical star schema. Bidirectional filtering can help certain modeling scenarios but also create ambiguity, unexpected totals, or performance problems. Use it intentionally, not as a quick fix for every slicer problem.

### Example — inspect a relationship

1. Open Model view in Desktop.
2. Choose **Manage relationships → New** or create the relationship by dragging matching key fields in Model view.
3. Select the appropriate columns, cardinality, and direction.
4. Verify the relationship is active if it is the default filter path.
5. Add a slicer using the dimension field, and check a fact measure against a manual total.

Power BI may detect relationships automatically. Always verify the keys and relationship settings rather than trusting detection blindly.

### Many-to-many example

A driver can operate multiple tractors, and a tractor can have multiple drivers over time. If you need to model assignments themselves, use an assignment table at the grain of one valid driver-tractor assignment (include dates when needed). Do not join two repeating ID columns without deciding how the filters and business rules should behave. For actual completed loads, store the assigned DriverID and TractorID directly on each load fact to keep analysis unambiguous.

## 4.5 Active, inactive, and role-playing dimensions

A load may have a pickup date and a delivery date. Both refer to a calendar but answer different questions.

- Active relationship: the default path that propagates filters.
- Inactive relationship: an alternative path that a calculation can explicitly select with USERELATIONSHIP.
- Role-playing dimension: the same type of dimension used in different roles, such as Pickup Date and Delivery Date.

If reports must independently filter pickup and delivery periods, use two date dimensions with clearly named fields and active relationships. If delivery date is the default and pickup date is needed only in selected measures, one Date table with an inactive pickup relationship is another option.

~~~dax
Revenue by Pickup Date =
CALCULATE(
    [Total Revenue],
    USERELATIONSHIP(DimDate[Date], FactLoads[PickupDate])
)
~~~

This assumes the inactive relationship already exists and the normal active relationship uses DeliveryDate. USERELATIONSHIP does not create a relationship. RLS propagation and relationship design need additional care; use active relationships where required for security.

## 4.6 Create a common Date table

A calendar dimension gives you consistent years, months, quarters, and date filters. A classic date table should use a unique, nonblank, continuous date column spanning full years in the required range.

In Desktop, choose **New table** and create a calculated table such as:

~~~dax
DimDate =
ADDCOLUMNS(
    CALENDAR(DATE(2025, 1, 1), DATE(2026, 12, 31)),
    "Year", YEAR([Date]),
    "Month Number", MONTH([Date]),
    "Month", FORMAT([Date], "MMM"),
    "Quarter", "Q" & QUARTER([Date]),
    "Year Month", FORMAT([Date], "yyyy-MM")
)
~~~

The date range is deliberate for the fictional lab; use the actual business reporting range in a production model. Mark the table as a Date table and select its Date column for classic time intelligence (where required). Select Month and choose **Sort by column → Month Number** so the months follow calendar order. Use Year Month for trends spanning multiple years.

> **Remember:** A date hierarchy in one transaction field is not a replacement for a shared calendar dimension in a multi-fact model.

## 4.7 Model properties and calculations

| Property or choice | TriWay example |
| :--- | :--- |
| Data type | TractorID = Text; DeliveryDate = Date |
| Format | Revenue = currency; RPM = currency, 2 decimals |
| Default summarization | Do not summarize numeric identifiers |
| Sort by column | Month sorted by Month Number |
| Description | Define TotalPay as validated gross load pay |
| Hide from report view | Hide technical keys from the field list; they remain in the model |
| Data category | Use appropriate geographic categories for location fields |

A calculated column evaluates a value for each row; in an Import model, it is materialized. A calculated table creates a model table from a DAX expression. Measures calculate results in the current evaluation context. Use a stored column when a reusable row-level label is required; use a measure when a result must respond to report filters.

For example, a calculated column can label a load as Regional or Long Haul; a measure calculates weighted fleet RPM. If the column can be produced during data preparation using the same business rule, Power Query is also a sensible choice.

## 4.8 Hands-on lab — Build the TriWay model

Start with the three validated loads in [Chapter 3](03-data-cleaning-and-transformation.md). Add invented pickup and delivery dates for this modeling exercise, or create the following tables using **Home → Enter data**. All identifiers, dates, and values are fictional training data.

### FactLoads

| LoadID | TractorID | PickupDate | DeliveryDate | TotalMiles | TotalPay |
| :--- | :--- | :--- | :--- | ---: | ---: |
| VR-101 | TR-01 | 2026-01-31 | 2026-02-01 | 280 | 715 |
| VR-102 | TR-02 | 2026-02-02 | 2026-02-02 | 245 | 715 |
| VR-103 | TR-01 | 2026-02-03 | 2026-02-03 | 90 | 300 |

### DimTractor

| TractorID | TractorLabel |
| :--- | :--- |
| TR-01 | Tractor 1 |
| TR-02 | Tractor 2 |

### FactExpenses

| ExpenseID | TractorID | ExpenseDate | ExpenseType | Amount |
| :--- | :--- | :--- | :--- | ---: |
| EX-01 | TR-01 | 2026-02-01 | Fuel | 180 |
| EX-02 | TR-01 | 2026-02-03 | Tolls | 20 |
| EX-03 | TR-02 | 2026-02-02 | Fuel | 160 |

1. Set date fields to Date, identifiers to Text, currency fields to Fixed Decimal Number, and miles to Whole Number.
2. Create DimDate using the formula in section 4.6.
3. Create these active one-to-many relationships with single-direction filtering from the dimension:
   - DimTractor[TractorID] → FactLoads[TractorID]
   - DimTractor[TractorID] → FactExpenses[TractorID]
   - DimDate[Date] → FactLoads[DeliveryDate]
   - DimDate[Date] → FactExpenses[ExpenseDate]
4. Add an inactive relationship from DimDate[Date] to FactLoads[PickupDate].
5. Create explicit measures one at a time:

~~~dax
Total Revenue = SUM(FactLoads[TotalPay])
Total Miles = SUM(FactLoads[TotalMiles])
Total Expenses = SUM(FactExpenses[Amount])
Contribution After Listed Expenses = [Total Revenue] - [Total Expenses]
Fleet RPM = DIVIDE([Total Revenue], [Total Miles])
~~~

6. Build a table or matrix using DimTractor[TractorLabel] and these measures. Check the following totals.

| Tractor | Revenue | Listed Expenses | Contribution | Miles | RPM |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Tractor 1 | $1,015 | $200 | $815 | 370 | $2.74 |
| Tractor 2 | $715 | $160 | $555 | 245 | $2.92 |
| Total | $1,730 | $360 | $1,370 | 615 | $2.81 |

Contribution is only after the listed fictional expenses. It is not actual company profit because other costs are not included.

**Challenge:** Create Revenue by Pickup Date as shown in section 4.5. Filter January 2026. Delivered revenue should be blank (no deliveries); pickup revenue should be $715. February delivery revenue should be $1,730 and pickup revenue $1,015. If your display uses zero instead of blank, confirm the result is not counting a missing load.

## 4.9 Knowledge check

1. The expense and load facts both contain repeated TractorIDs. How should both tables be filtered by tractor?
   - A. Direct many-to-many fact join B. Shared unique tractor dimension C. Create a new report for each tractor D. Use a calculated text label alone
2. A date slicer should filter delivery date by default. A measure needs to use pickup date instead. What is a suitable solution?
   - A. Make both relationships active to the same date table B. USERELATIONSHIP with the existing inactive relationship C. Delete the date table D. Bidirectional filtering on both relationships
3. Which side of a one-to-many relationship must have unique keys?
   - A. Many B. One C. Both always D. Neither
4. Months appear alphabetically. What should you configure?
   - A. Row-level security B. Sort by Month Number C. Import as text D. A gateway
5. Why should you avoid merging all expenses into the load fact by TractorID?
   - A. It may multiply rows and overstate totals B. It makes all visuals dark C. It disables Power Query D. It removes currency formatting
6. You need a calculation that changes when a tractor slicer is selected. Which is usually best?
   - A. Text box B. Static column aggregation in the source C. Explicit DAX measure D. Report theme

<details>
<summary>Answers and explanations</summary>

| Q | Answer | Why |
| :---: | :---: | :--- |
| 1 | B | A common dimension can filter both facts without joining incompatible grains. |
| 2 | B | USERELATIONSHIP selects an existing alternative relationship for the calculation. |
| 3 | B | The dimension's one-side join key must be unique. |
| 4 | B | Sorting by a numeric month order produces calendar order. |
| 5 | A | A repeating-key join can multiply the same load and expense values. |
| 6 | C | Measures evaluate under the current report filter context. |

</details>

## Chapter checklist

- [ ] I can explain fact, dimension, grain, and keys.
- [ ] I can create and validate a one-to-many relationship.
- [ ] I understand single versus bidirectional filtering.
- [ ] I can explain active/inactive and role-playing date dimensions.
- [ ] I can create a Date table and configure model properties.
- [ ] I completed the TriWay model and verified its totals.

**Teach it in 45 seconds:** Explain why joining a repeating TractorID in two different transaction tables can produce the wrong totals, and how a shared dimension fixes the problem.

## Official learning resources

- [PL-300 official study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Star schema guidance](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema)
- [Active and inactive relationships](https://learn.microsoft.com/en-us/power-bi/guidance/relationships-active-inactive)

**Next:** Chapter 5 — DAX Fundamentals and Evaluation Context (planned).
