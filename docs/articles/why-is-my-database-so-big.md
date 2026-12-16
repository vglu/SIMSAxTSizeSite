# Why is my Dynamics 365 Finance and Operations database so big?

Every administrator of Finance and Operations gets this question sooner or later. It usually comes from someone who pays for storage, and it usually comes with a deadline.

The uncomfortable part is that the honest first answer is "I don't know yet". The system that runs your company's finances will tell you the balance of any ledger account on any date, and it will not tell you which of its own tables doubled since March.

## Three questions hide inside one

**What is big?** This one is answerable today. SQL Server knows the size of every table. In a cloud environment, though, the person asking often has no convenient way to look.

**What is growing?** This one is not answerable after the fact. The database keeps no history of its own size. If nobody wrote the numbers down last month, last month is gone. That is why the most valuable thing you can do about database growth is boring: start recording sizes now, before you need them.

**What can we do about it?** This is where most conversations go wrong, because "big" and "removable" are different properties. Your largest table may be your general ledger. Nobody is going to clean that up on a Friday.

## A better order of work

1. **Record.** One measurement a day per table is enough. After a month you have a trend; after a year you have seasonality.
2. **Split by owner.** A large Microsoft table, a large ISV table and a large table from your own extension lead to three different conversations with three different people. Mixing them produces meetings.
3. **Split data from indexes.** It is common for a table to carry several times more index than data. "The table is 30 GB" and "the table is 4 GB with 26 GB of indexes on it" are different problems.
4. **Look at what a copy keeps.** A database copy without transactions is not a small database. Plenty of large tables are not classified as transactional and travel to every sandbox.
5. **Only then look for savings.** Old batch history, data management projects nobody opened for years, tool leftovers, indexes that repeat each other. These are unglamorous and real.

## Doing it inside the system

We built [Table size](https://github.com/vglu/SIMSAxTSizeSite) to make this order of work the default. It is a free add-on that runs inside Finance and Operations, measures tables and their indexes, keeps the history, and raises findings with the evidence and the name of who can act.

![Table size workspace](../images/01-workspace.png)

It does not delete anything. A tool that answers "why is it so big" should not also have opinions about your production data at three in the morning.

If you take one thing from this article and never install anything: start writing down your table sizes this week. The question will come, and the only history you will have is the one you started before it did.

---

[Download Table size](https://github.com/vglu/SIMSAxTSizeSite/releases/latest) · [User guide](../USER-GUIDE.md) · [Product page](https://tsize.sims-service.com)
