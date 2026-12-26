# Changelog

## 1.1.5 (2026-12-26)
- Advisor rules: **Load rules from file** adds or updates your own rules from a JSON file, with a preview; a file can also retire a rule. Four complete examples are in size-sample-rules.json.
- A table that was emptied or deleted shows its real size after the next snapshot, so its finding can close.
- A finding marked as done is checked for the space saved before it is closed. One table name in several database schemas gives one finding.
- Time until the capacity is used up counts the used space that you enter for the tenant.

Upgrade: install the three models, synchronize the database and the security data. With Batch Insight 1.0 the base models of 1.1.5.0 must be the ones that stay. Known limits, also for the role Table size analyst, are listed in the [release](https://github.com/vglu/SIMSAxTSizeSite/releases/tag/v1.1.5).

## 1.1.4 (2026-12-24)
- Workspace with growth charts, top tables and a daily series; charts of the growth of one table.
- Advisor: a finding of a table that left its rule is withdrawn at the next evaluation. The advice on old batch jobs names the switch "Delete by end datetime" of the clean up.
- Table size parameters, section Status: names missing jobs and parameters.
- Vendor classification of tables is recomputed on every snapshot.

Upgrade: install the three models and synchronize the database. Cloud environments: read [INSTALL.md](INSTALL.md) first, the models belong in your one combined package. Known limits are listed in the [release](https://github.com/vglu/SIMSAxTSizeSite/releases/tag/v1.1.4).

## 1.1.3 (2026-12-17)
- Index finding page: key and included columns in the evidence are shown with field names.
- Indexes of a table: **Unique** and **Clustered** are columns of the list again.
- Who can act is worded the same everywhere: **Developer or partner** or **Microsoft support**.

Upgrade: install the three models and synchronize the database.

## 1.1.2 (2026-12-17)
Indexes, easier to read and to act on.
- New **Indexes** tab on the workspace: index space you can act on, split between your developer or partner and Microsoft support. Each card opens its findings.
- New page for an index finding: cause, side-by-side evidence, who acts, risk and how to verify, on one screen.
- New **Index details** pane on Indexes of a table: size, owner, key and included columns with field names, and a button to open the finding.
- Indexes of a table: key columns are shown with field names. Clustered and Unique are no longer columns of the list.

Upgrade: install the three models and synchronize the database.

## 1.1.1 (2026-12-16)
- The advisor's own-publisher category is now **SIMS**. Models of any other vendor are reported as another vendor.
- Publishers of tracked tables are recalculated on the next **Capture size snapshot**.
- Upgrade note: SIMSAdvisorBase is shared. A model of yours that referenced the previous enum value names needs those names updated before it compiles.

## 1.1.0 (2026-12-16)
Indexes.
- New page **Indexes of a table**, opened from Table sizes: every index with its size, key columns, owner and finding.
- Owner of each index: Microsoft, a model or table extension, or **Database only** for indexes created directly in the database.
- New advisor rule SZ-31: an index that repeats another index of the same table, with size, evidence and who can act. A finding always names an index that stays.
- New workspace card: size of the indexes of tracked tables and the number of open index findings.
- Read and write counters of indexes are collected with each capture, in preparation for 1.2.
- New read-only privilege for the Indexes page.
- Nothing new leaves the environment. The add-on does not drop or change indexes.

Upgrade: install the three models, synchronize the database, run **Capture size snapshot** once.

## 1.0.0 (2026-12-16)
First public release: table sizes, size snapshots, daily size series, advisor findings, copy readiness, workspace.
