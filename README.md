# Table size

**Know which tables fill your Dynamics 365 Finance and Operations database, how fast they grow, and what a copy without transactions will still carry.**

**[Download the latest release](https://github.com/vglu/SIMSAxTSizeSite/releases/latest)** · **[Product page](https://tsize.sims-service.com)** · **[tsize.sims-service.com](https://tsize.sims-service.com/)**

![Table size workspace](docs/images/01-workspace.png)

## Documentation

| I want to | Read |
|---|---|
| Install it and get the first answer | [User guide](docs/USER-GUIDE.md) |
| See what it is good for | [Use cases](docs/USE-CASES.md) |
| Know what it reads, stores and sends | [How it works](HOW-IT-WORKS.md), [Privacy](PRIVACY.md) |
| Understand the problem first | [Why is my database so big?](docs/articles/why-is-my-database-so-big.md), [The indexes nobody remembers creating](docs/articles/indexes-hiding-in-your-database.md) |
| See what changed and what is next | [Changelog](CHANGELOG.md), [Roadmap](ROADMAP.md) |

## The problem

Database capacity in Finance and Operations is paid for, and the platform keeps no size history of its own tables. When the database grows, nobody can say which tables grew, since when, or which of them a lean copy would leave behind.

Table size is a free add-on that measures your tables from inside the environment, keeps the history, and points at the tables worth a look.

## Features

### One workspace for the whole database
Database size, the number of tracked tables, the last capture, what a copy without transactions keeps, what the advisor found and the recommendations in the cache, each on its own card. The largest tables and their share of the database are listed below the cards.

![Share of the database chart and related links](docs/images/02-workspace-chart.png)

### Table sizes
Every tracked table with total size, share of the database, row count, table group, recommendations and open findings. The side panel shows the publisher of the table (Microsoft or another vendor), its application table group and its copy class.

![Table sizes list](docs/images/03-table-sizes.png)

### Size snapshots and change since the previous capture
Each capture stores rows, data, index and total size per table. The list shows the previous total and the change in MB and percent, so the tables that grew stand out. **Show changes only** narrows the list; **Table history** opens the history of the selected table.

![Size snapshots](docs/images/04-size-snapshots.png)

### Daily size series
One row per table and day. Days between two captures are filled by linear interpolation and marked **Interpolated**, so a measured value is never confused with an estimate.

![Daily size series of one table](docs/images/05-daily-series.png)

### Indexes: what is inside that "index size" number
Open any table and see its indexes: size, key columns and who owns each one, whether Microsoft, a table extension, or nobody in the code at all because it was created directly in the database. The advisor points at indexes that repeat another index of the same table, with the size, the evidence and who can act. Table size never drops or changes an index.

![Indexes of a table, with owners, repeated indexes and the details pane](docs/images/12-index-details.png)

Every repeated index comes as a finding you can hand over: cause, evidence side by side, who acts, risk and how to verify.

![An index finding: cause, evidence, who acts, risk, how to verify](docs/images/10-index-finding.png)

And the workspace tells you how much index space is waiting for your developer and how much for Microsoft support.

![Indexes tab: index space you can act on, by who acts](docs/images/11-workspace-indexes.png)

### Advisor findings
Rules check the stored sizes and raise findings with cause, evidence, effect in GB, who can act, and what to do. Examples: the database grows, old batch jobs take space, data management projects pile up, tuning advisor tables take space, a copy without transactions keeps a large table.

![Advisor findings](docs/images/06-advisor-findings.png)

### Copy readiness
What a database copy without transactions keeps and what it empties, table by table, decided from the application table group of each table in the metadata.

![Copy readiness](docs/images/07-copy-readiness.png)

### Parameters you control
Minimum row count of a tracked table, how long snapshots are kept (400 days by default), the change below which a table is not stored again, the portal, the daily series and the capacity settings.

![Table size parameters](docs/images/08-parameters.png)

Also included: table groups by name pattern, **Exclude from capture** per table, cleanup recommendations downloaded from the Table size portal and matched to your tables, an optional send of table statistics to the portal, and a send log.

## Quick start

1. Install the three models (see [INSTALL.md](INSTALL.md)) and synchronize the database.
2. Assign a role: **Table size viewer**, **Table size analyst** or **Table size administrator**.
3. Open the **Table size** workspace (from the dashboard or the System administration menu) and select **Capture size snapshot**.
4. Schedule the capture as a batch job (daily works well). Growth appears from the second capture.
5. Optional: run **Build daily size series**, and read **Table size advisor findings**.

No data about your tables leaves the environment unless an administrator enters an API key and confirms the environment. Downloading the public recommendations needs no key. Details: [PRIVACY.md](PRIVACY.md).

How the add-on measures, what it stores and what it sends: [HOW-IT-WORKS.md](HOW-IT-WORKS.md).

## Roadmap
New in 1.1: indexes. Next, 1.2: index usage, including indexes nobody reads. What changed in each version: [CHANGELOG.md](CHANGELOG.md). Full list: [ROADMAP.md](ROADMAP.md).

## Models
SIMSFoundation, SIMSAdvisorBase, SIMSTSizeBase. Besides these, they need Microsoft models only. Interface language: English (en-US).

## Limits
- Growth appears after two captures. The database keeps no size history of its own.
- A recommendation is guidance. Check it, and test it in a sandbox, before you act.
- Version 10.0.49.

Installation: [INSTALL.md](INSTALL.md).

## About SIMS
Table size is made by [SIMS Tech](https://sims-service.com/products). We build tools for the people who run Dynamics 365 Finance and Operations: administrators, DevOps engineers and the managers who pay for the environment. The idea is the same in each of them: take a question that today needs SQL access, a support ticket or a consultant, and answer it on a page inside the system, with the evidence next to the number.

- Product page: [tsize.sims-service.com](https://tsize.sims-service.com)
- All SIMS products: [sims-service.com/products](https://sims-service.com/products)

## Licenses
| Model | License | Use | Modify | Sell |
|---|---|---|---|---|
| [SIMSTSizeBase](Metadata/SIMSTSizeBase) | [MIT](Metadata/SIMSTSizeBase/LICENSE) | yes | yes | yes |
| [SIMSFoundation](Metadata/SIMSFoundation) | [SIMS Source-Available 1.0](Metadata/SIMSFoundation/LICENSE) | yes, unmodified | no | no |
| [SIMSAdvisorBase](Metadata/SIMSAdvisorBase) | [SIMS Source-Available 1.0](Metadata/SIMSAdvisorBase/LICENSE) | yes, unmodified | no | no |

SIMSFoundation and SIMSAdvisorBase are source-available, not open source.

*Screenshots: a test environment; table names other than standard Microsoft tables and the company are replaced with demo names.*
