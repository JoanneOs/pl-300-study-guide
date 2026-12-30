# Chapter 3 Companion — Data Preparation Practice

[Back to Chapter 3](03-data-cleaning-and-transformation.md) · [Next: Chapter 4](04-data-modeling-and-relationships.md)

**Exam domain:** Prepare the data. **Priority:** High.

Use synthetic TriWay Transportation data throughout. These exercises are independent practice, not exports of actual Amazon Relay records.

## 1. Prepare a folder of monthly files

Create two CSV files with the same columns: LoadID, TractorID, PickupDate, Miles, Revenue. Put the January file and February file in one folder. Include one duplicate LoadID across the two files to demonstrate a data-quality issue.

1. In Power BI Desktop, choose **Get data → Folder**.
2. Select the folder and choose **Combine & Transform Data**.
3. Verify the sample file and the transformations applied to all files.
4. Keep the source filename to help trace each record.
5. Set data types, trim identifiers, check errors, and inspect duplicates before removing anything.

Remember: a genuine repeated trip identifier may represent multiple stop records. Decide the grain before deduplicating. Never delete repeated records solely because the trip ID appears more than once.

## 2. Flatten a JSON response

Open **Transform data → New source → Blank query → Advanced Editor**. Paste the following original training example.

```powerquery
let
    Source = Json.Document(Text.ToBinary(
        "[{""LoadID"":""L001"",""Route"":{""Origin"":""SAT"",""Destination"":""AUS""},""Miles"":90},{""LoadID"":""L002"",""Route"":{""Origin"":""SAT"",""Destination"":""DFW""},""Miles"":280}]"
    )),
    ToTable = Table.FromRecords(Source),
    ExpandRoute = Table.ExpandRecordColumn(
        ToTable, "Route", {"Origin", "Destination"}, {"Origin", "Destination"}
    ),
    Types = Table.TransformColumnTypes(
        ExpandRoute, {{"LoadID", type text}, {"Origin", type text},
        {"Destination", type text}, {"Miles", Int64.Type}}
    )
in
    Types
```

Expected result:

| LoadID | Origin | Destination | Miles |
| --- | --- | --- | ---: |
| L001 | SAT | AUS | 90 |
| L002 | SAT | DFW | 280 |

A record represents named fields; a list represents multiple items. Expand records into columns, and expand lists into rows when the chosen grain requires it.

## 3. Find errors rather than hiding them

Create an Enter Data table with Miles as text: 120, 200, unknown, blank.

- Change Miles to Whole Number.
- Use **Keep Errors** on a diagnostic reference query to investigate invalid values.
- Agree on business rules before using **Replace Errors**, nulls, or excluding rows.
- Turn on column quality, distribution, and profile. Switch profiling to the whole dataset rather than the default first 1,000 rows when appropriate.
- Check source locale when parsing dates or decimals: 01/02/2026 can mean different dates.

Do not turn unknown mileage into zero just to make an error disappear. A missing value is not a confirmed zero.

## 4. Create reusable dimension tables

From a clean Loads query, choose **Reference**, keep TractorID, remove blanks, trim and deduplicate. Name it DimTractor. Use a separate referenced query for FactLoads. Check that DimTractor has one row per unique TractorID, and that every fact key has a matching dimension key.

Disable load for intermediate staging queries that should not become model tables. A reference query uses the source query definition; a duplicate copies the current steps.

## 5. Decide where transformations belong

| Situation | Best starting choice |
| --- | --- |
| Remove extra spaces from every incoming tractor identifier | Power Query |
| Join an SQL source efficiently | Keep supported operations foldable where practical |
| Stack January and February records | Append |
| Add tractor category from an authoritative master file | Merge |
| Analyze changing revenue by a selected month | DAX measure |
| Switch a file location between training and production | Parameter |

Inspect View Native Query when available; being unavailable is not proof that no step folds. Use query folding indicators or query plan where supported. Avoid assuming all connectors fold.

## Knowledge check

1. A JSON column contains nested route records. How do you expose origin and destination?
2. A lookup returns several matches for one load and revenue doubles. What do you investigate?
3. When should a staging query have Enable load turned off?
4. Why should two dates stored as text be converted with the correct locale?
5. A source column is renamed and a later step fails. Where do you troubleshoot?

<details>
<summary>Answers</summary>

1. Expand the record column and select the required fields.
2. Validate the lookup key's uniqueness and intended grain before merging; investigate legitimate multiple matches.
3. When it supports other queries but is not itself needed in the semantic model.
4. Ambiguous formats can be interpreted incorrectly; explicit locale prevents silent misclassification.
5. Inspect Applied Steps to identify the first failing step, then update it to handle the new source structure.

</details>

[Power Query documentation](https://learn.microsoft.com/en-us/power-query/) · [PL-300 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
