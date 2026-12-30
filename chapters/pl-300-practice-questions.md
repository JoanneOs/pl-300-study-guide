# PL-300 Study Practice — 35 Scenario-Based Questions

**Triway Transportation Training Case Study** | Independent Learning Resource


## How to Use This Guide

- Choose **one best answer** for each question before expanding the answer key.
- Allow about **45–60 minutes** for the questions, then **20–30 minutes** for review.
- Give yourself one point per correct answer. Your practice goal is **32/35 or higher (91.4%)** *(not an official exam passing score)*.
- If you miss a question, explain the concept in your own words and reproduce it in Power BI Desktop.

---

## Practice Questions

### Prepare the Data

**1.** A training database for dispatch records fails to connect because its server certificate is not trusted. What should you do first?
- **A.** Delete the database and import it again.
- **B.** Review the error and verify the certificate trust chain and connection settings with the DBA.
- **C.** Change every column to Text.
- **D.** Disable certificate validation on all production connections.

**2.** The `Trips` query has `Revenue` and `FuelCost` columns. Before loading the data, you want another column containing the difference for every trip. Which action should you take?
- **A.** Create a report bookmark.
- **B.** Add a measure in DAX Query View.
- **C.** In Power Query, choose **Add Column > Custom Column** and use `[Revenue] - [FuelCost]`.
- **D.** Choose **Append Queries**.

**3.** A fuel budget file contains `TruckID`, `ExpenseType`, and `Amount`. You need one column for `Diesel` and another for `DEF`, with one row per truck. Which transformation is appropriate?
- **A.** Pivot `ExpenseType` using `Amount` as the values column.
- **B.** Unpivot `TruckID`.
- **C.** Append the file to itself.
- **D.** Split `TruckID` into two columns.

**4.** Trip records contain `FacilityID` but not the facility city. A separate `Facilities` table stores `FacilityID` and `City`. Which Power Query operation is best when you need `City` added to `Trips` while keeping unmatched trips?
- **A.** Append `Facilities` beneath `Trips`.
- **B.** Merge using a left outer join on `FacilityID`, then expand `City`.
- **C.** Group `Trips` by `Revenue`.
- **D.** Pivot the `City` column.

**5.** Dispatch sends a new trip CSV each month with the same column names. How should you combine January and February into one trip history?
- **A.** Merge on `Revenue`.
- **B.** Create a relationship between the two files using every column.
- **C.** Use **Remove Duplicates** on all rows before combining.
- **D.** Append the two queries.

**6.** You have a cleaned staging query called `Trips_Staging`. Both a `Revenue` query and a `Fuel` query need to inherit any future changes to its cleanup steps. What is the best approach?
- **A.** Duplicate the query twice and maintain three sets of cleanup steps.
- **B.** Export the staging table to a static CSV for each report.
- **C.** Create **Reference** queries from `Trips_Staging`.
- **D.** Create two report bookmarks.

**7.** Some maintenance jobs have no customer assigned. Two transactional tables contain blank `CustomerName` values. How should you avoid incorrectly treating unrelated jobs as belonging to the same customer?
- **A.** Preserve the records, investigate missing keys, and use a proper customer dimension and ID rather than joining unknown names.
- **B.** Replace every missing name in both tables with the same name and assume they are the same customer.
- **C.** Delete all jobs with missing names without reviewing them.
- **D.** Use `CustomerName` as a unique key even if it repeats.

**8.** An imported `Trips` table has 60 columns, but a planned report uses only 12. Audit checks also confirm that some rows are accidental duplicate imports. What is a sensible optimization?
- **A.** Convert all numeric values to text.
- **B.** Keep needed columns and remove only verified duplicate records.
- **C.** Keep all columns and add more visuals to every page.
- **D.** Convert all date-only values to timestamps.

---

### Model the Data

**9.** Power BI automatically detects a relationship between `Trips[Status]` and `Drivers[Status]`. Both columns contain values like `Active`. What should you do?
- **A.** Review and remove the inappropriate relationship; create the intended relationship using `DriverID`.
- **B.** Keep it because autodetected relationships are always correct.
- **C.** Force a many-to-many relationship between the status columns.
- **D.** Rename both tables to the same name.

**10.** `Drivers` contains one row for each driver; `Trips` contains many trips per driver. Which rule is required for the `Drivers` side of a one-to-many relationship on `DriverID`?
- **A.** Every `DriverID` must be a decimal number.
- **B.** Both tables must have the same number of rows.
- **C.** The `Trips` table cannot contain repeated `DriverID` values.
- **D.** `DriverID` values on the `Drivers` side must be unique.

**11.** The dispatch model uses DirectQuery. A learner wants Power BI to generate a built-in year-over-year time intelligence quick measure. What should you explain?
- **A.** All measures are prohibited in DirectQuery.
- **B.** Quick measures work only when a report is published as an app.
- **C.** Time intelligence quick measures are not supported in DirectQuery mode; evaluate supported manually authored calculations or a suitable storage design.
- **D.** Changing the field name enables every quick measure type.

**12.** Triway already has a `[Total Revenue]` measure. You need a measure that always evaluates revenue for Texas. Which expression applies the required filter?
- **A.** `CALCULATE([Total Revenue], Trips[State] = "TX")`
- **B.** `SUM(Trips[State])`
- **C.** `COUNTROWS(Trips)`
- **D.** `AVERAGE(Trips[Revenue])`

**13.** A `Time Analysis` calculation group contains `Current Period`, `Prior Period`, and `Growth Rate`. The `Growth Rate` expression returns `0.15`, but the other items should retain their original currency formats. What do you configure?
- **A.** Format all measures in the semantic model as percentages.
- **B.** Set a dynamic format string of `"0.0%"` on the `Growth Rate` calculation item only.
- **C.** Multiply all currency results by 100.
- **D.** Rename the calculation group to `Percent`.

**14.** An executive report displays thousands of individual trip records per visual, but leadership only needs monthly revenue by region. What change would reduce the level of detail while preserving the relevant totals?
- **A.** Keep a random 10% of trips and label it total revenue.
- **B.** Add every transaction ID to the visual.
- **C.** Aggregate revenue by month and region for the executive view.
- **D.** Increase the report page size.

**15.** The `Expenses` table stores actual cost for each transaction in `Amount`. Which measure gives the total expense for the selected period?
- **A.** `MEDIAN(Expenses[Amount])`
- **B.** `SUM(Expenses[Amount])`
- **C.** `COUNT(Expenses[Amount])`
- **D.** `MAX(Expenses[Amount])`

**16.** A delivery performance matrix takes several seconds to update whenever the month changes. Which tools help identify whether its queries or rendering are slow?
- **A.** Change the report theme.
- **B.** Only increase scheduled refresh frequency.
- **C.** Use a bookmark to hide the matrix permanently.
- **D.** Record the interaction in **Performance Analyzer** and inspect the relevant DAX query in **DAX Query View**.

**17.** You already have measures for `Gross Revenue`, `Refunds`, and `Discounts`, all expressed as positive amounts. How do you calculate net revenue that responds to report filters?
- **A.** Create an explicit measure: `[Gross Revenue] - [Refunds] - [Discounts]`.
- **B.** Set an implicit count aggregation on `Revenue`.
- **C.** Put a static net revenue total in a text box.
- **D.** Convert the three measures to text and concatenate them.

**18.** Two training tables contain driver assignments for different regions. Their columns are in the same order with compatible types. Which DAX expression produces a calculated table containing all assignments, including duplicates?
- **A.** `UNION('North Assignments', 'South Assignments')`
- **B.** `INTERSECT('North Assignments', 'South Assignments')`
- **C.** `EXCEPT('North Assignments', 'South Assignments')`
- **D.** `FILTER('North Assignments', FALSE())`

**19.** You want to inspect the minimum, maximum, and average of the loaded numeric `Miles` column quickly without building a report visual. Which DAX Query View command is useful?
- **A.** Show data preview only.
- **B.** Create a dashboard tile.
- **C.** Right-click `Miles`, choose **Quick queries**, then **Show column statistics**.
- **D.** Use a report theme.

**20.** You need a reliable year-over-year revenue measure using classic DAX time intelligence. The model has trip dates but no calendar table. What should you add first?
- **A.** A table with repeated month names only.
- **B.** A text field showing the current year only.
- **C.** An unrelated dashboard tile.
- **D.** A continuous `Date` table with unique dates, marked as a date table and related to `Trips`.

---

### Visualize and Analyze the Data

**21.** Dispatch managers want to choose a carrier and a trip date range directly on the report page. Cards and charts should respond to these selections. What should you add?
- **A.** A separate report for every carrier and every day.
- **B.** A carrier slicer and a date-range slicer.
- **C.** An image containing the list of carriers.
- **D.** A fixed constant line for each date.

**22.** A region slicer is visible on **Overview**. Its selection must also filter **Expenses**, but you do not want to show an extra slicer on **Expenses**. How should you configure that page?
- **A.** Enable **Visible** and disable **Sync**.
- **B.** Remove the region relationship from the model.
- **C.** Create a copy of the report for each region.
- **D.** Enable **Sync** and disable **Visible** for **Expenses** in the **Sync slicers** pane.

**23.** A report reader wants to find a specific facility from a long list and see only shipments with revenue above $3,000. Which filtering setup is most useful?
- **A.** Provide searchable facility filtering and an advanced numeric filter for revenue.
- **B.** Allow custom chart colors only.
- **C.** Export every chart as an image.
- **D.** Add a constant line without filtering any records.

**24.** A bar chart ranks facilities by total miles from smallest to largest. You want the largest bars first without changing the source data or model. What should you change?
- **A.** Reverse the row order in the source CSV.
- **B.** Change the background color of the chart.
- **C.** Use the visual's **More options (`...`)** menu and sort by `Total Miles` descending.
- **D.** Rename each facility to include its mileage.

**25.** You want a button that restores a report page to its saved default slicers, sort order, and visible visuals. Which feature is best?
- **A.** Create a report bookmark with the required **Data** and **Display** settings, and assign it to a button.
- **B.** Schedule a model refresh every time the button is pressed.
- **C.** Add a new calculated column.
- **D.** Export the report as a static PDF.

**26.** A daily fuel-cost line chart suddenly shows several unusual peaks. You need a feature that finds unexpected observations and offers possible explanations. What should you use?
- **A.** A normal report theme.
- **B.** A table relationship.
- **C.** A date label on the X-axis only.
- **D.** Anomaly detection on the supported time-series line chart.

**27.** A stacked column chart compares monthly revenue from two service types. Management wants a horizontal line marking a fixed $50,000 target. Which built-in reference line is appropriate?
- **A.** A median line on the stacked column chart.
- **B.** A percentile line on the stacked column chart.
- **C.** A Y-axis constant line.
- **D.** A minimum line on the stacked column chart.

**28.** On a chart of weekly completed deliveries, a manager notices a jump from one week to the next. They want Power BI to suggest what contributed to that change from the selected point. Which feature should they try?
- **A.** Use **Append Queries**.
- **B.** Right-click the supported data point and use **Analyze** (such as **Explain the increase** when available).
- **C.** Turn on a report subscription.
- **D.** Change the chart font.

**29.** A business analyst wants to identify which characteristics—such as distance, facility, and time of day—are associated with late deliveries across many trips. Which AI visual is best suited to this analysis?
- **A.** A constant line.
- **B.** A single static card.
- **C.** Key influencers.
- **D.** A report bookmark.

**30.** A facility summary chart shows a total number of trips. Users need to right-click one facility and open a dedicated page with detailed trips for that facility. What should you configure?
- **A.** A report tooltip with only the report title.
- **B.** A drillthrough page with `FacilityID` in its drillthrough filters.
- **C.** An unrelated slicer on a new page.
- **D.** A duplicate of the entire semantic model for every facility.

---

### Manage and Secure Power BI

**31.** Management wants one single-page overview in Power BI Service with tiles from separate **Operations** and **Finance** reports, which use different semantic models. What should you create?
- **A.** A Power Query staging query.
- **B.** A Power BI dashboard with tiles pinned from the reports.
- **C.** A single DAX calculated column.
- **D.** A Desktop bookmark that combines semantic models.

**32.** A finance analyst already has **Read** access to a shared, published semantic model. They should create their own reports using it, but not edit the source model. Which additional permission is appropriate?
- **A.** Write.
- **B.** Reshare alone.
- **C.** Workspace Admin.
- **D.** Build.

**33.** You created an RLS role that limits managers to their assigned region. After publishing, where do you assign an approved manager security group to that role?
- **A.** In the semantic model **Security** settings in Power BI Service.
- **B.** In the report theme settings.
- **C.** In the Power Query column quality view.
- **D.** In the visual sorting menu.

**34.** The sensitivity-label feature is missing for everyone in the company, even users with suitable licenses and item permissions. What should the administrator verify first?
- **A.** That a slicer has been added to each report.
- **B.** That the model uses a many-to-many relationship.
- **C.** That every report has a custom theme.
- **D.** That the tenant has enabled sensitivity labeling and Microsoft Purview labels are published to the intended users.

**35.** An analyst already has **Read** and **Build** access and can create their own reports. The model owner also wants them to be able to grant others access to the same semantic model without editing it. Which additional permission is relevant?
- **A.** Write.
- **B.** Read again.
- **C.** Reshare.
- **D.** Row-level security membership alone.

---

## Answer Key and Explanations

<details>
<summary><strong>Click to expand the Quick Answer Key</strong></summary>

| Questions | Answers |
| :--- | :--- |
| **1–5** | 1: **B**, 2: **C**, 3: **A**, 4: **B**, 5: **D** |
| **6–10** | 6: **C**, 7: **A**, 8: **B**, 9: **A**, 10: **D** |
| **11–15** | 11: **C**, 12: **A**, 13: **B**, 14: **C**, 15: **B** |
| **16–20** | 16: **D**, 17: **A**, 18: **A**, 19: **C**, 20: **D** |
| **21–25** | 21: **B**, 22: **D**, 23: **A**, 24: **C**, 25: **A** |
| **26–30** | 26: **D**, 27: **C**, 28: **B**, 29: **C**, 30: **B** |
| **31–35** | 31: **B**, 32: **D**, 33: **A**, 34: **D**, 35: **C** |

</details>

<details>
<summary><strong>Click to expand Detailed Explanations</strong></summary>

### Prepare the Data

1. **B — Review the error and verify the certificate trust chain and connection settings with the DBA.**  
   *Why:* This is a connection security problem, not a data problem. Fix the certificate or connection configuration instead of deleting data or weakening production security.

2. **C — In Power Query, choose Add Column > Custom Column and use `[Revenue] - [FuelCost]`.**  
   *Why:* A custom column is a Power Query transformation written in M. It calculates a value for each row before the data is loaded. Give the column a meaningful name, such as `RevenueAfterFuel`.

3. **A — Pivot `ExpenseType` using `Amount` as the values column.**  
   *Why:* Pivot turns distinct values into column headings. If a truck has multiple amounts for an expense type, choose the aggregation that matches the business question, such as **Sum**.

4. **B — Merge using a left outer join on `FacilityID`, then expand `City`.**  
   *Why:* Merge joins tables using a matching key. A left outer join keeps all trip rows even if a facility cannot be matched; expanding `City` adds the needed field.

5. **D — Append the two queries.**  
   *Why:* Append stacks rows and matches columns by name. Unlike a merge, it does not need a matching key between the monthly records.

6. **C — Create Reference queries from `Trips_Staging`.**  
   *Why:* A reference uses the output of its upstream query. When that query is evaluated or refreshed, changes flow into the dependent queries. A duplicate has its own independent copy of the steps.

7. **A — Preserve the records, investigate missing keys, and use a proper customer dimension and ID rather than joining unknown names.**  
   *Why:* Missing names do not establish that two records belong to the same customer. Keep legitimate records, check business rules, and use an explicit unknown dimension member only when designed appropriately.

8. **B — Keep needed columns and remove only verified duplicate records.**  
   *Why:* Less unnecessary data generally means a smaller and more efficient imported model. Confirm duplicates are actual errors before removing them, because two legitimate trips can look alike.

### Model the Data

9. **A — Review and remove the inappropriate relationship; create the intended relationship using `DriverID`.**  
   *Why:* Matching column names or values do not prove a real business relationship. Use the key that identifies the driver and verify cardinality and filter direction.

10. **D — `DriverID` values on the `Drivers` side must be unique.**  
    *Why:* The dimension is the "one" side, so each driver key must identify a single row. The fact table (`Trips`) can repeat that key for multiple trips.

11. **C — Time intelligence quick measures are not supported in DirectQuery mode; evaluate supported manually authored calculations or a suitable storage design.**  
    *Why:* The restriction is specific to time intelligence quick measures, not all DAX measures. Storage mode and source behavior matter.

12. **A — `CALCULATE([Total Revenue], Trips[State] = "TX")`**  
    *Why:* `CALCULATE` modifies the filter context for the expression. Here the `State` filter is set to `"TX"` while other applicable filters remain in effect.

13. **B — Set a dynamic format string of `"0.0%"` on the `Growth Rate` calculation item only.**  
    *Why:* Formatting the single calculation item displays `0.15` as `15.0%` without converting the numeric result to text or changing the other items.

14. **C — Aggregate revenue by month and region for the executive view.**  
    *Why:* A summary at month and region grain uses fewer data points. Keep detailed data separately if drillthrough or other analysis requires it.

15. **B — `SUM(Expenses[Amount])`**  
    *Why:* `SUM` adds numeric amounts. `COUNT` counts nonblank values, `MEDIAN` finds the middle value, and `MAX` returns the largest value.

16. **D — Record the interaction in Performance Analyzer and inspect the relevant DAX query in DAX Query View.**  
    *Why:* Performance Analyzer separates visual timing components (DAX query, visual display, other) so you can identify bottlenecks. DAX Query View lets you inspect and test those queries directly.

17. **A — Create an explicit measure: `[Gross Revenue] - [Refunds] - [Discounts]`.**  
    *Why:* An explicit measure combines reusable calculations and evaluates dynamically within the current filter context across dates, regions, and other selections.

18. **A — `UNION('North Assignments', 'South Assignments')`**  
    *Why:* Unlike SQL `UNION`, DAX `UNION` stacks rows and **keeps duplicates**. It matches columns by position rather than by name.

19. **C — Right-click `Miles`, choose Quick queries, then Show column statistics.**  
    *Why:* **Show column statistics** generates a summary query appropriate to the column data type directly in DAX Query View.

20. **D — A continuous `Date` table with unique dates, marked as a date table and related to `Trips`.**  
    *Why:* A proper date dimension provides continuous calendar coverage with unique keys, required for classic DAX time intelligence functions such as `SAMEPERIODLASTYEAR`.

### Visualize and Analyze the Data

21. **B — A carrier slicer and a date-range slicer.**  
    *Why:* Slicers are interactive canvas filters that let readers choose values and dynamically update relevant visuals without duplicating reports.

22. **D — Enable Sync and disable Visible for Expenses in the Sync slicers pane.**  
    *Why:* **Sync** determines where selections apply; **Visible** determines where the slicer control appears.

23. **A — Provide searchable facility filtering and an advanced numeric filter for revenue.**  
    *Why:* Search helps users locate a value in a long list. Advanced filtering supports conditions such as *is greater than* a specified numeric amount.

24. **C — Use the visual's More options (`...`) menu and sort by `Total Miles` descending.**  
    *Why:* Visual sorting changes presentation without altering the underlying data. Sort descending to place the largest measure values first.

25. **A — Create a report bookmark with the required Data and Display settings, and assign it to a button.**  
    *Why:* A bookmark captures selected report states (filters, slicers, sorting, visibility) so users can restore a default view with one click.

26. **D — Anomaly detection on the supported time-series line chart.**  
    *Why:* Anomaly detection compares observed values with expected behavior over time, highlighting unusual points and suggesting possible explanations for review.

27. **C — A Y-axis constant line.**  
    *Why:* A constant line marks a fixed benchmark and is supported on stacked column charts. Median, minimum, and percentile lines are not standard Analytics pane options on stacked column charts.

28. **B — Right-click the supported data point and use Analyze (such as Explain the increase when available).**  
    *Why:* **Analyze** generates automated insights for a selected change on supported visuals. Results highlight statistical associations rather than proving causation.

29. **C — Key influencers.**  
    *Why:* Key influencers analyzes data to show which factors are associated with a selected outcome across records.

30. **B — A drillthrough page with `FacilityID` in its drillthrough filters.**  
    *Why:* Drillthrough lets users navigate from a summary visual to a dedicated detail page while passing the selected filter context.

### Manage and Secure Power BI

31. **B — A Power BI dashboard with tiles pinned from the reports.**  
    *Why:* A Power BI Service dashboard brings together pinned tiles from multiple reports or semantic models into a single-page overview.

32. **D — Build.**  
    *Why:* **Build** permission allows users to create new reports or content from an existing semantic model without granting rights to edit the source model.

33. **A — In the semantic model Security settings in Power BI Service.**  
    *Why:* RLS roles are defined in Desktop, while user/group membership is assigned in the Service under the semantic model's **Security** settings.

34. **D — That the tenant has enabled sensitivity labeling and Microsoft Purview labels are published to the intended users.**  
    *Why:* When the feature is missing for everyone, check tenant-wide enablement and label publication policies first.

35. **C — Reshare.**  
    *Why:* **Reshare** allows a user to grant others access to the semantic model without giving them **Write** permission to modify it.

</details>

---

## Review and Track Your Progress

| Domain | Questions | Score |
| :--- | :--- | :--- |
| **Prepare the Data** | 1–8 | `___ / 8` |
| **Model the Data** | 9–20 | `___ / 12` |
| **Visualize and Analyze the Data** | 21–30 | `___ / 10` |
| **Manage and Secure Power BI** | 31–35 | `___ / 5` |
| **Total** | **35** | **`___ / 35`** |

Calculate your percentage: `(correct answers ÷ 35) × 100`

---

## Microsoft Learn References

- [PL-300 Official Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Power Query Documentation](https://learn.microsoft.com/en-us/power-query/)
- [Power BI Modeling and Relationships Guidance](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema)
- [Quick Measures and Their Limitations](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-quick-measures)
- [DAX Reference](https://learn.microsoft.com/en-us/dax/)
- [DAX Query View](https://learn.microsoft.com/en-us/power-bi/transform-model/dax-query-view)
- [Slicers and Synchronization](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-slicers)
- [Report Bookmarks](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-bookmarks)
- [Analytics Pane and Reference Lines](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-analytics-pane)
- [Semantic Model Permissions](https://learn.microsoft.com/en-us/power-bi/connect-data/service-datasets-permissions)
- [Sensitivity Label Requirements](https://learn.microsoft.com/en-us/power-bi/enterprise/service-security-sensitivity-label-overview)
