# Changelog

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
