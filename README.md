# Table size

A free add-on for Dynamics 365 Finance and Operations. It shows which tables take the space of your database, how they grow, and what you can do about it.

## What it does
- Captures the row count and the data, index and total size of the tracked tables, on demand or as a batch job you schedule.
- Keeps a history of captures: change since the previous capture, history of one table, and a daily size series. Days without a capture are interpolated and marked as such.
- Shows a workspace with database size, largest tables and, if you enter capacity and a price per GB, the cost of the capacity used above it.
- Groups tables by name pattern and lets you leave a table out of captures.
- Copy readiness: what a database copy without transactions keeps or empties, by table group.
- Raises advisor findings, for example database growth, old batch jobs, or a large table that such a copy keeps.
- Downloads cleanup recommendations from the Table size portal and matches them to your tables.
- Optionally sends table statistics to the portal (needs an API key).
- Removes old captures (400 days are kept by default).

## Network access
The portal address https://tsize.sims-service.com/ is filled in by default. Nothing is sent without an API key and your confirmation of the environment. Some actions download from the portal without a key. See [PRIVACY.md](PRIVACY.md).

## Security roles
- Table size viewer
- Table size analyst: captures, rebuilds the daily series and refreshes recommendations
- Table size administrator: parameters, table setup, send log and sending

## Models
SIMSFoundation, SIMSAdvisorBase, SIMSTSizeBase. Besides these, they need Microsoft models only. Interface language: English (en-US).

## Limits
- Growth appears after two captures. The database keeps no size history of its own.
- A recommendation is guidance. Check it, and test it in a sandbox, before you act.
- Built and run on version 10.0.49 only. A clean installation on an environment without other add-ons from the same publisher has not been verified, and neither have sandbox and production environments.
- On cloud environments some database statistics may be refused. This has not been verified on production.

Installation: [INSTALL.md](INSTALL.md).

## Licenses
| Model | License | Use | Modify | Sell |
|---|---|---|---|---|
| [SIMSTSizeBase](Metadata/SIMSTSizeBase) | [MIT](Metadata/SIMSTSizeBase/LICENSE) | yes | yes | yes |
| [SIMSFoundation](Metadata/SIMSFoundation) | [SIMS Source-Available 1.0](Metadata/SIMSFoundation/LICENSE) | yes, unmodified | no | no |
| [SIMSAdvisorBase](Metadata/SIMSAdvisorBase) | [SIMS Source-Available 1.0](Metadata/SIMSAdvisorBase/LICENSE) | yes, unmodified | no | no |

SIMSFoundation and SIMSAdvisorBase are source-available, not open source.
