# TriWay training data

All records in this folder are fictional, created for learning. They do not contain real settlements or customer information.

| File | Use |
| --- | --- |
| [triway-relay-loads-raw.csv](triway-relay-loads-raw.csv) | Chapter 3 messy-data exercise (name query Loads_Raw) |
| [triway-fact-loads.csv](triway-fact-loads.csv) | Chapter 4–8 controlled model (rename query FactLoads) |
| [triway-fact-expenses.csv](triway-fact-expenses.csv) | Chapter 4–8 controlled model (rename query FactExpenses) |
| [triway-dim-tractor.csv](triway-dim-tractor.csv) | Chapter 4–8 shared dimension (rename query DimTractor) |

Download using GitHub's raw download option. Import via **Home → Get data → Text/CSV**. Review data types in Power Query: identifiers are Text, dates are Date, miles are Whole Number and currency is Fixed Decimal Number. Create DimDate as described in [Chapter 4](../chapters/04-data-modeling-and-relationships.md).

Do not append the messy and controlled datasets. They are distinct exercises. Controlled totals: revenue $1,730; 615 miles; expenses $360; contribution $1,370. See the [capstone](../chapters/final-review-and-capstone.md).
