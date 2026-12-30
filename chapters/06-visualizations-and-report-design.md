# Chapter 6 — Visualizations, Reports, and Interactivity

**PL-300 | Microsoft Power BI Data Analyst Associate**

A report should answer a business question quickly. At TriWay Transportation, dispatch needs to know which tractors generate revenue, how efficiently they operate, and where to investigate unusual results. The visuals should make those answers easy to find.

**Exam domain:** Visualize and analyze the data (25–30%). **Priority: High** for choosing, configuring, formatting, and filtering visuals. This chapter begins with report authoring; additional advanced reporting topics will be expanded during study.

## Learning objectives

- Choose a visual based on the question, not its appearance.
- Format visuals and apply consistent reporting styles.
- Control aggregation, sorting, filtering, and interactions.
- Build a functional fleet report using the Chapter 3 data.
- Distinguish tooltips, drill down, drillthrough, bookmarks, and slicers.

## 6.1 Start with the business question

| Question | Visual | Why |
| :--- | :--- | :--- |
| How much revenue did we generate? | Card | One key number |
| Which tractor earned the most? | Bar chart | Compare categories and rank them |
| How did mileage change over time? | Line chart | See a trend along time |
| How does loaded mileage compare with deadhead mileage? | Stacked column chart | Compare totals and components |
| Which individual loads need review? | Table | Inspect precise records |
| Revenue by tractor and lane, with totals? | Matrix | Group and summarize across row and column categories |
| Is there an association between distance and pay? | Scatter chart | Compare two numerical variables |

A bar chart is often easier to read than a pie chart when categories are numerous or very similar in size. Correlation does not prove that one variable caused another.

## 6.2 Build a visual in Desktop

1. Open Report view.
2. Select a suitable visual (or use Insert / the visual gallery if on-object interaction is enabled).
3. Add a category or date and the measure being analyzed.
4. Check the aggregation and the field placement. For instance, summing TractorID is meaningless; place it in the category well.
5. Select the visual and open its Format pane.

Power BI interfaces vary with the installed version and enabled features. On-object interaction lets you build or adjust visual elements directly on the canvas; the traditional interface uses the Visualizations/Build and Format panes. The task is the same: choose a visual, place fields, and format it.

## 6.3 Make values readable

| Setting | TriWay example |
| :--- | :--- |
| Title | Revenue by tractor rather than Sum of TotalPay by TractorID |
| Display units | None for a small dashboard; Thousands when appropriate |
| Decimal places | Two decimals for rate per mile; whole numbers for mileage |
| Data labels | Show them when they make the comparison easier |
| Axis/title | Make units and meaning clear; currency versus miles |
| Padding and font size | Leave enough room for labels and readable text |
| Colors | Neutral blue/teal for normal values; use a distinct accent for attention |

**Remember:** Visual formatting changes the presentation, not the actual data. Setting a display unit to Thousands does not divide your source values or create a DAX calculation. Set reusable numeric formats at the measure/model level; change a visual's display settings only where necessary.

### Theme vs. conditional formatting

- **Theme:** Applies a consistent design across a report (colors, fonts, and visual defaults).
- **Conditional formatting:** Changes an element's color, icons, or other supported property based on values or rules.

Example: use a theme for the fleet report; use conditional formatting on RPM to identify loads below a training threshold of $2.75. In a supported table/matrix, apply background or font color through the cell elements/conditional formatting controls. For charts, supported properties may expose an fx button. Check which formatting options a visual actually supports.

Avoid color alone as the only signal: add a label or icon and sufficient contrast.

## 6.4 Summarization and sort order

Numeric fields can be summarized as sum, average, minimum, maximum, or count depending on the field. Always check what the value represents.

- Sum of pay = total revenue.
- Count of rows = number of records, provided each row represents one load.
- Distinct count of LoadID = number of different loads; it may differ from row count when duplicates exist.
- Fleet RPM = total pay divided by total miles, not the simple average of load-level RPM.

Sort Revenue by Tractor descending from the visual's More options menu to rank tractors. Do not reorder the source file just to change how a chart is displayed.

## 6.5 Filters, slicers, and interactions

| Feature | Main purpose |
| :--- | :--- |
| Visual-level filter | Only affects one visual |
| Page-level filter | Affects applicable visuals on one report page |
| Report-level filter | Affects applicable visuals on all report pages |
| Slicer | Visible interactive filter for a report reader |
| Sync slicers | Share a slicer's selection across chosen pages |

Select a slicer or chart and use **Format → Edit interactions** in Desktop to control how other visuals react (filter, highlight where supported, or none).

**Example:** A tractor slicer should filter the revenue and mile cards, but a fleet-wide benchmark might need to stay unchanged. Set the specific interaction to None only when that is the intended design. Test all combinations.

A slicer is not security. Use row-level security to restrict the data that a user is authorized to see.

## 6.6 Navigation: choose the right tool

| Requirement | Feature |
| :--- | :--- |
| Show a small amount of information when hovering | Tooltip / report page tooltip |
| Move from year to month within a chart | Drill down through a hierarchy |
| Open load-level details for a selected tractor | Drillthrough page with TractorID in its drillthrough filters |
| Restore saved slicers and report display | Bookmark with relevant Data/Display options |
| Move directly to an overview page | Page navigation button |
| Arrange, hide, or group overlapping objects | Selection pane |

**Exam trap:** Drillthrough opens a detail page and passes the selected context. Drill down changes the displayed level within a hierarchy. Hiding an object with a bookmark or the Selection pane is not access control.

## 6.7 Hands-on lab — Fleet revenue report

**Use Chapter 3's Loads_Clean table** or enter these three validated fictional loads in Desktop. They are not actual company settlements or official Amazon Relay data.

| LoadID | TractorID | Lane | TotalMiles | TotalPay |
| :--- | :--- | :--- | ---: | ---: |
| VR-101 | TR-01 | SAT2 → DFW6 | 280 | 715 |
| VR-102 | TR-02 | DFW6 → IAH3 | 245 | 715 |
| VR-103 | TR-01 | SAT2 → AUS1 | 90 | 300 |

Set TotalMiles to Whole Number and TotalPay to Fixed Decimal Number. Create these explicit measures in the model:

~~~dax
Total Revenue = SUM(Loads_Clean[TotalPay])
Total Miles = SUM(Loads_Clean[TotalMiles])
Fleet RPM = DIVIDE([Total Revenue], [Total Miles])
Load Count = DISTINCTCOUNT(Loads_Clean[LoadID])
~~~

1. Create four cards for the measures. Format revenue as currency, RPM as currency with two decimals, and miles/count as whole numbers.
2. Create a clustered bar chart with TractorID as the category and Total Revenue as the value. Sort descending.
3. Create a table with LoadID, TractorID, Lane, TotalMiles, and TotalPay. Add a measure for RPM if appropriate; a load-level row in this table makes the measure evaluate for that load.
4. Add a TractorID slicer. Test both tractors, then clear the selection.
5. Add a second page named Load Details. Put TractorID into its drillthrough filters and add a load-level table. Test drillthrough from the bar chart.
6. Apply a simple report theme. Change titles, labels, and colors. Add a clear bookmark/button to restore the default filter state.

### Expected results

| Scope | Revenue | Miles | RPM | Loads |
| :--- | ---: | ---: | ---: | ---: |
| All | $1,730 | 615 | $2.81 | 3 |
| TR-01 | $1,015 | 370 | $2.74 | 2 |
| TR-02 | $715 | 245 | $2.92 | 1 |

**Challenge:** On the detail table, mark RPM below $2.75 using conditional formatting. Verify that changing the display style does not change any totals. For the real business, define thresholds with stakeholders; revenue is not profit.

## 6.8 Before sharing the report

- Give each page a descriptive title and a clear reading order.
- Use accessible contrast, alt text for meaningful visuals, and sensible tab order. Test keyboard navigation.
- Review the mobile layout if readers use phones.
- Consider whether readers need visual personalization or data export; choose settings appropriate to the audience and data policy.
- A paginated report is suited to fixed, print-ready multi-page output. Interactive reports are better for exploration.
- Some advanced capabilities depend on the model, permissions, tenant settings, and licensing. Copilot report authoring and narrative visuals, visual calculations, automatic page refresh and advanced analytics will receive dedicated examples in subsequent updates.

## 6.9 Knowledge check

1. Dispatch wants to compare revenue by tractor. Which visual makes category comparisons easiest?
   - A. Card B. Bar chart C. Text box D. Gauge
2. A chart displays $1.73K, but data still contains 1,730. Which setting likely explains this?
   - A. Display units B. RLS C. Merge D. Query folding
3. You want one visible filter to affect only chosen charts. What should you configure?
   - A. Data type B. Edit interactions C. Workspace capacity D. Refresh frequency
4. A reader wants to open a load-detail page for the tractor selected in a chart. Which feature should you use?
   - A. Drill down B. Theme C. Drillthrough D. Conditional formatting
5. Which formula gives reliable fleet RPM across loads of different lengths?
   - A. Average of load RPM B. Total revenue divided by total miles C. Sum of load RPM D. Count of tractors
6. You need a button that restores a page's saved filters. What is appropriate?
   - A. A bookmark with Data enabled B. A source refresh C. A calculated column D. A gateway

<details>
<summary>Answers and explanations</summary>

| Q | Answer | Why |
| :---: | :---: | :--- |
| 1 | B | Bar lengths make comparisons and rankings easy to scan. |
| 2 | A | Display units abbreviate how numbers appear without changing values. |
| 3 | B | Interactions set which visuals respond to a selection. |
| 4 | C | Drillthrough navigates to details while carrying the selected filter context. |
| 5 | B | Dividing aggregate pay by aggregate miles weights each load properly. |
| 6 | A | A bookmark can capture report data/filter state and be assigned to a button. |

</details>

## 6.10 Chapter checklist

- [ ] I can choose a visual based on a business question.
- [ ] I can build and format a report without changing source values.
- [ ] I can explain theme vs. conditional formatting.
- [ ] I can distinguish slicers and filter levels, and edit interactions.
- [ ] I can explain drill down, drillthrough, tooltips, and bookmarks.
- [ ] I built the TriWay report and verified the expected results.
- [ ] I can explain why hiding a visual does not secure data.

**Teach it in 45 seconds:** Explain the difference between visual formatting, model formatting, and conditional formatting to a learner using the fleet RPM example.

## Official references

- [PL-300 exam study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Power BI report overview](https://learn.microsoft.com/en-us/power-bi/create-reports/power-bi-reports-overview)
- [On-object interaction](https://learn.microsoft.com/en-us/power-bi/create-reports/power-bi-on-object-interaction)
- [Visual interactions](https://learn.microsoft.com/en-us/power-bi/create-reports/service-reports-visual-interactions)
- [Chapter 3 — Data cleaning](03-data-cleaning-and-transformation.md)

*Independent educational material. The practice questions and dataset are original, fictional examples, not official exam items.*
