# Cyclistic Bike-Share Analysis — 2024

A SQL-based exploratory case study comparing how annual members and casual riders use Cyclistic's bike-share service. The analysis focuses on ride volume, duration, time patterns, bike type and station usage.

> **Scope note:** This repository contains SQL scripts, not the source trip-data files. The scripts assume the 12 monthly 2024 Divvy trip-data tables have already been loaded into Google BigQuery. Query outputs and business conclusions should be generated and checked against that data before being presented as findings.

## Business question

How do annual members and casual riders use Cyclistic differently, and which observed usage patterns could inform hypotheses for converting casual riders into annual members?

The analysis is descriptive. It can identify differences in observed ride behaviour, but it cannot establish a rider's motivation or prove that a particular marketing intervention will increase membership.

## Tools and SQL dialect

- Google BigQuery
- BigQuery Standard SQL
- Window functions, common table expressions, aggregation, date/time extraction and safe division

## Repository contents

| File | Purpose |
|---|---|
| `Data Merging` | Combines the 12 monthly 2024 source tables using `UNION ALL` and adds a source-month field |
| `Data Cleaning` | Profiles missing values, invalid durations and possible duplicate ride signatures; creates a non-destructive analysis view |
| `Data Exploration` | Checks dataset coverage and explores rider type, bike type, monthly, weekday, hourly and station patterns |
| `Data Analysis` | Contains comparison queries for members and casual riders |

## Expected BigQuery setup

1. Create or select a BigQuery project.
2. Load the 12 monthly 2024 Divvy trip-data files into a dataset named `2024_divvy_trip_data`.
3. Use the source table names referenced in `Data Merging` (for example, `202401-divvy-tripdata` through `202412-divvy-tripdata`).
4. Confirm that the monthly tables have compatible schemas and timestamp types.
5. Run the scripts in the order below.

## Recommended execution order

1. **Data Merging** — creates `cyclistic_data_raw`.
2. **Data Cleaning** — reviews quality and creates `cyclistic_data_clean`.
3. **Data Exploration** — checks the resulting dataset and examines broad usage patterns.
4. **Data Analysis** — compares usage between rider types.

The cleaning workflow deliberately avoids deleting rows from the raw table. Potential duplicates are surfaced for review rather than automatically removed: two rides with identical trip attributes but different ride IDs are not necessarily accidental duplicates. The analysis view excludes records with missing core identifiers/timestamps/rider type and non-positive or negative durations. Missing station fields are retained for analyses that do not require station names.

## Analysis questions

- What share of recorded rides is made by members versus casual riders?
- How do ride duration and ride volume differ by rider type?
- Do weekday, weekend, hourly or monthly patterns differ?
- Does bike-type preference vary by rider type?
- Which start and end stations are most frequently used by each group?

For comparisons between rider types, use within-group percentages as well as raw ride counts. Raw counts alone can be misleading when the groups have different sizes.

## Data-quality and interpretation considerations

- The scripts use the **2024** dataset consistently. Earlier versions of the analysis mixed 2022 and 2024 table references; those references have been removed from the revised queries.
- The source tables must have compatible schemas for the `UNION ALL` operation.
- Check that the timestamp columns are stored as TIMESTAMP values. If the imported fields are DATETIME or strings, adapt the timestamp functions accordingly.
- Duplicate signatures are potential duplicates, not proof of duplicate events.
- The analysis view excludes zero-duration rides and negative-duration records. Review the quality summary before deciding whether further duration thresholds are appropriate.
- Station-level analysis excludes rows with missing station names only in the relevant queries.
- Ride volume is not the same as unique customers or membership conversion.
- Seasonal patterns in a single year do not establish long-term trends.
- Descriptive differences do not establish causation or explain why riders behave differently.

## Findings and recommendations

This repository currently provides the SQL workflow, but it does not include verified query result tables or chart outputs. Therefore, no numerical findings or campaign recommendations are asserted here.

After executing the queries, document a small number of evidence-backed observations. For each observation, include:
- the metric and time period;
- the comparison group;
- the query or chart supporting it;
- a cautious interpretation;
- a possible marketing hypothesis to test.

Do not describe a proposed tactic as proven to increase membership without an experiment or other causal evidence.

## Suggested next steps

- Export validated query outputs and create a small set of charts.
- Add a concise results section with actual figures from the 2024 dataset.
- Compare weekday/weekend and seasonal patterns using within-group shares.
- If customer-level identifiers are available and permitted, distinguish ride frequency from unique rider counts.
- Design a separate experiment to test any membership-conversion hypothesis.

## Data source

The SQL table names refer to the monthly Divvy trip-data files. Add the exact source URL, access date and licence/usage notes for the files used in your BigQuery project before publishing this repository as a fully reproducible case study.
