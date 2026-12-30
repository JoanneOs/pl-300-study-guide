# pl-300-study-guide
Practical study notes, examples, and exam prep for the Microsoft Power BI Data Analyst (PL-300) exam.


# Microsoft Power BI Data Analyst (PL-300) Study Guide

Practical study notes for the **Microsoft PL-300** certification exam.

This guide isn't about memorizing menus. The PL-300 tests whether you can look at a business problem and pick the right Power BI tool, data model, or sharing method to solve it. Each chapter focuses on real-world scenarios, common exam traps, and practice questions with explanations.

---

## Exam Domains

The PL-300 covers four core areas:

| Domain | Weight |
| :--- | :---: |
| Prepare the data | 25–30% |
| Model the data | 25–30% |
| Visualize and analyze the data | 25–30% |
| Manage and secure Power BI | 15–20% |

*Aligned to the [official PL-300 skills measured as of April 20, 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300), checked December 30, 2026. Always confirm the current objectives before booking your exam.*

---

## Who This Is For

- Beginners studying for the PL-300 exam
- Data and Excel analysts moving into Power BI
- Anyone who wants a straightforward reference without fluff

Basic familiarity with Excel tables and how databases store rows/columns helps, but you don't need prior programming experience.

---

## How to Study With This Repo

1. **Read the chapter** — Focus on *when* and *why* to use each feature.
2. **Watch the exam traps** — Microsoft loves scenarios where several options may seem possible; choose the one that best meets the requirements.
3. **Do the mini-labs and quiz** — Answer every question before expanding the answer key.
4. **Use the cheat sheets** — Great for quick reviews the week before exam day.

---

## Chapters

| Chapter | Study status |
| :--- | :--- |
| [1 — Power BI Fundamentals, Architecture, and Tenants](chapters/01-power-bi-fundamentals.md) | Available |
| [2 — Connecting to Data Sources and Power Query](chapters/02-data-sources-and-power-query.md) | Available |
| [3 — Data Cleaning, Transformation, and Query Optimization](chapters/03-data-cleaning-and-transformation.md) | Available |
| [4 — Data Modeling, Relationships, and Star Schema](chapters/04-data-modeling-and-relationships.md) | Available |
| 5 — DAX Fundamentals and Evaluation Context | Planned |
| [6 — Visualizations, Reports, and Interactivity](chapters/06-visualizations-and-report-design.md) | Available: report authoring and design; advanced topics to follow |
| 7 — Analytics, Optimization, and Publishing | Planned |
| 8 — Power BI Service, Security, and Administration | Planned |

### Practice datasets

- [TriWay raw load CSV](data/triway-relay-loads-raw.csv) — six deliberately messy fictional records matching Chapter 3. Download the raw file, import it as Text/CSV, and name the query Loads_Raw. Keep BasePay as Text until you reach the error-handling step.

### Practice & exam preparation

- [35 scenario-based practice questions](chapters/pl-300-practice-questions.md) — TriWay Transportation training case study, with a collapsible answer key and explanations across all four domains.
- Final review, additional scenario questions, and the technical vocabulary dictionary are planned.

**Running project:** The first two chapters introduce Trailside Bikes. From Chapter 3 onward, use TriWay Transportation's fictional load records to practice cleaning, modeling, DAX, report design, and secure sharing. These training data and scenarios are invented and do not represent actual settlements or official Amazon Relay data.

---

## Certification coverage checklist

Use this as a roadmap, not as a claim of exam readiness. **Covered** means the guide explains a topic and includes a relevant example or exercise; **Partial** means a brief explanation or question exists but needs a fuller lesson; **Gap** means write and practice the topic next. All four domains are high priority; Microsoft publishes domain weights, not question-level probabilities.

| Domain and topic | Current coverage | Next action |
| :--- | :--- | :--- |
| Prepare: Sources, credentials, privacy, Import/DirectQuery/Direct Lake, parameters | Covered — Ch. 1–2 | Repeat connection and parameter practice |
| Prepare: Profiling, nulls, errors, types, cleaning, custom columns | Covered — Ch. 2–3 | Complete the error-isolation lab |
| Prepare: Grouping, reshaping, merge/append, references, load settings | Covered — Ch. 2–3 | Verify each transformation independently |
| Prepare: Semi-structured sources, fact/dimension creation and keys | Partial — Ch. 1–4 | Practice key validation; add a JSON expansion lab |
| Model: Properties, cardinality, direction, date table, role-playing dimensions | Covered — Ch. 4 | Reproduce the two-fact star schema and date-role lab |
| Model: Aggregation, CALCULATE, context, statistical functions, time intelligence | Partial — Ch. 1, 4 and practice | Build Ch. 5 with DAX exercises |
| Model: Semi-additive measures, quick measures, calculated tables/columns, calculation groups | Partial — Ch. 1, 4 and practice | Add worked examples and limitations |
| Model: Reduce model size/grain; diagnose slow measures, visuals and relationships | Partial — Ch. 3 and practice | Add Performance Analyzer and DAX query lab |
| Visualize: Visual choice, formatting, theme, data and conditional formatting, filters | Covered — Ch. 6 | Reproduce the report design lab |
| Visualize: Bookmarks, tooltips, interactions, navigation, sorting, sync, layers and drillthrough | Covered/partial — Ch. 6 | Build dedicated navigation and interaction practice |
| Visualize: Layout, accessibility, mobile, export, personalization, paginated reports | Partial — Ch. 6 | Add configuration walkthroughs |
| Visualize: Visual calculations, Copilot authoring/narratives/model summaries, automatic page refresh | Gap | Add version-aware exercises and requirements |
| Visualize: Analyze changes, AI visuals, bins, groups, clusters, reference lines, error bars, forecasting and anomalies | Partial — practice | Develop Ch. 7 analytics scenarios |
| Manage: Workspaces, apps, publish/update, dashboards, distribution, endorsement, subscriptions/alerts | Partial — Ch. 1 and practice | Build Ch. 8 service walkthrough |
| Manage: Gateway selection and scheduled model refresh | Partial — Ch. 1–3 | Add Service configuration exercise |
| Manage: Roles, item access, model permissions, RLS roles/membership, sensitivity labels | Partial — Ch. 1 and practice | Develop publishing and security lab |

### My readiness check

- [ ] I have completed each domain's hands-on exercises.
- [ ] I can explain storage choice, relationships, filter context, visualization design, and security without notes.
- [ ] I have revisited every item marked Partial or Gap as the lessons are added.
- [ ] I can explain why each incorrect practice answer is wrong.
- [ ] I have attempted the latest official practice assessment and reviewed my weak areas.

Microsoft provides an updated [official exam study guide and practice assessment links](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300). Use the current assessment experience; the questions here are original educational exercises, not leaked or actual exam questions.

---

## Quick Reminders Before You Start

- **Prepare and clean source data in Power Query**; use DAX for model calculations.
- **Import** copies data into the model and needs refresh to reflect new source data; **DirectQuery** queries the underlying source when needed (not guaranteed real time).
- **Workspaces** are for teams building content; **Apps** are for sharing finished reports with viewers.
- **Hiding a page or visual is not security** — use **Row-Level Security (RLS)** instead.
