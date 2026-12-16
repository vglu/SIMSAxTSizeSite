# The indexes nobody remembers creating

Open the largest tables of a mature Dynamics 365 Finance and Operations database and do a small piece of arithmetic: table size minus data size.

On one production-size database we looked at, a 35 GB table held 4 GB of data. The rest was mostly indexes.

## Where do they all come from?

An index in Finance and Operations can arrive from at least four directions:

- **Microsoft**, with the standard tables.
- **A vendor**, with an ISV solution, sometimes as an extension of a standard table.
- **Your partner or your own team**, usually to fix a slow form or a slow job on a day when fixing it mattered a lot.
- **Nobody in the code at all.** Indexes created directly in the database: by automatic tuning, by tuning tools, by someone during an incident. They have names like `_dta_index_...` and no object in any model.

Each was reasonable on the day it was created. What never happens is the second day, when someone asks whether it is still needed.

## Why an index is not free

It takes storage, and storage in the cloud is paid for. It is maintained on every insert and on many updates. It is backed up, restored and copied to every sandbox. And it makes the next person's analysis harder, because now there are five almost identical indexes and one more will not look strange.

## The easiest ones to reason about

You do not need usage statistics to spot one class of candidates. If a table has an index on `(Project, Date)` and another on `(Project, Date, Status)`, the second can usually answer what the first answers. The first repeats it.

"Usually" matters. A unique index enforces a rule and is a different thing entirely. Included columns matter. So does the company column. But as a list of *places to look*, repeated indexes are remarkably productive: on that same database, a careful version of this rule found about thirty of them, around 10 GB, in minutes.

## The dangerous ones

"This index is never read" sounds like the best finding of all, and it is the one most likely to hurt you. SQL Server's usage counters start from zero after a restart, a failover or a database copy. An index that was not read in the last three days may be the only thing standing between your year-end close and a very long night.

A usage claim is worth making only with its observation period attached, and only after that period has included the rare events. We collect the counters now and will draw conclusions from them in a later version for exactly this reason.

## What to do on Monday

1. Take your five largest tables and split each into data and indexes.
2. For each large index, ask who owns it. "Nobody knows" is a valid and interesting answer.
3. Look for indexes that are the beginning of another index.
4. Check candidates against month-end and year-end work, reports and integrations.
5. Change indexes from code where they come from code. Ask Microsoft where they come from Microsoft. Test in a sandbox.

[Table size 1.1](https://github.com/vglu/SIMSAxTSizeSite) does the first three inside Finance and Operations, for free. Four and five are still yours, as they should be.

![Indexes of a table, with owners and repeated indexes](../images/09-indexes.png)

---

[Download Table size](https://github.com/vglu/SIMSAxTSizeSite/releases/latest) · [Use cases](../USE-CASES.md) · [Product page](https://tsize.sims-service.com)
