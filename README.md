# Microsoft Power BI Data Analyst (PL-300) Study Guide

Practical study notes, examples, and exam prep for the Microsoft Power BI Data Analyst certification.

This guide isn't about memorizing menus. The PL-300 tests whether you can look at a business problem and pick the right Power BI tool, data model, or sharing method to solve it. Each chapter focuses on real-world scenarios, common exam traps, and practice questions with explanations.

## Exam domains

| Domain | Weight | Study chapters |
| --- | --- | --- |
| Prepare the data | 25–30% | 1–3 |
| Model the data | 25–30% | 4–5, 7 |
| Visualize and analyze the data | 25–30% | 6–7 |
| Manage and secure Power BI | 15–20% | 8 |

Aligned to the [official PL-300 skills measured as of April 20, 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300), checked December 30, 2026. Always confirm the current objectives before booking your exam.

## Who this is for

- Beginners studying for the PL-300 exam.
- Data and Excel analysts moving into Power BI.
- Learners and instructors who want a straightforward reference without fluff.

Basic familiarity with Excel tables and how databases store rows and columns helps, but you don't need prior programming experience.

## How to study

1. **Read:** Focus on when and why to use each feature.
2. **Practice:** Reproduce the mini-lab in Power BI Desktop.
3. **Recall:** Answer the knowledge checks before opening the explanations.
4. **Teach:** Explain one idea in 45 seconds, giving a business example.
5. **Review:** Use the exam checklist to identify gaps and repeat weak topics.

## Chapters

| Chapter | Main focus |
| --- | --- |
| [01 — Power BI Fundamentals, Architecture, and Tenants](chapters/01-power-bi-fundamentals.md) | Workflow, building blocks, licenses and components |
| [02 — Connecting to Data Sources and Power Query](chapters/02-data-sources-and-power-query.md) | Connectors, storage choices, credentials, and query folding |
| [03 — Data Cleaning, Transformation, and Query Optimization](chapters/03-data-cleaning-and-transformation.md) | Prepare real-world-style transportation records |
| [03 Companion — Data Preparation Labs](chapters/03b-data-preparation-labs.md) | JSON, folder imports, errors, keys and staging |
| [04 — Data Modeling, Relationships, and Star Schema](chapters/04-data-modeling-and-relationships.md) | Shared dimensions, date tables, cardinality, role-playing dates |
| [05 — DAX and Evaluation Context](chapters/05-dax-and-evaluation-context.md) | Measures, CALCULATE, context, time intelligence and calculation groups |
| [06 — Visualizations, Reports, and Interactivity](chapters/06-visualizations-and-report-design.md) | Design, formatting, navigation and interactions |
| [07 — Analytics, Performance, and Advanced Reports](chapters/07-analytics-performance-and-advanced-reports.md) | Trends, AI visuals, Copilot, visual calculations and optimization |
| [08 — Power BI Service and Security](chapters/08-power-bi-service-and-security.md) | Publishing, refresh, gateways, workspaces, sharing and RLS |

## Practice datasets

- [TriWay raw load CSV](data/triway-relay-loads-raw.csv) — six deliberately messy fictional records matching Chapter 3. Import as Text/CSV, name the query Loads_Raw, and keep BasePay as Text until the error-handling step.
- [Controlled model files](data/README.md) — reusable loads, expenses and tractor dimension CSVs for Chapters 4–8, with expected totals.
- [TriWay capstone](chapters/final-review-and-capstone.md) — build an operations report from data preparation through secure distribution.

**Running project:** The first two chapters introduce Trailside Bikes. From Chapter 3 onward, use TriWay Transportation's fictional load records to practice cleaning, modeling, DAX, report design, and secure sharing. These training data and scenarios are invented and do not represent actual settlements or official Amazon Relay data.

## Practice and exam preparation

| Resource | How to use it |
| --- | --- |
| [Certification coverage checklist](chapters/exam-coverage.md) | Confirm every official skill area and track your personal mastery |
| [35 scenario-based practice questions](chapters/pl-300-practice-questions.md) | Test your understanding across the four domains |
| [Final review and capstone](chapters/final-review-and-capstone.md) | 28 additional original scenarios, answer explanations, and project acceptance criteria |
| [Technical vocabulary — English and Arabic](chapters/technical-vocabulary.md) | Use the alphabetized dictionary during study or teaching |
| [Official Microsoft practice assessment](https://learn.microsoft.com/en-us/credentials/certifications/power-bi-data-analyst-associate/) | Use the current official assessment and investigate weak areas |

The questions are original educational exercises, not leaked or actual exam questions. Completing the guide is not a guarantee of passing. Some Service and Copilot exercises require an eligible license, capacity, or administrator configuration.

## My readiness check

- [ ] I have completed each domain's hands-on exercises.
- [ ] I can explain storage choice, relationships, filter context, visualization design, and security without notes.
- [ ] I have revisited each unchecked skill in the coverage checklist.
- [ ] I can explain why incorrect practice answers are wrong.
- [ ] I have attempted the latest official practice assessment and reviewed my weak areas.

## Quick reminders

- **Power Query** prepares and cleans data; **DAX** creates calculations.
- **Import** copies data into the model and needs refresh; **DirectQuery** queries the underlying source when needed, not necessarily in real time.
- **Workspaces** support content collaboration; **apps** distribute curated content.
- **A measure** responds to filter context; an Import calculated column is stored in the model.
- **Hiding a page or visual is not security.** Use appropriate permissions and row-level security (RLS).

## Official references

- [PL-300 certification](https://learn.microsoft.com/en-us/credentials/certifications/power-bi-data-analyst-associate/)
- [Power BI documentation](https://learn.microsoft.com/en-us/power-bi/)
- [Power Query documentation](https://learn.microsoft.com/en-us/power-query/)
- [DAX reference](https://learn.microsoft.com/en-us/dax/)

Learn once. Practice thoroughly. Document clearly. Teach confidently.
