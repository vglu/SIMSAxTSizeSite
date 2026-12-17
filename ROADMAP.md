# Roadmap

What exists today and what we plan next. This is a plan, not a promise: items and order can change, and no dates are given until a release is ready.

## Available now: 1.0
- [x] Table sizes: rows, data, index and total size per table
- [x] Size snapshots with change since the previous capture
- [x] Daily size series, with interpolated days marked
- [x] Workspace: database size, largest tables, share of the database
- [x] Advisor findings on growth, old batch jobs, data management projects, tuning advisor tables and large tables kept by a copy
- [x] Copy readiness: what a copy without transactions keeps and what it empties
- [x] Optional sending of table statistics, off by default

## Also planned: easier to trust and install
- [x] Deployable package on the [GitHub Releases page](https://github.com/vglu/SIMSAxTSizeSite/releases/latest)
- [ ] Clear message on every page where the environment refuses a database statistic
- [ ] Upgrade and removal instructions, tested

## Available now: 1.1, indexes
- [x] **Indexes** view per table: every index with its size and key columns
- [x] Who owns each index: Microsoft, another model or nobody in the code
- [x] Advisor finding: an index that repeats another index, with evidence and who can act
- [x] Index size and open index findings on the workspace
- [x] Read and write counters are collected, ready for 1.2

## Available now: 1.1.2, acting on indexes
- [x] Workspace tab with index space by who can act
- [x] A page per index finding: cause, evidence, who acts, risk, how to verify
- [x] Index details pane with field names

## Next: 1.2, index usage
A claim that nobody reads an index is only honest after weeks of observation that include a month end, so this comes after the counters have had time to collect.
- [ ] Reads and writes per index, always shown with the observation period
- [ ] Advisor rule: a large index that is rarely or never read
- [ ] Index size history, next to the table size history

## Later: ideas we are looking at
- [ ] Growth forecast per table and for the database, with the month capacity runs out
- [ ] Comparison of two environments, for example production and a sandbox after a copy
- [ ] Before and after report for a cleanup: what was expected, what was actually freed
- [ ] More advisor rules for common log, staging and history tables
- [ ] Published cleanup recommendations for more standard tables

## Tell us what you need
Open an issue in this repository: which table hurts, what you wanted to know and could not. It changes the order of this list.
