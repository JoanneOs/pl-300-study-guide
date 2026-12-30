# PL-300 Certification Coverage Checklist

Source: [Microsoft's official PL-300 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300), English skills effective April 20, 2026 (checked December 30, 2026). Recheck the official source before booking your exam.

Each checkbox is a **personal mastery check**, not a claim that you passed an assessment. The priority labels are study recommendations; Microsoft publishes domain weights, not per-topic question counts.

## Prepare the data — 25–30% (High)

- [ ] Connect to files, databases, services, and a shared semantic model. [Ch 1](01-power-bi-fundamentals.md), [Ch 2](02-data-sources-and-power-query.md)
- [ ] Choose Import, DirectQuery, or Direct Lake according to requirements; understand Dual in composite models. [Ch 2](02-data-sources-and-power-query.md)
- [ ] Change connection credentials, privacy settings, and parameter values. [Ch 2](02-data-sources-and-power-query.md)
- [ ] Interpret quality, distributions, profiles, statistics, and column properties; use full-data profiling when appropriate. [Ch 2](02-data-sources-and-power-query.md), [Ch 3 lab](03b-data-preparation-labs.md)
- [ ] Correct inconsistencies, nulls, unexpected values, and import failures without damaging valid records. [Ch 3](03-data-cleaning-and-transformation.md), [Ch 3 lab](03b-data-preparation-labs.md)
- [ ] Assign data types and locale; add, split, and transform columns. [Ch 3](03-data-cleaning-and-transformation.md)
- [ ] Summarize rows and reshape tables using grouping, pivoting, unpivoting and transposition. [Ch 3](03-data-cleaning-and-transformation.md)
- [ ] Flatten nested JSON/record/list values into a suitable table. [Ch 3 lab](03b-data-preparation-labs.md)
- [ ] Design dimension and fact queries, including reliable keys and load settings. [Ch 3 lab](03b-data-preparation-labs.md), [Ch 4](04-data-modeling-and-relationships.md)
- [ ] Explain the difference between reference and duplicate; merge and append responsibly. [Ch 2](02-data-sources-and-power-query.md), [Ch 3 lab](03b-data-preparation-labs.md)

## Model the data — 25–30% (High)

- [ ] Set model table/column attributes, formats and appropriate summarization. [Ch 4](04-data-modeling-and-relationships.md)
- [ ] Build a star schema, configure cardinality and filter direction, and implement role-playing dimensions. [Ch 4](04-data-modeling-and-relationships.md)
- [ ] Create a shared date dimension; decide when calculated columns or tables are appropriate. [Ch 4](04-data-modeling-and-relationships.md), [Ch 5](05-dax-and-evaluation-context.md)
- [ ] Write aggregation measures, CALCULATE expressions, statistical calculations, iterators and time intelligence. [Ch 5](05-dax-and-evaluation-context.md)
- [ ] Create semi-additive calculations and quick measures; understand how calculation groups apply patterns to measures. [Ch 5](05-dax-and-evaluation-context.md)
- [ ] Reduce unneeded rows/columns and detail, identify slow DAX, visuals and relationships through diagnostic tools including DAX query view. [Ch 7](07-analytics-performance-and-advanced-reports.md)

## Visualize and analyze the data — 25–30% (High)

- [ ] Match visuals to business questions; configure appearance, theme, conditional formatting and filters. [Ch 6](06-visualizations-and-report-design.md)
- [ ] Configure report pages and choose paginated output when fixed-layout printing is needed. [Ch 6](06-visualizations-and-report-design.md), [Ch 7](07-analytics-performance-and-advanced-reports.md)
- [ ] Use Copilot for narrative, page generation, suggestions and model summaries when eligible; validate outputs. [Ch 7](07-analytics-performance-and-advanced-reports.md) (Medium study priority; license/capacity-dependent)
- [ ] Create a visual calculation and compare it with a model measure. [Ch 7](07-analytics-performance-and-advanced-reports.md)
- [ ] Build bookmarks, custom tooltips, report navigation, sorting, synchronized slicers and visual interactions. [Ch 6](06-visualizations-and-report-design.md), [Ch 7](07-analytics-performance-and-advanced-reports.md)
- [ ] Manage groups and visual layers, drillthrough pages, filters and navigation buttons. [Ch 6](06-visualizations-and-report-design.md), [Ch 7](07-analytics-performance-and-advanced-reports.md)
- [ ] Configure exports, mobile layout, personalized visuals and accessibility. [Ch 7](07-analytics-performance-and-advanced-reports.md)
- [ ] Know when automatic page refresh is suitable and what affects it. [Ch 7](07-analytics-performance-and-advanced-reports.md)
- [ ] Explore differences and patterns with Analyze, groups, bins, clusters and AI visuals. [Ch 7](07-analytics-performance-and-advanced-reports.md)
- [ ] Interpret reference lines, error bars, forecasts, anomalies and outliers. [Ch 7](07-analytics-performance-and-advanced-reports.md)

## Manage and secure Power BI — 15–20% (High)

- [ ] Create/configure workspaces, publish/update items, and configure a distributed app. [Ch 8](08-power-bi-service-and-security.md)
- [ ] Build dashboards and differentiate sharing, apps and workspace access. [Ch 8](08-power-bi-service-and-security.md)
- [ ] Configure subscriptions/alerts and understand promotion versus certification. [Ch 8](08-power-bi-service-and-security.md)
- [ ] Determine gateway needs and configure semantic model refresh. [Ch 8](08-power-bi-service-and-security.md)
- [ ] Assign workspace roles, item-level access and model permissions. [Ch 8](08-power-bi-service-and-security.md)
- [ ] Define RLS roles, apply membership, and test the actual consumer experience; apply sensitivity labels where configured. [Ch 8](08-power-bi-service-and-security.md)

## Practice priorities

- **High:** Core preparation, modeling, DAX, report design, security and distribution workflows. Build these yourself.
- **Medium:** Advanced analytics and newer features, including Copilot; practice where licensing allows and understand constraints even without access.
- **Low:** Background concepts such as historical product naming.
- **Legacy:** Older terminology (dataset, Get & Transform) is useful when reading existing material, but learn current terminology and experience first.

Finish with the [capstone and scenario assessment](final-review-and-capstone.md) and [existing practice questions](pl-300-practice-questions.md). Microsoft may assess related skills beyond this checklist.

[Back to README](../README.md)
