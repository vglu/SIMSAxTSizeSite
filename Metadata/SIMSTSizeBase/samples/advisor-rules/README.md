# Sample advisor rules

`size-sample-rules.json` holds four rules for the table size advisor. Each one names tables, limits and a clean up.

## Load the file
1. Open Advisor rules and select **Load rules from file**. You need the privilege "Load advisor rules from a file", which the table size administrator role has and the analyst role does not.
2. Upload the file and read the preview. One row with an error stops the whole file, and nothing is written.
3. Select OK, then evaluate the Size module. Rules you turned off and values you changed are kept in later loads.

## Format
The file is a JSON array, at most 256 KB, for one module. Every value is a text in quotes; flags are "1" or "0".
- A rule row has the fields of the sample. `RuleId` is a namespace of 2 to 6 upper-case letters, a period and a name, at most 20 characters. `SIMS` is reserved.
- A row with `"Row": "Setting"` gives one setting of a rule of the same file.
- Texts are English text or the ID of an installed label. `WhereMenuItem` is an installed menu item or empty.
- `"Retired": "1"` with a higher `Version` withdraws a rule. `"Supersedes": "SZ-05"` turns a product rule off, only when the administrator allows it in the dialog. Tables dismissed under the product rule stay dismissed, and limits changed on it pass to the new rule.

## Add or change a rule
Copy a rule with its settings, give it your own `RuleId` and edit it. Raise `Version` with every change; a file with the same version changes nothing. Name every setting again: a setting missing from a higher version is removed, with the value entered on the page. A file whose higher version of a rule names no setting at all is refused.
- `TableSize`: `Pattern` (`Prefix:` or `Suffix:` and a part of the table name, several with semicolons; any other word is refused), `MinGB`, `MinRows` (0 is not checked), `EffectIsUpTo`.
- `CopyKeepsTable`: `MinGB`, `MinRows`, `TruncatedGroups`.
- Every rule: `SucceedsRule` (unit `Text`, the ID of an older rule of the module in `TextValue`) keeps the tables dismissed under that rule dismissed and gives a new rule its switch, its visibility and the limits changed on it. `ConfirmShare` is the percent of the expected size that must be gone before a clean up marked as done is verified; without it the limit is 50.

## What needs code
A new kind of check is an evaluator class in a model. To ship rules inside a model, copy the three files of `aot`: the class, the resource and its JSON. Such rules load by themselves and never replace a product rule.
