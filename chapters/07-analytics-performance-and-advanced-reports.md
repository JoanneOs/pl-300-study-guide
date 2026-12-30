# Chapter 7 — Analytics, Performance, and Advanced Reports

**PL-300 | Microsoft Power BI Data Analyst Associate**  
**Exam domains:** Visualize and analyze data; model performance. **Priority: High** for selecting the right analytics feature and diagnosing performance; **Medium** for supporting settings. Priority labels are study recommendations, not official question frequency.

A manager asks, "Why did delivery costs rise?" A good analyst can show the trend, investigate likely drivers, and explain the limits of the evidence.

## 7.1 Know which question you are answering

| Question | Analysis |
| :--- | :--- |
| What happened to fleet revenue? | Descriptive: totals and trends |
| Why might expenses have increased? | Diagnostic: investigate contributing factors |
| What might next month's costs look like? | Predictive: forecast using suitable historical data |
| What action should dispatch consider? | Prescriptive: evaluate options against constraints |

A report can reveal associations, but cannot prove causation by itself. A tractor with lower RPM may have short-haul or deadhead assignments; do not blame a driver without analyzing context.

## 7.2 Reference lines, forecasts and uncertainty

In a supported visual, select it and inspect the Analytics/format options. Availability depends on visual type and configuration.

| Feature | Use | TriWay example |
| :--- | :--- | :--- |
| Constant line | Fixed target or benchmark | Revenue target of $1,500 |
| Average/median line | Summarize a distribution | Typical daily mileage |
| Percentile line | Relative threshold | 90th percentile delivery duration |
| Error bars | Display uncertainty or bounds | Confidence interval from an appropriate analysis |
| Forecast | Estimate future values from historical series | Forecast monthly fuel expense |
| Anomaly detection | Flag unexpected observations on supported time-series line charts | Unusual mileage spike |

Select the correct visual and verify units, date intervals, and assumptions. Forecasting is not guaranteed to be accurate, and a three-point training series is not enough for a credible forecast. A constant line does not predict anything.

### Hands-on: trend and anomaly exercise

Create this independent fictional DailyOperations table with one row per date:

| Date | Miles | FuelCost |
| :--- | ---: | ---: |
| 2026-02-01 | 310 | 134 |
| 2026-02-02 | 325 | 145 |
| 2026-02-03 | 300 | 130 |
| 2026-02-04 | 315 | 138 |
| 2026-02-05 | 690 | 310 |
| 2026-02-06 | 305 | 136 |
| 2026-02-07 | 320 | 140 |
| 2026-02-08 | 330 | 150 |

1. Set Date to Date and create a line chart over dates with SUM(FuelCost).
2. Add a constant line of $150 where supported. February 5 visibly exceeds the benchmark.
3. Try anomaly detection if the visual exposes it; inspect the suggested explanation and sensitivity. Algorithm results can vary.
4. Filter to February 1–4 and compare the average cost: $136.75; February 5 is $310.
5. Explain what you still need to know (distance, fuel price, vehicle, route, purchase timing). This data is synthetic and is too small for a meaningful operational forecast.

## 7.3 Grouping, binning, and clustering

- **Groups:** Combine category values into meaningful categories, such as a list of facilities into operating regions. Select points/fields and create a group when supported.
- **Bins:** Bucket a numeric or date column into intervals, for example mileage in 100-mile intervals. Create bins from a supported column, then build a histogram-like column chart. Not the same as grouping categories.
- **Clustering:** Find observations with similar attributes using a supported scatter visual's grouping/clustering options. Investigate cluster definitions; they are not predetermined labels.

Use a consistent business rule when groups should be reusable. A DAX or Power Query column may be better than a report-specific grouping.

## 7.4 Analyze and AI visuals

| Tool | Best use |
| :--- | :--- |
| Analyze / explain a change | Investigate a change at a selected supported data point |
| Key influencers | Identify factors associated with a selected outcome |
| Decomposition tree | Break a measure down by dimensions in different orders |
| Copilot narrative | Summarize supported report content using natural language |

Example: Analyze why one week has higher costs, or use Key influencers to explore which factors are associated with late loads. A decomposition tree can split total revenue by tractor, then origin facility or customer. Verify every AI-generated statement against the model; statistics and generated narratives may not establish a cause.

## 7.5 Visual calculations: a calculation inside the visual

Visual calculations operate on the data already arranged in a visual, rather than being reusable model measures. Use a model measure if the metric must be reused in many reports or depend on model-level logic.

Create a table with Date and a [Daily Miles] measure using the lab in section 7.2. Sort dates ascending and select **New visual calculation**, if available in your Desktop version. Try a running sum using the built-in template or:

~~~dax
Running Miles = RUNNINGSUM([Daily Miles])
~~~

First two cumulative values are 310 and 635. Last value is 2,895. A visual calculation belongs to that visual, uses its order/axes, and can behave differently when layout changes. The result is not a new reusable semantic-model column. Availability and supported visual types can change; use the documented visual calculation feature in the current release.

## 7.6 Copilot and report authoring

Copilot requires an eligible environment and permissions; check Microsoft documentation and your tenant administrator. Do not assume that a free personal Desktop installation alone provides access.

When enabled, select the semantic model/report and open Copilot in the report editing experience. Try:

- Suggest report content for a fleet operations audience.
- Create a page with monthly revenue, miles, RPM and a tractor comparison.
- Add a narrative summarizing the selected page.
- Ask for a summary of the semantic model, including its key measures.

Review the generated visuals, DAX, filters, relationships and claims. Check the narrative's references, and refresh the narrative if needed after changing its filter context. Never send confidential operational information to a service that is not approved for it. If access is unavailable, practice manually and describe the feature rather than fabricating a successful Copilot test.

## 7.7 Report usability settings

These are exam-relevant even though they are not all new chart types.

| Requirement | Feature or action |
| :--- | :--- |
| Fixed-layout multipage invoice/manifest for printing | Paginated report with Report Builder or supported authoring workflow |
| Mobile readers | Mobile layout designed for a phone |
| Keyboard and screen-reader users | Meaningful alt text, clear labels, logical tab order, and contrast |
| Reader chooses different visual fields | Personalize visuals (enable for the report and supported visual) |
| Reader downloads underlying/summarized records | Configure report export settings and respect tenant/permission rules |
| Design a layered pop-up explanatory panel | Selection pane groups and controls visibility; bookmark captures display state |
| Repeated slicer selection on hidden control on another page | Sync slicers: Sync enabled, Visible disabled |
| Monitor current source data | Automatic page refresh on supported DirectQuery scenarios; eligible intervals depend on capacity/settings |

Automatic page refresh reissues visual queries. Scheduled semantic-model refresh updates imported data. They are not interchangeable. Do not promise a specific refresh interval without checking source and capacity configuration.

**Practice:** Take the Chapter 6 report, add mobile layout, tab order and alt text, and test a bookmark with Data disabled so it can toggle visibility without resetting slicers. Configure export and personalization only as permitted for the audience.

## 7.8 Performance: find the bottleneck first

| Symptom | Check |
| :--- | :--- |
| Slow report even with simple charts | Source response, model size, relationships |
| One slow visual | Performance Analyzer: DAX query, visual display, other time |
| Long data refresh | Power Query operations, folding, gateway, source load |
| Large Import model | High-cardinality unused columns, rows, granularity |
| Unexpected filter propagation | Cardinality, active path, bidirectional relationships |

**Performance Analyzer** in Desktop: start recording, refresh visual(s) or perform the troublesome interaction, stop recording and inspect timings. Copy the relevant DAX query or open it in DAX Query View where supported. Don't assume the highest duration is always a slow DAX expression; rendering and external waits also contribute.

In DAX Query View, test a simple diagnostic query against the Chapter 4 model:

~~~dax
EVALUATE
SUMMARIZECOLUMNS(
    DimTractor[TractorLabel],
    "Revenue", [Total Revenue],
    "Miles", [Total Miles],
    "RPM", [Fleet RPM]
)
~~~

Expected rows: Tractor 1 $1,015/370 miles/$2.74; Tractor 2 $715/245 miles/$2.92. EVALUATE returns a table of query results, not a measure definition. Quick queries can show column statistics; use supported query options.

### Optimize deliberately

- Remove unused rows/columns at the source or Power Query. Hiding a column doesn't remove storage.
- Use appropriate grain; aggregate older detail only if the business can accept the lost detail.
- Prefer star schema and justified relationships.
- Use explicit efficient measures; avoid unnecessary iterators and repeated logic when a simple aggregation is sufficient.
- Reduce unnecessary visuals/queries per page.
- For DirectQuery, work with the source/database owner on query performance. Choose Import when appropriate.
- Compare before and after using the same filter, visual and environment. Document any loss of detail.

## Knowledge check

1. A visual must show future estimated fuel costs, not a fixed target. Which feature?
2. A manager wants to drill into revenue by tractor then route in different orders. Which AI visual?
3. What distinguishes group from bin?
4. Which tool separates query and render duration?
5. What is the difference between model measure and visual calculation?
6. What refresh feature polls a supported DirectQuery report page?
7. Which report type is best for a fixed-layout 30-page manifest?
8. Why does hiding a LoadID column not reduce Import model size?
9. What should an analyst do before trusting a Copilot summary?
10. What are two accessibility controls?

<details><summary>Answers</summary>

1. Forecast on a supported time-series visual, with adequate history.
2. Decomposition tree.
3. A group combines categories; a bin creates intervals.
4. Performance Analyzer.
5. A model measure is reusable across visuals; visual calculation is scoped to a visual's layout/data.
6. Automatic page refresh.
7. Paginated report.
8. The data remain in memory; remove unneeded columns during preparation.
9. Verify claims, numbers, filters, model definitions, and permissions.
10. Any two: alt text, keyboard/tab order, contrast, clear labels, non-color cues.

</details>

## Completion checklist

- [ ] I can choose appropriate analysis features and explain their limits.
- [ ] I can apply grouping, binning, a reference line and investigate anomalies.
- [ ] I can distinguish Copilot narratives, AI visuals, visual calculations and model measures.
- [ ] I understand report accessibility, page refresh, paginated output and personalization.
- [ ] I diagnosed a visual using Performance Analyzer and DAX Query View.

## Official references

- [Visual calculations](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-visual-calculations-overview)
- [Analytics pane](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-analytics-pane)
- [Copilot report authoring](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-create-reports)
- [Copilot with reports and semantic models](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-reports-overview)
- [Automatic page refresh](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-automatic-page-refresh)
- [Performance Analyzer](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-performance-analyzer)

[Next: Chapter 8](08-power-bi-service-and-security.md)
