---
name: data-prep
description: Prepare and aggregate data into a "gold" table or view that Ridge can use to back a dashboard (a data app) or data agent. Use when a customer has raw or event-level data (warehouse tables, exports, CSV/Parquet files) that are too large, too wide, or the wrong shape for Ridge. Or, use when they ask how to get their data ready for Ridge, what grain to use, how to reduce rows, or how to build a gold view in BigQuery, Snowflake, Databricks or DuckDB.
---

# Prepare data for Ridge

Ridge builds dashboards and data agents from one table. The table loads into the viewer's browser, so its shape decides what the dashboard can show and how fast it runs. Your job is to help the user turn their source data into a **gold table**: reduced, joined, and aggregated to serve the analysis they want.

Ridge supplies this guidance. The user's own tools do the work, in their own warehouse or on their own machine. Ridge reads the result. It does not own it.

## Principles

1. **Keep the logic at the source of truth.** Build the gold table or view in the user's warehouse (BigQuery, Snowflake, Databricks, Fabric, Iceberg, and so on), even when you design it with them. For file-based data, write a script they keep and can re-run. Don't hide business logic in a one-off export.
2. **Shape the data to the analysis.** There is no single right gold table. Start from the questions, not the columns: who reads the dashboard, what they decide, what they need to filter and compare by, and what follow-up questions they'll ask the data app's data agent. Then ask what one row in the dashboard should mean. Sensor data is the classic case: no one wants every reading, instead they may want readings per device per hour.
   The analysis is more than the charts. Keep the columns that cover the full range of related questions the dashboard and its data agent should answer, not only the ones the first set of charts uses.
3. **Suggest; let the user decide.** Every reduction loses something. Show the trade-off and let the user choose.
4. **A gold table should match the grain of the data app.** A data app reads a single dataset, so everything it shows has to come from that one table, at one grain. If two analyses need different grains (for example recent detail and full-history summary), build two gold tables, each backing its own data app. Give shared dimensions the same names and values in both, so the data apps read consistently.
5. **Put shared derivations in the base table.** Compute flags, buckets, and the parts of ratios once, in the gold table, rather than in each chart. That way dashboard queries stay simple and every chart agrees.
6. **Measure, don't guess.** Count rows at each candidate grain before you pick one. When there's a target dashboard, reproduce a few of its numbers from the source before you commit to definitions. After the dashboard is built, check real chart query times.

## Working without a live user

If you can't ask the user questions as you go (for example, you're running as a background agent), don't stop at each question. Make your best inference, note it as an assumption, and keep going. Gather every assumption and open question into one numbered list, and present it at the approval point: the end of step 4, or the start of step 7 if you skipped from step 2 to step 5.

## Workflow

### 1. Get the goal

Ask for, or infer from the conversation:

- **Audience:** who will use the dashboard. For example the data owner's own team, their customers, or prospects and the public.
- **Partitioning:** whether each viewer sees all the data or only their slice, and at what level (for example by customer or account). Partitioning is available on Data Connections, not file uploads.
- **Anonymization:** whether the data must be anonymized. Ask this whenever the audience is outside the team that owns the data (prospects, a demo, a public benchmark) and the dataset won't be partitioned, since every viewer will then see every row. Confirm the answer with the user; it changes the grain.
- **Decisions:** what will they do with what they learn from the data?
- **Key questions and the dimensions they slice by:** for example by customer, by product, by region, by month.
- **Follow-up questions for the data agent:** related questions people will ask in chat that the charts don't show (for example "which customers bought twice in their first month?"). These may need extra columns or measures.
- **Time range** that matters, and the finest period the dashboard filters by (day, week or month).

**Start from a target dashboard if there is one.** The user may have a picture of the dashboard they want, or a data app in their Ridge account built on demo data. If so, start there:

- List its charts, KPIs and filters. Write out the categories each one shows (for example every bar label or filter option) and count them, so the counts you use for sizing are right.
- Make a first guess at the grain it implies. Each filter is a dimension that must be on the row. Each KPI tells you which measures to keep and whether they need to add up across rows. The finest breakdown in any chart or table sets the lowest grain you can aggregate to.
- Note two or three specific numbers on it (a KPI, a total, one bar). You'll reproduce them in step 4.
- If it's a data app built on demo data, compare the demo dataset's columns with the real source. The gold dataset should match them where it can, so the data app works with little rework.

If the user can't say what one dashboard row should represent, propose it from the dimensions they named.

### 2. Check the size

The dataset must fit in the viewer's browser. What has to fit is the **total size of the data**, not a row count. Rows are just the easiest way to estimate it.

**As a starting guide, plan for about 1.5 million rows per dataset a viewer loads.** Treat this as a rule of thumb, not a hard limit. How far a dataset can actually go depends on its columns as much as its rows:

- **Long text columns** (free-text notes, descriptions, URLs, JSON, long string IDs) take far more space than numbers, dates or short category labels. A few of them can matter more than an extra million rows.
- **Many columns** add up, even when they're all numeric.
- **Narrow tables** of numbers, dates and short categories can often go well past 1.5M rows. Wide or text-heavy tables may need to stay well under it.

So check size as well as rows: look at the table's storage size in the warehouse, or the size of a Parquet export, and compare it with datasets of similar shape that already load well. When you're close, load the full dataset (or its largest partition) into Ridge and check how fast the dashboard responds.

To shrink a dataset without losing rows, look at the columns first: drop long text nobody will ask about, shorten or code long labels, and keep IDs short. Keep the columns needed for the dashboard and for related questions people will ask the data agent, and drop the ones that nobody would ask about.

Aim for **headroom**: stay comfortably below what loads well (roughly 85–90% of it), or leave enough spare room for the growth you expect before the shape is next reviewed (estimate rows added per month or year). Either is enough. Always report both: how close the dataset is to the guide, and how long the growth estimate says it will last.

If the dataset will be partitioned (step 1), the size guide applies to each viewer's slice, not the whole table:

- Check the size of the **largest partition**, not the total. A 10M-row table split across 10,000 customers is fine if the biggest customer has 400K rows. It isn't if one customer has 3M.
- Check the partition key is on every row and its values match how viewers are mapped to it.

Count the shape the dashboard needs, which may mean a rough join of several files, not just the biggest file. Then:

- **One table, already at a usable shape, comfortably within the size guide, and no anonymization needed (step 1):** skip to [step 5, Check for personal data](#5-check-for-personal-data).
- **Over the size guide or close to it, the source needs joins or code lookups before it's usable, or the data must be anonymized:** continue with step 3. Anonymization needs the grouping proposal in step 4, even for a small table.

### 3. Profile the source

**Read the documentation first.** Look for a codebook, data dictionary, schema docs, or setup and import files that ship with the data. They give column meanings, value labels, and missing-value codes faster and more reliably than guessing from values.

For each source table or file, find out:

- Row count and the time span it covers.
- What one source row represents, and the key that makes it unique. Check for duplicates.
- How the files join, on which keys, and whether every row finds its match.
- Each column's type as stored and its real type. Exports often store numbers as text (`"85%"`, `"-"`, `"NULL"`, `"00:03:49"`), and IDs with leading zeros must stay text.
- How missing values are coded. Blank, `-`, `NULL`, `N/A` and negative codes like `-1` usually mean "not applicable", "refused" or "not finished", not zero.
- Cardinality of each candidate dimension.
- **Coverage of detailed dimensions:** how often fine-grained fields (place, product, category) are actually filled in. A field that's blank for most rows adds rows without adding answers. Where it's kept, label blanks as an explicit value such as "Not identified" rather than dropping those rows, so totals still add up.
- **Overlapping categories:** Identify categories that overlap each other or don't add up to a total (for example "time alone" alongside "time working", or a customer counted in two segments). Flag them. They'll need a marker column and a caveat so no one sums them.
- Test, demo, sandbox or internal records. Flag them. Exclude them only if the user agrees.
- Out-of-range values (scores above 100, durations of many hours) that point to source errors.

Use the warehouse's SQL, or DuckDB for local CSV/Parquet files (`duckdb -c "SELECT ... FROM 'file.parquet'"`).

### 4. Propose a gold shape

**Check your definitions against the target.** If there's a target dashboard, compute the two or three numbers you noted in step 1 from the source. If they don't match, the definition is wrong (a code range, a filter, a join) or the target used a method you need to ask about. Resolve it before going further.

- If a choice the user makes means a target number will no longer match exactly, say so and give the size of the difference, so the user can make an informed decision.
- If the target itself looks wrong (a footnote or label the data contradicts), report it separately from definition mismatches. Don't change your definitions to match an error.

Reduce in this order, stopping as soon as the dataset fits:

1. **Drop columns** that neither the dashboard nor likely data-agent questions need. Be careful: many columns feed derived measures, and IDs may be needed for joins or for counting distinct entities. This shrinks the load size but not the row count.
2. **Aggregate to a coarser grain.** Coarsen one dimension (order → customer × month, event → day, reading → hour). Move per-event detail into summary columns on the coarser row: counts, sums, first, last, best, and first and last dates.
3. **Split the analysis into two data apps**, each backed by its own gold table, for example a detailed data app on a short time window and a summary data app on full history (see principle 4). Check with the user that the questions really split this way, since one data app can't combine them.
4. **Filter** to a shorter time window or fewer segments, only when nothing else works.

**When the user wants to keep a dimension that makes the dataset too big,** don't just drop it. Offer the choices:

- a second gold table at a coarser grain that carries that dimension, backing its own data app (principle 4), or
- swapping it for another dimension, naming which dimension would be dropped and what questions that loses.

Count the distinct combinations at each candidate grain (per largest partition, if partitioned) and present a short table:

| Grain                 | Rows | Fits?      | What you lose                             |
| --------------------- | ---- | ---------- | ----------------------------------------- |
| one row per event     | 2.4M | no         | —                                         |
| entity × item         | 1.0M | yes        | per-event timestamps (kept as first/last) |
| entity × item × month | 1.1M | yes, tight | —                                         |

**If step 1 said the data will be anonymized,** add a column for the share of rows that fall below the minimum group size (see step 6), and propose the groupings in this same table. That way the user approves the grain and the anonymization together, not one after the other.

Recommend one. Then list:

- **Grain and key:** the columns that make a row unique.
- **Dimensions:** with clean, human-readable labels.
- **Measures:** additive ones (counts, sums) and the parts of ratios (numerator and denominator), plus summaries (first, last, best, min, max). Averages don't add up across rows. Store the sum and the count, or note that the average is per row. Mark overlapping categories so they aren't summed.
- **Dates:** if the dashboard filters measures by time, keep a time bucket on the row at the finest period it filters by (step 1). A row's totals can't be split across periods later. First and last activity dates answer when an entity started or stopped, not how much happened in a period.
- **Partition key**, if partitioned.
- **Exclusions and filters** applied.
- **Target check:** the numbers you reproduced, and any that didn't match.
- **Estimated row count and column count.**

Wait for the user to approve before creating anything. Include every assumption and open question in this one approval.

### 5. Check for personal data

Every dataset goes through this step, even one that already fits.

- **Find it:** names, emails, usernames, phone numbers, addresses, account or platform IDs that can be looked up, links to recordings or profiles. Look inside free text too: titles, notes and team names often contain people's or clients' names.
- **Match it to the audience:** keep personal data only if the dashboard or its data agent needs it and every viewer is allowed to see it. A manager's dashboard of their own team may need names. A demo for prospects doesn't.
- **For each column, check with the user** to keep, drop or pseudonymize it (replace with an ID like `C-000123` that still counts and filters correctly). Drop columns that nothing uses, such as recording links.
- **Already-public or de-identified data** (for example government microdata) has no names to remove, but detailed combinations such as place × age × sex can still single someone out. If the data will be anonymized (step 1), that's handled in step 6.
- Check that partitioning (step 1) really limits each viewer to rows they may see.

### 6. Anonymize, if needed

Do this step when step 1 confirmed the data must be anonymized: usually when the audience is prospects, a demo or the public, and the dataset isn't partitioned. Otherwise skip to step 7. The groupings should already have been proposed and approved with the grain in step 4; this step applies and checks them.

**If the source is already public** (for example government data released after the publisher's own privacy review), ask the user whether that release is enough before adding more grouping. Often it is, and extra grouping only costs detail.

Removing names isn't enough. A row can still point to one person or one organization through a rare combination of details (a small town, an exact age, a specific date). Suggest groupings that make every row describe a group, and agree them with the user:

- **Set a minimum group size**, for example at least 10 people or entities behind each row. Count how many rows fall below it at the proposed grain.
- **Coarsen the details that identify**, starting with the ones the analysis needs least:
  - Place: move up a level (address → postcode → county → state), or keep the fine level only where groups are big enough and roll small ones into "Other" or the level above.
  - Age: bands instead of single years.
  - Dates: month or year instead of day.
  - Rare categories: merge into "Other".
- **Pseudonymize entities** that must stay distinct but not named (organizations, people, teams), using IDs with no meaning (not ordered by size or name, and not a plain hash of an email).
- **Redact names inside free text** that will be kept.
- **Recount after grouping.** Grouping usually shrinks the row count. Check the result still answers the questions from step 1, and show the user what was lost.

### 7. Build it

**If you skipped from step 2 to step 5,** get the user's approval before creating anything. Cover the output's columns, the personal-data decisions from step 5, and every assumption and open question.

**Materialize the gold data where the source lives.** If the source is in a warehouse or lake Ridge connects to, create the gold table or view in that same system, not as an export. Ridge then reads it through a Data Connection, refreshes it on a schedule and partitions it directly. For example, if the source is in BigQuery:

- Create the gold table in a BigQuery dataset the Ridge connection's service account can read (for example `analytics_gold.training_by_trainee_plan`).
- Keep it fresh with a scheduled query, or with the customer's dbt or Dataform job, at least as often as the dashboard needs.
- Include the partition column agreed in step 1, so Ridge can partition on it.

The same applies to Snowflake, Databricks, Fabric OneLake, S3, R2 and Iceberg.

- **View or table:** a view is cheap and always fresh. A table or materialized view is faster for Ridge to read but needs a refresh job; prefer it when the aggregation scans a lot of data. Agree on who owns the refresh.
- **Files only when there's no connectable source** (spreadsheets, one-off exports, a local prototype): write a re-runnable script (SQL or Python with DuckDB) and save the output as Parquet. Parquet keeps types and is far smaller than CSV. A file upload can't refresh or be partitioned, so when the source is in a warehouse, a file is only a stand-in until the warehouse table exists.
- Use camelCase or snake_case column names consistently. Avoid spaces and special characters.
- Store numbers as numbers, dates as dates, booleans as booleans. Clean every text-coded number.
- Use `NULL` for missing values, never `0`, `-` or empty strings.
- Compute shared flags, buckets and ratio parts here (principle 5).

### 8. Validate

Before you hand it to Ridge, check and report:

- **Size** against the guide: rows and storage size, for the largest partition if partitioned.
- **Grain:** the key is unique (no duplicate rows).
- **Reconciliation:** totals in the gold table match the source (for example, sum of orders equals source row count).
- **Target check:** the target dashboard's numbers come out of the gold table, not just the source. List any that differ, with the size of the difference and the reason (a user decision, rounding, or an error in the target).
- **Nulls and ranges:** values in range, no negative durations, sensible date span.
- **Personal data:** only the columns agreed in step 5 remain.
- **Anonymization**, if done: no row below the minimum group size, and no names left in any column.
- **A spot check:** one entity traced from the source rows to its gold row.

### 9. Connect to Ridge

- Warehouse table or view: add it as a dataset through a Ridge Data Connection (BigQuery, Snowflake, Databricks, Microsoft Fabric OneLake, Amazon S3, Cloudflare R2, Apache Iceberg). Connections can refresh on a schedule and be partitioned. Set the partition field agreed in step 1.
- File: upload the Parquet file (with the Ridge MCP `upload_dataset`, or in the Ridge web app). Uploads don't refresh automatically and can't be partitioned.
- Ridge's Transform Agent can do light fixes after upload (type casting, filters, renaming), but do the real shaping at the source.
- Then build the dashboard, or point the existing data app built on demo data at the new dataset. Pass the same audience, decisions and questions from step 1, plus a note on the grain so the build agent knows what one row means.

### 10. Write a dataset note

Put a short description beside the dataset (in warehouse column comments, a README, or the Ridge dataset description):

- What one row is, and its key.
- The partition field, if any.
- Each column, in one line, including units and how missing values are coded.
- Exclusions, the time window, and how personal data and anonymization were handled.
- Caveats, such as "avgScore is the average across this row's attempts. Don't average it again across rows", or which categories overlap and must not be summed.

## Gold dataset contract (checklist)

- [ ] Fits in the browser (per largest partition), with headroom: about 1.5M rows as a guide, adjusted for column width
- [ ] One documented grain that serves the dashboard and its data agent
- [ ] Materialized in the source warehouse (when there is one), so Ridge can refresh and partition it
- [ ] Target dashboard's numbers reproduced
- [ ] Personal data reviewed with the user, and anonymized if the audience needs it
- [ ] Totals reconcile to the source
- [ ] Dataset note written
