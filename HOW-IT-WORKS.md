# How Table size works

This page describes what the add-on reads, when, what it stores, what may leave the environment, and what each page shows. Every statement names the class or table of the source code where the behaviour lives (model SIMSTSizeBase unless another model is named).

## Data flow

```mermaid
flowchart LR
    SQL["SQL Server system views<br/>sys.dm_db_partition_stats<br/>sys.database_files"] -->|Capture size snapshot| REG["Tracked tables<br/>SIMSTSizeTable"]
    AOT["Table metadata<br/>SqlDictionary, AOT table group"] --> REG
    REG --> SNAP["Size snapshots<br/>SIMSTSizeSnapshot"]
    SNAP -->|Build daily size series| DAY["Daily size series<br/>SIMSTSizeDailySeries"]
    SNAP --> ADV["Advisor rules"]
    DAY --> ADV
    ADV --> FIND["Advisor findings"]
    REG --> COPY["Copy readiness"]
    SNAP --> WS["Table size workspace"]
    FIND --> WS
    COPY --> WS
    FEED["Table size portal<br/>recommendations feed"] -.->|download, no key| REC["Recommendations cache"]
    REC --> WS
    SNAP -.->|send, only with API key<br/>and confirmed environment| PORTAL["Table size portal"]
    DAY -.-> PORTAL
```

Solid arrows stay inside your environment. Dotted arrows are network calls; none of them runs unless a user or a batch job you scheduled starts it.

## What is collected

### Table sizes
- One direct SQL query reads `sys.dm_db_partition_stats`, joined to `sys.internal_tables`, `sys.all_objects` and `sys.schemas` (`SIMSTSizeTmpSnapshot.fillFromDatabase`). `sp_spaceused` is not used.
- Rows: the sum of `row_count` of the heap or clustered index. Total size: reserved pages, including the internal tables that belong to the table. Data size: in-row, LOB and row-overflow pages. Index size: used pages minus data. Unused space: reserved minus used.
- Pages are converted at 8 KB and stored in MB with two decimals. Memory-optimized tables are left out.

### Which tables are tracked
- Every table with more rows than **Minimum records** in the parameters joins the tracked tables (`SIMSTSizeRegistryCapture`). SQL names are mapped to application table names through `SqlDictionary`; large tables that have no dictionary entry are tracked too.
- A table marked **Exclude from capture** is not stored.
- A new snapshot row is stored only when the table is new or its total size changed by more than **Store a table when it changed by more than** (0.1 MB by default). Each capture also writes one run record (`SIMSTSizeSnapshotRun`).

### Database size
- Allocated and used size come from `sys.database_files` with `FILEPROPERTY(..., 'SpaceUsed')`, data files only, no log (`SIMSTSizeDatabaseSize.updateData`).
- The size limit comes from `DATABASEPROPERTYEX(..., 'MaxSizeInBytes')`, and on Azure SQL also from `sys.dm_user_db_resource_governance` (`SIMSTSizeDatabaseSize.readLimits`).
- The creation date of the database (`sys.databases`) tells the add-on that the database was replaced by a copy (`SIMSTSizeAdvModule.isCopyRefreshed`).

### Other local reads
- **Refresh data age** reads the oldest `CREATEDDATETIME` of tracked tables that have the field (`SIMSTSizeDataAgeRefreshService`).
- Advisor rules count rows of `BatchJob` and of data management projects (`SIMSTSizeAdvBatchJobBacklogEvaluator`, `SIMSTSizeAdvDmfProjectsEvaluator`).
- **Check database access** (model SIMSAdvisorBase, `SIMSAdvDatabaseAccessProbe`) runs `SELECT TOP (1) 1` against the system views the add-on needs and stores only whether each one can be read.

### Indexes (since 1.1)
- After the sizes, every capture reads the indexes of the tracked tables in chunks, with a time limit: name, size, key and included columns (`SIMSTSizeIndexCollector`, table `SIMSTSizeIndex`). An index that disappears is marked as gone.
- The owning model comes from the application metadata, including indexes added by a table extension. An index that exists only in SQL is shown as **Database only** (`SIMSTSizeIndexOwnerResolver`).
- Read and write counters are taken from `sys.dm_db_index_usage_stats` together with the SQL Server start time, so a counter reset is recognised (`SIMSTSizeIndexUsageCollector`, table `SIMSTSizeIndexUsage`). No conclusion is drawn from them in 1.1.
- Index names, sizes and counters are stored in your database and are not part of what can be sent to the portal.

## When it runs

| Process | How it starts | Default schedule |
|---|---|---|
| Capture size snapshot | User or a batch job you schedule | None |
| Build daily size series | User or a batch job you schedule | None |
| Refresh data age | User or a batch job you schedule | None |
| Evaluate advisor rules | User, and automatically after a capture or a series build | None |
| Clean up size snapshots | Batch job created at database synchronization, status Waiting | Daily, 03:30 |
| Clean up advisor tables (SIMSAdvisorBase) | Batch job created at database synchronization | Daily, 04:00 |
| Refresh recommendations from portal | User or a batch job you schedule | None |
| Send size snapshot / Send daily series | User or a batch job you schedule | None |

Sources: the `*Controller` and `*Service` classes of each process, `SIMSTSizeSnapshotCleanupSetup`, `SIMSAdvSetup`.

A capture made before **Yesterday until hour** (6 by default, company time) is filed under the previous day (`SIMSTSizeDailyInterpolation.calendarSoftDay`).

## What is stored

| Table | Content |
|---|---|
| SIMSTSizeSnapshot | Time, schema, table, rows, data, index, unused and total MB, measured or placeholder |
| SIMSTSizeSnapshotRun | Time of a capture, objects measured, rows stored, database creation time |
| SIMSTSizeDailySeries | Date, schema, table, rows, sizes, record source (measured or interpolated), interpolation method |
| SIMSTSizeDatabaseSize | Allocated, used, size limit, service objective, last update |
| SIMSTSizeTable | Tracked tables: size, share, group, publisher, application table group, copy class, oldest record, exclude flag, counts of recommendations and open findings |
| SIMSTSizeTableGroup | Group, description, order, table name pattern |
| SIMSTSizeRecommendation and related tables | Cached recommendations from the portal feed and their matching rules |
| SIMSTSizeSendLog | Kind, success, HTTP status, row and request counts, duration, shortened response or error text |
| SIMSTSizeParameters | Settings; the API key is stored encrypted |

Everything stays in your own database.

## Daily series and interpolation

`SIMSTSizeDailyInterpolation` builds one row per table and day, cut in the time zone of the company:
- A day with a capture is **Measured**. If there are several captures that day, the latest wins.
- Days strictly between two measured days are filled on a straight line (sizes to two decimals, rows to whole rows) and marked **Interpolated** with the method `linear_between_facts`.
- Nothing is extrapolated after the last capture.

## Copy readiness

A database copy without transactions empties the tables of some application table groups. `SIMSTSizeCopyRule` classes each tracked table:
- **Cleared** when its table group is in the list of emptied groups of rule SZ-23. The default list: Transaction, TransactionHeader, TransactionLine, Worksheet, WorksheetHeader, WorksheetLine, Staging.
- **Kept** otherwise.
- **Unknown** when the table is not in the application metadata.

This is a classification from metadata; the add-on copies nothing. **Lean copy keeps** on the workspace sums the size of the Kept tables.

## Advisor rules

Default thresholds come from the rule file shipped with the model and can be changed per rule.

| Rule | Checks | Default threshold |
|---|---|---|
| SZ-01 The database grows | Slope of the daily total over 90 days; months left if capacity is known | At least 30 days of series |
| SZ-05 Tuning advisor tables take space | Tables named `DTA_*` | 0.1 GB |
| SZ-06 Old batch jobs take space | Finished, error or canceled jobs started more than 30 days ago | 100,000 jobs, or batch tables of 2 GB |
| SZ-08 Data management projects pile up | Rows of `DMFDefinitionGroup`, size of `DMF*` tables | 10,000 rows or 1 GB |
| SZ-12 Update history of orders takes space | `PURCHPARM*` and `SALESPARM*` tables | 1 GB or 1,000,000 rows |
| SZ-23 A copy without transactions keeps a large table | Non-Microsoft table classed Kept | 1 GB and 1,000,000 rows |
| SZ-31 Index repeats another index | A non-unique index whose key is the start of a wider index of the same table that also carries its included columns; indexes owned by Microsoft are not reported | See the rule |

Each finding carries cause, evidence, effect in GB, who can act, what to do, risk and how the fix is verified. Two weekly checks also bring the findings into the standard Optimization advisor (`SIMSTSizeAdvisorSnapshotAgeRule`, `SIMSTSizeAdvisorFindingsRule`).

A money amount appears only if you enter a capacity and a price per GB and the used size is above the capacity (`SIMSTSizeEntitlementReader`).

## Principles

- **Metadata and statistics only.** The add-on reads sizes and row counts from system views, table metadata, and a few counts and dates named above. It does not read or copy the contents of business records.
- **Nothing leaves by default.** Installation and synchronization contact no server. Downloads of the public recommendations feed need no key and send no data about your tables. Sending needs an API key, a confirmed environment, and a start by a user or a batch job you schedule (model SIMSFoundation, `SIMSFndOutboundGate.decide`).
- **What a send contains.** Snapshot: capture time, label, part number, and per table its name, rows, data, index and total MB, and the age of the oldest record when known. Daily series: per table and day the same sizes, the date, and whether the value was measured or interpolated (`SIMSTSizeSnapshotSend`, `SIMSTSizeDailySeriesSend`). Table names can reveal which solutions you use: exclude a table to keep it out. No user names, no company data.
- **Safe transport.** HTTPS only (plain HTTP only to the local machine); posts do not follow redirects (`SIMSTSizePortalClient`). A change of environment or portal address stops sending until an administrator confirms again.
- **Every call is logged** in the Table size send log.
- **Retention.** Snapshots and runs: 400 days by default (0 keeps everything); the newest expired measurement of each table stays as its baseline (`SIMSTSizeSnapshotCleanupService`). Send log: 90 days. Advisor: closed findings 400 days, rule runs 90 days (SIMSAdvisorBase, `SIMSAdvConstants`).

Full detail of network access: [PRIVACY.md](PRIVACY.md).

## Pages

| Page | What it shows | Picture |
|---|---|---|
| Table size workspace | Cards: setup status, database size, lean copy keeps, advisor, tracked tables, last snapshot, recommendations; largest tables; advisor findings; share of the database chart | [workspace](docs/images/01-workspace.png), [chart](docs/images/02-workspace-chart.png) |
| Table sizes | Tracked tables with size, share, rows, group, recommendations, open findings, and a details panel | [table sizes](docs/images/03-table-sizes.png) |
| Size snapshots | One capture per date, previous size and change in MB and percent, **Show changes only**, **Table history** | [snapshots](docs/images/04-size-snapshots.png) |
| Daily size series | One row per table and day, measured or interpolated | [daily series](docs/images/05-daily-series.png) |
| Table size advisor findings | Findings with why, evidence, history and what to do; dismiss a finding | [findings](docs/images/06-advisor-findings.png) |
| Copy readiness | Publisher, application table group and copy class per table | [copy readiness](docs/images/07-copy-readiness.png) |
| Table size parameters | Status, general, portal, daily series and capacity settings | [parameters](docs/images/08-parameters.png) |
| Table size recommendations | Recommendations from the portal feed matched to your tables | — |
| Tracked tables, Table groups | Exclude tables, group tables by name pattern | — |
| Table size send log | Every send, download and connection test | — |

## Security roles

| Role | Can do |
|---|---|
| Table size viewer | Open the pages and findings |
| Table size analyst | Also capture, build the daily series, refresh data age |
| Table size administrator | Also parameters, table setup, send log, sending, recommendation refresh, cleanup, environment confirmation |
