# Final Review — From Raw Loads to Business Decisions

**Goal:** Demonstrate the four PL-300 skill areas using one realistic reporting project, then identify gaps before attempting the official exam. All TriWay records are synthetic.

## Exam readiness

The official Microsoft study guide is the authority for current skills and weights. Use the [certification coverage checklist](exam-coverage.md) to track what you can actually do without following a video.

- [ ] Prepare the data — connect, profile, clean, transform and load.
- [ ] Model the data — relationships, dates, calculations and performance.
- [ ] Visualize and analyze — report design, usability, exploration and analytics.
- [ ] Manage and secure Power BI — workspaces, distribution, refresh, and permissions.

Mark a skill mastered only after you can explain it, demonstrate it, and troubleshoot an error. A practice assessment is a diagnostic, not a guarantee of passing.

## Capstone: TriWay Transportation Operations Report

**Business question:** Which tractors, customers, lanes and months generate revenue efficiently, and which operations require attention?

Use the [raw loads CSV](../data/triway-relay-loads-raw.csv) for cleaning practice and the following controlled training tables for verifying the downstream report:

- [FactLoads](../data/triway-fact-loads.csv)
- [FactExpenses](../data/triway-fact-expenses.csv)
- [DimTractor](../data/triway-dim-tractor.csv)

The controlled tables intentionally keep the numbers small and predictable. Add fictional customers, routes and statuses if you want more detailed analysis; do not mix actual business or learner details into this public project.

| Phase | Deliverable |
| --- | --- |
| 1. Requirements | Define grain, target audience, and three measurable business questions. |
| 2. Data preparation | Profile raw columns, resolve errors with documented rules, set data types, validate keys. |
| 3. Modeling | Build FactLoads and FactExpenses, DimTractor, and a date dimension; verify relationship directions and uniqueness. |
| 4. DAX | Revenue, Miles, Revenue per Mile, Expenses, Contribution, Contribution Margin; add a date-aware metric and explain its filter context. |
| 5. Report | Executive overview, tractor performance, and load detail; add date and tractor slicers, drillthrough, accessible labels and useful tooltips. |
| 6. Analysis | Identify an operational issue and recommend an action; use the appropriate visual and explain whether the result is correlation or causation. |
| 7. Service | If licensed, publish to a training workspace, configure credentials and refresh as applicable, and test Viewer/RLS behavior with a non-privileged test identity. |
| 8. Quality | Validate totals, test filters and security, document the model and sources. |

### Controlled totals

| Metric | Expected |
| --- | ---: |
| Total revenue | $1,730 |
| Miles | 615 |
| Fleet revenue per mile | $2.81 |
| Recorded expenses | $360 |
| Contribution | $1,370 |
| Contribution margin | 79.19% |

Contribution excludes costs not present in the sample. Do not label it net profit. If your grand total differs, check row counts, merge expansion, relationships, date filters, and measure definitions.

### Report acceptance checklist

- [ ] Each fact table has clearly documented grain.
- [ ] Keys are unique on the one side; relationships filter correctly.
- [ ] Weighted RPM equals total revenue divided by total miles, not the average of individual ratios.
- [ ] Empty or zero denominators have intentional handling.
- [ ] Date slicers use the shared date dimension.
- [ ] Navigation and report interactions work; visuals have meaningful titles and accessible contrast.
- [ ] RLS is tested as a consumer, not just a workspace administrator.
- [ ] No actual sensitive business data or credentials are included.
- [ ] Project README explains business context, technical decisions and insights.
- [ ] Performance Analyzer checked; report changes addressed where useful.

## Original scenario assessment

Try the questions before opening the answer key. These are independent exam-style scenarios, not official exam questions.

### Prepare the data

1. TriWay receives a new CSV every month. Which connector and transformation strategy automate the combination?
2. The same truck appears in both a loads file and a truck lookup. Which operation adds its vehicle class without stacking rows?
3. You need to inspect a million-row table for invalid driver codes. What profiling setting matters?
4. A 01/02/2026 text value converts to the wrong date. What should you change?
5. A SQL report needs frequent updates, but the database is slow. Which tradeoff should you examine before choosing DirectQuery?
6. A confidential employee file is combined with public weather data. Which Power Query protection helps prevent unintended cross-source data transfer?
7. A source has repeated load IDs because each load can have several stops. Should you remove duplicate load IDs immediately?

### Model the data

8. Two fact tables need to be filtered consistently by tractor. What model design avoids a direct fact-to-fact relationship?
9. A report shows $2.94 as fleet RPM; totals imply $2.81. What likely went wrong?
10. A delivery-date analysis should use an inactive relationship to the Date table. Which DAX function can activate it for one measure?
11. A percentage must compare each tractor with the fleet while retaining date filters. Which function can remove only the tractor filter?
12. A calculated column is used to categorize each load by mileage. Why might a column be appropriate instead of a measure?
13. A calculation should work on the selected month's previous year. What model component is essential to reliable time intelligence?
14. A semantic model is unnecessarily large after importing many unique text fields. What should you investigate?
15. A designer needs one reusable calculation pattern for multiple measures, such as YTD. Which feature is suitable?

### Visualize and analyze

16. A user wants to select a tractor in the summary and open its detailed loads on another page. Which report feature?
17. Users need to see different measures or fields via a selector. Which feature is designed for that?
18. Revenue and mileage generally rise together. Does that establish that adding miles always increases profitability?
19. A page changes when a chart is clicked but should leave another chart unaffected. Where do you control this?
20. A report contains many visuals and feels slow. What tool helps diagnose visual and query duration?
21. A report viewer wants an alert when a supported dashboard tile passes a value. Where would you configure it?
22. An AI-generated narrative suggests a conclusion not supported by the data. What should the analyst do?

### Manage and secure

23. A manager needs to see only their assigned tractors. Which security feature restricts rows by user?
24. An analyst wants to grant consumers a curated package of content rather than workspace editing rights. Which distribution option?
25. A cloud service must refresh data in an internal on-premises SQL system. What connection component may be required?
26. A report is certified or promoted. Does that replace permission management?
27. A user has Build permission on a semantic model. Does that automatically make them a workspace Admin?
28. RLS appears ineffective when a workspace Member opens a report. What should you check?

<details>
<summary>Answer key and reasoning</summary>

1. Folder connector and combine files; verify the schema and sample-file transformations.
2. Merge on TractorID, then expand the class field. Confirm one valid matching row before expanding.
3. Profile based on the entire dataset, not merely the default first 1,000 rows (when practical).
4. Use Change Type with Locale and the appropriate source culture.
5. Query responsiveness, source load, network, caching, supported capabilities and freshness; Import with appropriate refresh may be faster.
6. Privacy levels.
7. No. Define the grain and validate whether they are legitimate stop records.
8. Shared DimTractor with one-to-many relationships to each fact.
9. Averaging individual revenue-per-mile ratios. Divide overall revenue by overall miles instead.
10. USERELATIONSHIP inside CALCULATE.
11. REMOVEFILTERS(DimTractor) inside CALCULATE, if that is the intended filter-removal scope.
12. A stable row-level category used as a slicer or grouping needs a column.
13. A correct, continuous date table with suitable relationships and configuration.
14. Remove unused columns and inappropriate high-cardinality attributes, review data types, and keep only necessary history.
15. Calculation group; evaluate compatibility and behavior of explicit measures.
16. Drillthrough.
17. Field parameters.
18. No. More miles can incur additional expenses and correlation does not prove causation.
19. Edit interactions.
20. Performance Analyzer.
21. Create a data alert on a supported numeric tile in Power BI Service when available.
22. Validate the result against the underlying data and correct or discard the generated statement.
23. Row-level security, typically dynamic RLS for multiple managers.
24. A Power BI app with appropriate audience and permissions.
25. An on-premises data gateway, configured with the right data source/credentials.
26. No. Endorsement communicates trust or recommendation; access still needs authorization.
27. No. Build is a semantic-model permission, not a workspace role.
28. Workspace roles with edit permissions are not subject to RLS in the same way as read-only consumers; test as the intended Viewer role and identity.

</details>

## Teach it in 45 seconds

Pick one topic and explain it without reading: **Merge vs Append**, **Import vs DirectQuery**, **row context vs filter context**, **measure vs calculated column**, **drilldown vs drillthrough**, or **workspace role vs RLS**. Give one business example and one mistake to avoid.

## Ready to schedule?

1. Complete the official free [practice assessment](https://learn.microsoft.com/en-us/credentials/certifications/power-bi-data-analyst-associate/).
2. Record the domains where you missed questions.
3. Rebuild the relevant labs without copying the steps.
4. Review the current [official PL-300 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300) and exam policies.
5. Repeat targeted practice until you can explain your decisions confidently. Do not memorize question dumps.

[Back to the study guide](../README.md) · [Technical vocabulary](technical-vocabulary.md)
