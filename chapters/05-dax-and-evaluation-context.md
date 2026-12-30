# Chapter 5 — DAX and Evaluation Context

**PL-300 | Microsoft Power BI Data Analyst Associate**

Power Query prepares the records. DAX turns those records into business answers. At TriWay, the same revenue measure should work for one tractor, a month, a region, or the entire fleet.

**Exam domain:** Model the data (25–30%). **Priority: High.** Work through the formulas in Power BI Desktop, not just on paper.

## 5.1 Choose the calculation before writing DAX

| Need | Best starting point |
| :--- | :--- |
| Clean facility codes before loading | Power Query (M) |
| A permanent category for each row | Power Query or calculated column |
| A calculation that reacts to slicers | Explicit DAX measure |
| A new table based on existing model data | Calculated table |
| A calculation over the values shown in one visual | Visual calculation (Chapter 7) |
| Apply the same time calculation to several measures | Calculation group |

In an Import model, calculated columns and tables are generated during model processing and occupy storage. Measures are evaluated when needed. An implicit measure is a default aggregation of a column in a visual; an explicit measure is a named DAX expression in the model. Prefer explicit measures for governed KPIs.

## 5.2 The first five fleet measures

Use the FactLoads and FactExpenses tables from [Chapter 4](04-data-modeling-and-relationships.md). Enter each formula separately through **New measure**.

~~~dax
Total Revenue = SUM(FactLoads[TotalPay])
Total Miles = SUM(FactLoads[TotalMiles])
Total Expenses = SUM(FactExpenses[Amount])
Load Count = DISTINCTCOUNT(FactLoads[LoadID])
Fleet RPM = DIVIDE([Total Revenue], [Total Miles])
~~~

Do not divide a total by the number of loads when the question asks for dollars per mile. Divide the revenue by the mileage. DIVIDE returns BLANK when its denominator is zero by default; specify an alternate result only if that matches the meaning.

| Metric | All three loads |
| :--- | ---: |
| Revenue | $1,730 |
| Miles | 615 |
| Load count | 3 |
| Fleet RPM | $2.81 |
| Listed expenses | $360 |

~~~dax
Contribution After Listed Expenses = [Total Revenue] - [Total Expenses]
Contribution Margin = DIVIDE([Contribution After Listed Expenses], [Total Revenue])
~~~

Expected contribution is $1,370 and margin is 79.19%. These are deliberately simplified training values, not profit or actual settlement data.

## 5.3 SUM vs. SUMX and basic statistics

| Function | What it does |
| :--- | :--- |
| SUM | Adds one numeric column |
| SUMX | Iterates a table and sums an expression evaluated for each row |
| COUNTROWS | Counts rows in the filtered table |
| DISTINCTCOUNT | Counts distinct values, including blank if present |
| AVERAGE / AVERAGEX | Arithmetic mean of a column / an evaluated expression |
| MEDIAN | Middle of the numeric values |
| MIN / MAX | Smallest/largest value |
| STDEV.P / STDEV.S | Population/sample standard deviation |

~~~dax
Average Pay per Load = AVERAGE(FactLoads[TotalPay])
Median Pay = MEDIAN(FactLoads[TotalPay])
Average Load RPM = AVERAGEX(FactLoads, DIVIDE(FactLoads[TotalPay], FactLoads[TotalMiles]))
~~~

The mean pay is $576.67, median is $715, and average of individual RPM values is about $2.94. Fleet RPM is $2.81. Neither calculation is universally wrong; they answer different questions.

If you have Quantity and UnitPrice instead of a precomputed amount:

~~~dax
Revenue From Lines = SUMX(Sales, Sales[Quantity] * Sales[UnitPrice])
~~~

This separate example assumes a Sales table like Chapter 1's lab.

## 5.4 Filter context and row context

- **Row context:** The current row, as in a calculated column or the expression inside an iterator.
- **Filter context:** The set of filters applied by slicers, visual categories, relationships and DAX.
- **Context transition:** CALCULATE turns an existing row context into filter context. Invoking a model measure in row context also performs context transition.

Add a table with DimTractor[TractorLabel] and [Total Revenue]. The measure is evaluated once per displayed tractor under its filter context. It evaluates again for the total.

| Tractor | Revenue |
| :--- | ---: |
| Tractor 1 | $1,015 |
| Tractor 2 | $715 |
| Total | $1,730 |

**Teach it:** Row context tells the formula which row it is working on. Filter context tells it which rows are currently included in the answer.

## 5.5 CALCULATE: change the filter context

~~~dax
Revenue TR01 =
CALCULATE([Total Revenue], DimTractor[TractorID] = "TR-01")

Fleet Revenue All Tractors =
CALCULATE([Total Revenue], REMOVEFILTERS(DimTractor))

Revenue Share =
DIVIDE([Total Revenue], [Fleet Revenue All Tractors])
~~~

Revenue TR01 sets the filter on TractorID; another filter on a different column (such as TractorLabel) may still restrict results. REMOVEFILTERS(DimTractor) clears all filters from the tractor dimension but preserves other filters, such as month. With all three loads visible, Tractor 1 share is 58.67% and Tractor 2 is 41.33%.

CALCULATE normally replaces an existing filter on the same column; KEEPFILTERS instead intersects with it.

~~~dax
Revenue TR01 Within Selection =
CALCULATE([Total Revenue], KEEPFILTERS(DimTractor[TractorID] = "TR-01"))
~~~

A TR-02 selection should return BLANK for this measure. FILTER is useful for more complicated table filters, but prefer a straightforward Boolean filter when it can express the requirement.

~~~dax
Long Load Revenue =
CALCULATE([Total Revenue], FactLoads[TotalMiles] >= 250)
~~~

Expected: $715. ALL can return a table or remove filters in CALCULATE; REMOVEFILTERS clearly expresses filter removal. ALLSELECTED can be useful for totals over the selection visible to the query, but test its context rather than treating it as a synonym for ALL.

## 5.6 Variables, conditions and reusable measures

~~~dax
RPM Status =
VAR CurrentRPM = [Fleet RPM]
RETURN
    SWITCH(
        TRUE(),
        ISBLANK(CurrentRPM), "No data",
        CurrentRPM < 2.75, "Review",
        "On target"
    )
~~~

This training threshold classifies a filtered result, not a permanent per-load attribute. IF and SWITCH return conditional results; VAR saves an expression for readability and reuse. Check BLANK before using a numerical threshold. Use a dynamic format string for a numeric measure when its display format needs to vary; FORMAT returns text.

## 5.7 Time intelligence

Use the continuous DimDate table from Chapter 4, related actively to FactLoads[DeliveryDate]. Mark it as a date table for classic time intelligence. Avoid mixing a transaction date slicer with a calendar-based measure.

~~~dax
Revenue MTD = TOTALMTD([Total Revenue], DimDate[Date])
Revenue YTD = TOTALYTD([Total Revenue], DimDate[Date])
Revenue Previous Month =
CALCULATE([Total Revenue], PREVIOUSMONTH(DimDate[Date]))
Revenue Previous Year =
CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(DimDate[Date]))
Revenue YoY % =
DIVIDE([Total Revenue] - [Revenue Previous Year], [Revenue Previous Year])
~~~

The three-load sample has no 2025 transactions; prior-year revenue is blank. For February 2026, YTD and MTD both equal $1,730 in this tiny model. To practice YoY, add a fictional 2025-02-01 delivery with $1,000 pay in a **copy** of the model. February 2026 YoY becomes 73%. Remove the extra row before checking the original three-load totals.

**Exam trap:** A shift in date context is not a subtraction of one from a numeric month or year. Use the Date table and time-intelligence functions.

## 5.8 Semi-additive calculations

Mileage and pay can be added over different days. An inventory count or remaining fuel balance at the end of each day cannot be added over dates.

Create this independent table using Enter data, then relate DimDate[Date] to FuelSnapshot[SnapshotDate]:

| SnapshotDate | Gallons |
| :--- | ---: |
| 2026-02-01 | 180 |
| 2026-02-02 | 160 |
| 2026-02-03 | 200 |

~~~dax
Fuel Balance at Last Recorded Date =
VAR LastRecorded = MAX(FuelSnapshot[SnapshotDate])
RETURN
    CALCULATE(
        SUM(FuelSnapshot[Gallons]),
        FuelSnapshot[SnapshotDate] = LastRecorded
    )
~~~

February total should be 200 gallons, not 540. This pattern uses the last observed date in the current filter context; for multiple tanks with different observation dates, define the business rule for each tank before aggregating.

## 5.9 Quick measures, calculated tables and calculation groups

- **Quick measure:** Power BI can generate a DAX expression from a selected supported calculation pattern. Inspect the generated DAX and verify the context; some templates have storage-mode restrictions.
- **Calculated table:** Example: a separate scenario table using DAX DATATABLE for labels or a Date table using CALENDAR. It is not a dynamically filtered visual.
- **Calculation groups:** Reuse calculation patterns across explicit measures rather than creating separate Current, Previous Year and YoY measures for each KPI.

In a **copy** of the model, use Model view's calculation group option. Name the group Time Calculation, then add calculation items. These expressions go in the individual calculation items, not New measure.

~~~dax
-- Current item
SELECTEDMEASURE()

-- Prior Year item
CALCULATE(SELECTEDMEASURE(), SAMEPERIODLASTYEAR(DimDate[Date]))

-- YoY % item
VAR PriorYear = CALCULATE(SELECTEDMEASURE(), SAMEPERIODLASTYEAR(DimDate[Date]))
RETURN DIVIDE(SELECTEDMEASURE() - PriorYear, PriorYear)
~~~

Set YoY % item's format string to "0.0%" and keep the original measure formatting for Current/Prior Year (SELECTEDMEASUREFORMATSTRING() where needed). Apply the group's name column to a matrix or slicer. Use only suitable numeric explicit measures. Calculation groups impact model behavior and implicit measures; test in a copy before adopting them.

## 5.10 Lab: build a fleet KPI scorecard

1. Open the Chapter 4 model.
2. Add the five base measures, contribution and margin from section 5.2.
3. Place DimTractor[TractorLabel] in a matrix; add revenue, miles, RPM, expenses, contribution, and share.
4. Add a date slicer for February 2026.
5. Compare totals with Chapter 4's expected results.
6. Add Long Load Revenue and change the tractor slicer to Tractor 2. It should be blank because its only load is 245 miles.
7. Test the semi-additive table separately.

If a total is surprising, check the grain, relationships, filter direction and whether the measure is evaluated over the entire selected context. A total is not necessarily the sum of displayed ratios.

## 5.11 Knowledge check

1. A KPI must change as the tractor slicer changes. Choose a calculated column or measure?
2. What function evaluates an expression after modifying filter context?
3. Which produces weighted overall RPM: AVERAGE of per-load RPM or DIVIDE(total pay, total miles)?
4. Why is summing daily fuel inventory balances misleading?
5. How do you apply a common prior-year pattern to several measures?
6. Which function preserves an existing same-column filter when adding another one: KEEPFILTERS or REMOVEFILTERS?
7. Why should a missing previous-year amount not automatically produce 0% growth?
8. Which calculation converts a numeric result to text: FORMAT or dynamic format strings?

<details><summary>Answers and explanations</summary>

1. Measure — it evaluates in the current filter context.
2. CALCULATE — it changes filters and can perform context transition.
3. DIVIDE — total pay is weighted by total miles.
4. A snapshot is additive across appropriate entities, not necessarily across dates.
5. Calculation group with a prior-year calculation item.
6. KEEPFILTERS intersects the existing and new filters.
7. No comparison baseline exists; DIVIDE can return blank.
8. FORMAT returns text; dynamic format strings retain numeric values.

</details>

## Completion checklist

- [ ] I can choose Power Query, calculated columns, tables, measures, or visual calculations.
- [ ] I can explain row/filter context, CALCULATE and context transition.
- [ ] I can calculate weighted RPM, percentage share, and contribution.
- [ ] I can create time-intelligence and semi-additive measures.
- [ ] I can explain quick measures, calculation groups and dynamic format strings.
- [ ] I reproduced the fleet scorecard and checked totals.

**45-second teaching challenge:** Explain why the total in a matrix of percentages or ratios can be different from adding the rows.

## Official references

- [DAX overview](https://learn.microsoft.com/en-us/dax/dax-overview)
- [CALCULATE](https://learn.microsoft.com/en-us/dax/calculate-function-dax)
- [Calculation groups](https://learn.microsoft.com/en-us/power-bi/transform-model/calculation-groups)
- [Dynamic format strings](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-dynamic-format-strings)
- [PL-300 exam study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)

[Next: Chapter 6](06-visualizations-and-report-design.md)
