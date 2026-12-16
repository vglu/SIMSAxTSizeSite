# Table size: use cases

Seven situations in which an administrator opens Table size, and what to do in each.

## 1. "Our storage bill went up. Why?"
**Before:** a support ticket, or someone with SQL access running scripts on a copy.
**With Table size:** open **Size snapshots**, turn on **Show changes only**, sort by change.
**You leave with:** the five tables that grew, by how much and since which date.

## 2. "A copy to the sandbox takes forever"
**Before:** nobody knows what a copy without transactions still carries.
**With Table size:** the **Lean copy keeps** card and the **Copy readiness** list show which tables stay and how large they are.
**You leave with:** a list of large tables that survive every copy, and whose they are.

![Copy readiness](images/07-copy-readiness.png)

## 3. "This table is 30 GB and has 4 GB of data. What is the rest?"
**Before:** "indexes", and that is where the conversation ends.
**With Table size:** select the table, choose **Indexes**.
**You leave with:** every index with its size, its key and its owner, including the ones that exist only in the database.

![Indexes of a table](images/09-indexes.png)

## 4. "Are we paying for the same index twice?"
**Before:** a DBA comparing index definitions by hand.
**With Table size:** open the index findings from the workspace.
**You leave with:** pairs of "this index repeats that one", with sizes and who can act. It is a candidate list to verify, not an order to delete.

## 5. "We need to open a ticket with Microsoft about storage"
**Before:** "our database is big, please help".
**With Table size:** filter indexes by owner **Database only** and take the findings where the acting party is Microsoft support.
**You leave with:** named tables, named indexes and sizes. That is a request someone can answer.

## 6. "The partner added something last year and the database has grown since"
**Before:** an argument.
**With Table size:** the **Publisher** of each table and the **Owner** of each index come from the application metadata.
**You leave with:** what belongs to Microsoft, what belongs to which model, and what belongs to nobody. A factual agenda for the next call with the partner.

## 7. "Management asks what the plan for capacity is"
**Before:** a spreadsheet built once and never updated.
**With Table size:** scheduled captures, the daily size series and the workspace.
**You leave with:** today's size, the growth over the last months and the largest contributors, on one page you can open in the meeting.

---

Have a situation that is not here? [Open an issue](https://github.com/vglu/SIMSAxTSizeSite/issues). That is how the [roadmap](../ROADMAP.md) gets its order.
