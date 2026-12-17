# Table size: user guide

For administrators of Dynamics 365 Finance and Operations. Ten minutes from installation to the first answer.

## 1. Install

1. Download the package from the [latest release](https://github.com/vglu/SIMSAxTSizeSite/releases/latest) or build the three models from source. Details: [INSTALL.md](../INSTALL.md).
2. Synchronize the database.
3. Give yourself a role:

| Role | For whom | Can do |
|---|---|---|
| Table size viewer | Managers, support | Open the workspace, lists, indexes and findings |
| Table size analyst | Administrators, DevOps | Also capture sizes, build the daily series, refresh data age |
| Table size administrator | The owner of the add-on | Also parameters, table setup, sending, cleanup |

## 2. Take the first snapshot

Open the **Table size** workspace and select **Capture size snapshot**. The capture reads sizes from system views and then collects the indexes of the tracked tables. On a large database it takes minutes, so run it in batch.

![Table size workspace](images/01-workspace.png)

## 3. Read the workspace

- **Database size**: used and allocated space of the data files.
- **Tracked tables**: how many tables are measured.
- **Lean copy keeps**: how much stays in a database copy without transactions.
- **Found by the advisor**: the sum of what the open findings point at. It is a reason to look, not a promise of freed space.
- **Tracked index size**: size of the indexes of tracked tables, and the number of open index findings.
- **Largest tables**: where to start.

The **Indexes** tab shows the index space the open findings point at, split by who can act: your developer or partner, or Microsoft support. **Open findings** on a card opens that part of the list.

![Indexes tab of the workspace](images/11-workspace-indexes.png)

## 4. Find the large tables

**Table sizes** lists every tracked table with size, share of the database and row count. Sort or filter by any column. The side panel tells you who publishes the table and whether a copy without transactions empties it.

![Table sizes](images/03-table-sizes.png)

## 5. Look inside a table

Select a table and choose **Indexes**. You see:

- each index with its size and key columns
- the **owner**: Microsoft, a model or table extension, or **Database only** (the index exists in SQL and in no code)
- **Unique** and **Clustered**
- **Finding**: *Repeats ...* on an index that duplicates the start of a wider one, *Covers ...* on the wider one

The **Index details** pane on the right follows the selected index: size, owner, key columns in order and included columns. When the index has a finding, **Open index finding** takes you to it.

![Indexes of a table with the Index details pane](images/12-index-details.png)

## 6. See what grew

Schedule **Capture size snapshot** daily. From the second capture, **Size snapshots** shows the change in MB and percent per table. Turn on **Show changes only** to hide the quiet ones. **Build daily size series** gives one row per table and day; days between captures are marked **Interpolated**.

![Size snapshots](images/04-size-snapshots.png)

## 7. Work the findings

**Table size advisor findings** is your to-do list. Each finding says what was found, the evidence, the size, who can act and what to check first. **Dismiss** what you have decided to live with.

![Advisor findings](images/06-advisor-findings.png)

An index finding has its own page: the cause, the two indexes side by side, who acts, the risk and how to verify that the change worked.

![An index finding](images/10-index-finding.png)

## 8. Before you act on an index finding

Table size never drops or changes an index. If you decide to act:

1. Check that no code or query names the index in a hint.
2. Check jobs that run rarely: month end, quarter end, year end.
3. Check reports and integrations that read the database outside the application.
4. An index from a model is changed in the model, with a release. A change made only in SQL comes back at the next database synchronization.
5. For a **Database only** index on a cloud environment, open a request with Microsoft and attach the finding.
6. Try it in a sandbox first.

## 9. Keep it tidy

- **Table size parameters**: minimum row count of a tracked table, retention (400 days by default).
- **Exclude from capture** on a table you do not want measured.
- Cleanup of old snapshots runs as a daily batch job.

![Parameters](images/08-parameters.png)

## Questions and answers

**Does it read our business data?** No. It reads sizes, row counts, index definitions, table metadata and a few counts and dates. See [How it works](../HOW-IT-WORKS.md).

**Does anything leave our environment?** Not by default. Sending statistics needs an API key and a confirmed environment. See [PRIVACY.md](../PRIVACY.md).

**Why is there no history on the first day?** The database keeps no size history. History starts with your first capture.

**Why is a large index not reported?** The duplicate rule reports only non-unique indexes that are the start of a wider index of the same table, and it does not report indexes owned by Microsoft. A large index can be perfectly justified.

**Will it tell me which indexes nobody reads?** Counters are collected since 1.1. The conclusions come in 1.2, because they need weeks of observation that include a month end.
