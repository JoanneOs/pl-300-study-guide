# PL-300 Question Bank — Set 2

**Triway Transportation | Additional independent practice**

Original scenarios for studying concepts, not real exam questions. All business data is fictional. This set supplements the existing 35-question guide and focuses on new concepts or a different application of an existing concept. Choose one best answer before opening the answer key.

## Prepare the data

### Q036 — Storage mode: Import

Dispatch reports query SQL Server whenever a slicer changes. Overnight data refresh is acceptable, but interactive reports must not send queries to SQL Server. Which design meets the requirement?

- **A.** DirectQuery
- **B.** Import
- **C.** Live connection to SSAS
- **D.** DirectQuery with a faster network

### Q037 — Direct Lake

A Fabric lakehouse contains very large Delta tables in OneLake. The team wants to analyze them without copying all rows into a conventional imported model. Which storage mode is designed for this scenario?

- **A.** Import from a CSV export
- **B.** DirectQuery to a local spreadsheet
- **C.** Direct Lake
- **D.** Live connection to a multidimensional cube

### Q038 — Data profiling: distribution

You are checking whether route codes repeat and which route codes appear most frequently. Which Power Query profiling tool directly displays frequency, distinct values and values that occur exactly once?

- **A.** Column distribution
- **B.** Column quality
- **C.** Applied Steps
- **D.** Formula bar

### Q039 — Data profiling: missing values

A dispatch file has 50,000 rows. You must verify missing values across every row, not just the preview sample. What should you do?

- **A.** Use only the preview grid
- **B.** Create a report card
- **C.** Set column distribution to sort ascending
- **D.** Enable Column quality and change profiling to entire data set

### Q040 — Pivot: column count

A query contains Month, ServiceType and Cost. ServiceType has four distinct non-null categories. You pivot ServiceType using Cost with Sum aggregation. How many columns are produced?

- **A.** 3
- **B.** 5
- **C.** 4
- **D.** 6

### Q041 — Data types

A text column contains 125.50, 90.25 and the literal string Pending. You convert the column to Decimal Number in Power Query. What happens?

- **A.** Every row becomes zero
- **B.** All data becomes null
- **C.** Numeric strings convert, but the nonnumeric value produces an error
- **D.** Power Query automatically drops the entire column

### Q042 — Extracting text

A truck identifier has the value TX7-439. You need the third character only, using Power Query Extract > Range. Which starting index and number of characters should you enter?

- **A.** 2 and 1
- **B.** 3 and 1
- **C.** 1 and 3
- **D.** 2 and 3

### Q043 — Trim text

A facility description has spaces around it but meaningful spaces inside it, such as `  North Terminal  `. Which transformation should you choose?

- **A.** Clean
- **B.** Split column
- **C.** Replace all spaces
- **D.** Trim

### Q044 — Merge using a derived key

Trip references look like `ATL-8721` and `DAL-5382`. A city lookup contains codes ATL and DAL with their full city names. Which pair of steps adds the city name without dropping unmatched trips?

- **A.** Append both tables; remove duplicates
- **B.** Extract the prefix; merge on that prefix and expand City (left outer)
- **C.** Pivot the trip number; group by cost
- **D.** Convert both code fields to decimal; append

### Q045 — Duplicate vs reference

A staging query has five columns. A duplicate and a reference are made with no additional steps. The original query then receives an extra column. After evaluation, how many columns does each dependent query contain?

- **A.** Duplicate 6, reference 5
- **B.** Both 5
- **C.** Duplicate 5, reference 6
- **D.** Both 6

## Model the data

### Q046 — Automatic date tables

You want future Power BI Desktop files to stop generating automatic date hierarchies, without changing the current file setting. Which option should you change?

- **A.** Global > Data Load > Auto date/time for new files
- **B.** Current File > Data Load only
- **C.** Report theme
- **D.** Power Query privacy levels

### Q047 — Numeric bins

Each trip's distance ranges from 0 to 970 miles. You need intervals of 200 miles instead of individual mileage values. Which grouping option should you use?

- **A.** List group with manual labels only
- **B.** Date hierarchy
- **C.** Bin by number of groups set to 200
- **D.** Bin by size set to 200

### Q048 — Default aggregation

A numeric column called MaxCapacity should default to the maximum when added to a visual, rather than the sum. What model property should you set?

- **A.** Data category to Address
- **B.** Default summarization to Max
- **C.** Data type to Text
- **D.** Sort by another column

### Q049 — Quick measure: monthly growth

You have an established date table and a [Total Fuel Cost] measure in an Import model. For a Month-over-month change quick measure, which inputs are required?

- **A.** Truck ID and fuel price
- **B.** Month name and a bookmark
- **C.** Total Fuel Cost as base value and the calendar date column as date
- **D.** Two unrelated date columns

### Q050 — SSAS connection

An enterprise uses an existing SQL Server Analysis Services multidimensional model. The report should query that deployed model as users interact rather than import a static copy. Which connection is appropriate?

- **A.** Connect live to the SSAS model
- **B.** Import a CSV once
- **C.** Append the cube
- **D.** Direct Lake to OneLake

## Visualize and analyze the data

### Q051 — Drilling a date hierarchy

A matrix displays shipments by year. You want to inspect the four quarters of 2026 only, without expanding other years. Which approach works?

- **A.** Expand all years one level
- **B.** Go to the next hierarchy level for every year
- **C.** Remove the date field
- **D.** Turn on drill-down mode and select the 2026 row

### Q052 — Font color from a field

A table displays Facility, Revenue and a text measure returning hex colors. The revenue numbers should use their corresponding hex colors as font colors. What should you configure?

- **A.** Static visual theme only
- **B.** Conditional formatting > Font color > Field value, based on the color measure
- **C.** Background image
- **D.** Sort by the color measure

### Q053 — Flexible AI exploration

A manager wants to investigate total delay hours by terminal, carrier and weekday, choosing the order of the categories at each step. Which AI visual is appropriate?

- **A.** Decomposition tree
- **B.** Key influencers
- **C.** Ribbon chart
- **D.** Scatter chart

### Q054 — Visual interactions

Selecting a terminal in a matrix currently dims unrelated data in a clustered column chart. You want unrelated categories removed from the chart instead. What do you configure?

- **A.** Sync slicers
- **B.** Report page tooltip
- **C.** Edit interactions; select Filter on the target chart
- **D.** Drillthrough only

### Q055 — Report page tooltips

You want a miniature report page with cost details to appear when someone hovers over a truck in a chart. Which setup is appropriate?

- **A.** Create a dashboard tile
- **B.** Make a large drillthrough page only
- **C.** Add a bookmark to every bar
- **D.** Enable use as a tooltip on a report page, size it appropriately and assign it to the visual

### Q056 — Relative proportions

Compare the percentage breakdown of completed, delayed and canceled trips across every facility, regardless of total trip volume. Which chart fits best?

- **A.** Clustered column chart of raw totals
- **B.** 100% stacked column chart
- **C.** Gauge
- **D.** Single pie chart for all facilities

### Q057 — Ranking over time

You want to show how the revenue rank of each transport service changes from month to month, with the leading category shifting position over time. Which visual is best?

- **A.** Ribbon chart
- **B.** Treemap
- **C.** Card
- **D.** Standard stacked area chart

### Q058 — Accessibility: keyboard navigation

Keyboard users tab through report visuals in an illogical sequence. Which pane lets the author adjust their navigation order?

- **A.** Filters pane
- **B.** Analytics pane
- **C.** Selection pane, Tab order
- **D.** Data pane

### Q059 — Dynamic average reference line

On a supported line chart of weekly mileage, a manager wants an automatically calculated average reference line. Which feature should you add?

- **A.** A constant line with a manually typed number
- **B.** A bookmark
- **C.** A page filter
- **D.** Average line in the Analytics pane

### Q060 — Key influencers: inputs

You want to test whether trailer type and departure shift are associated with delivery duration. Which setup fits the Key influencers visual?

- **A.** Analyze: trailer type; Explain by: duration only
- **B.** Analyze: delivery duration; Explain by: trailer type and departure shift
- **C.** Put all fields on a chart legend
- **D.** Add every field to a tooltip only

### Q061 — Paginated reports

Finance requires a print-ready settlement statement spanning many pages, with controlled page breaks and repeating headers. Which authoring tool is the best fit?

- **A.** Power BI Report Builder
- **B.** Power Query Editor
- **C.** Power BI Mobile
- **D.** DAX Query View

### Q062 — Scatter charts

You need to investigate the relationship between miles driven and fuel consumed, with one marker per truck. Which visual and field mapping is appropriate?

- **A.** Pie chart with miles summed
- **B.** Ribbon chart with fuel in the legend
- **C.** Scatter chart with miles on X, fuel on Y and truck as the point identifier
- **D.** Card with a single total

## Answer key and explanations

<details>
<summary>Reveal answers after completing the questions</summary>

- **Q036 — B (Storage mode: Import):** Import stores loaded data in the semantic model. Slicer interactions query that model instead of the SQL Server source; configure refresh for freshness.

- **Q037 — C (Direct Lake):** Direct Lake is designed for supported Fabric Delta tables in OneLake, subject to capacity and feature requirements.

- **Q038 — A (Data profiling: distribution):** Column distribution shows frequency and distinct/unique counts. Distinct counts different values; unique counts values occurring exactly once.

- **Q039 — D (Data profiling: missing values):** Column quality reports empty values, errors and valid values. Profiling initially uses the first 1,000 rows; switch to the full data set for a complete assessment.

- **Q040 — B (Pivot: column count):** Month remains a row-identifying column, and four service categories become columns. Total: 1 + 4 = 5.

- **Q041 — C (Data types):** Compatible strings convert to numbers; incompatible text yields a cell-level conversion error. Handle the error according to business rules.

- **Q042 — A (Extracting text):** Power Query text ranges use zero-based offsets: T is 0, X is 1, and 7 is 2. A length of one returns only 7.

- **Q043 — D (Trim text):** Trim removes surrounding whitespace while retaining internal spaces. The resulting text is `North Terminal`.

- **Q044 — B (Merge using a derived key):** Create matching keys first, then merge using a left outer join and expand the desired lookup column.

- **Q045 — C (Duplicate vs reference):** A duplicate copies the steps at creation time; a reference consumes the updated upstream query output. Additional downstream steps could change this result, but none exist here.

- **Q046 — A (Automatic date tables):** The Global Data Load setting controls new files. The separate Current File setting controls the open file.

- **Q047 — D (Numeric bins):** Numeric bins of a specified size create intervals of equal width. Bin size is not the same as the number of bins.

- **Q048 — B (Default aggregation):** Select the numeric column and change its default summarization to Max. A visual can still override the default when needed.

- **Q049 — C (Quick measure: monthly growth):** A time intelligence quick measure needs the base calculation and a suitable date field. The result compares the current month with the prior month.

- **Q050 — A (SSAS connection):** A live connection uses the deployed Analysis Services model. Freshness still depends on the upstream model and any caching or processing.

- **Q051 — D (Drilling a date hierarchy):** Drill down on the selected year to inspect its quarters. Expanding all or moving to the next level for every year does not restrict the view to the selected year.

- **Q052 — B (Font color from a field):** Field value conditional formatting uses a field or measure containing valid color values to control the font color.

- **Q053 — A (Flexible AI exploration):** A decomposition tree allows flexible drill paths through dimensions. Put the metric in Analyze and available dimensions in Explain by.

- **Q054 — C (Visual interactions):** Select the source visual and enable Edit interactions. Choosing Filter on the target replaces cross-highlighting with cross-filtering.

- **Q055 — D (Report page tooltips):** A report-page tooltip can show filtered visuals on hover. A Tooltip canvas size is a useful layout template; designate the page as usable as a tooltip and assign it if needed.

- **Q056 — B (Relative proportions):** A 100% stacked chart normalizes each facility to 100%, making the composition comparable even with different total volumes.

- **Q057 — A (Ranking over time):** A ribbon chart emphasizes changes in rank over a sequence of categories, such as months.

- **Q058 — C (Accessibility: keyboard navigation):** In the Selection pane, use Tab order to configure the sequence for keyboard navigation.

- **Q059 — D (Dynamic average reference line):** The average line computes the relevant average automatically. It differs from a fixed constant line. Availability depends on visual type.

- **Q060 — B (Key influencers: inputs):** Analyze contains the outcome of interest; Explain by contains possible explanatory factors. Association is not proof of causation.

- **Q061 — A (Paginated reports):** Report Builder authors paginated reports designed for fixed-layout, multipage documents and printing.

- **Q062 — C (Scatter charts):** Scatter charts show the relationship between two numerical measures. A truck identifier separates the points.

</details>

## Review tracker

| Domain | Questions | Correct |
|---|---:|---:|
| Prepare the data | 10 | ___ |
| Model the data | 5 | ___ |
| Visualize and analyze the data | 12 | ___ |
| Total | 27 | ___ |

## Topics needing more information

Source prompts about Q&A actions, Azure Maps options, export fields, wildcard behavior and an incomplete scatter-chart prompt lacked complete context or answer choices. Exact original answers have not been inferred. A standalone scatter-chart concept is included above instead. UI labels may vary with Power BI versions.

## Microsoft Learn references

- [Official PL-300 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Data profiling tools](https://learn.microsoft.com/en-us/power-query/data-profiling-tools)
- [Power Query conversion errors](https://learn.microsoft.com/en-us/power-query/dealing-with-errors)
- [Direct Lake](https://learn.microsoft.com/en-us/power-bi/enterprise/directlake-overview)
- [Auto date/time](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-auto-date-time)
- [Conditional table formatting](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-conditional-table-formatting)
- [Visual interactions](https://learn.microsoft.com/en-us/power-bi/create-reports/service-reports-visual-interactions)
- [Decomposition tree](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-decomposition-tree)
- [Report tooltips](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-tooltips)
- [Accessibility](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-accessibility-creating-reports)
- [Analytics pane](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-analytics-pane)
