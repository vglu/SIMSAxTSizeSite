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

## Next: 1.0.x, making it easy to trust and install
- [x] Deployable package on the [GitHub Releases page](https://github.com/vglu/SIMSAxTSizeSite/releases/latest)
- [ ] Verified clean installation on an environment with no other add-ons
- [ ] Verified run on a sandbox and on a production cloud environment, with a list of the statistics each one allows
- [ ] Clear message on every page where the environment refuses a database statistic
- [ ] Upgrade and removal instructions, tested

## Then: 1.1, indexes
Today the add-on shows the indexes of a table as one number. 1.1 opens that number up.
- [ ] **Indexes** view per table: every index with its size
- [ ] Who owns each index: Microsoft, another vendor or your own model
- [ ] Advisor finding: an index that repeats another index, with evidence, who can act and the risk
- [ ] Start collecting read and write counters where the environment allows it
- [ ] Guidance on what to check before an index is touched. The add-on will not drop or change indexes.

## After that: 1.2, index usage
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
