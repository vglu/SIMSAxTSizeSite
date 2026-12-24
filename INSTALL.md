# Table size: installation

Platform: 10.0.49. As with any add-on, install in a sandbox first.

## Requirements
- Dynamics 365 Finance and Operations.
- The three models: SIMSFoundation, SIMSAdvisorBase, SIMSTSizeBase. Install them together.

SIMSFoundation and SIMSAdvisorBase are shared with other add-ons of the same publisher. Do not replace a newer version with an older one.

> **Cloud environments: do not apply this package alone.** The update of a self-service cloud environment overwrites what is there: models that are missing in the package are removed, and Lifecycle Services only shows a warning. If your environment has any customization or add-on, put these three models into your one combined deployable package. This package has not been applied through Lifecycle Services by us yet: use a sandbox first.

## Steps
1. Get the Table size release package.
2. Apply it to a sandbox environment with the usual deployable package process for your environment type.
3. Make sure the database synchronization has run.
4. Assign a security role: Table size viewer, analyst or administrator.
5. Under System administration, open the Table size workspace and Table size parameters. Check the Portal URL (see [PRIVACY.md](PRIVACY.md)) and the other settings.
6. Run **Capture size snapshot**. Schedule it as a batch job if you want a history: daily, with "No end date" (the default "End after: 1" runs it once).
7. Optional: run **Refresh recommendations from portal** (no key needed).
8. Optional, to send statistics: enter the API key, confirm the environment, then run or schedule a send.

## What installation creates
Database synchronization creates daily clean-up batch jobs for this environment's own data, in Waiting status. It creates no job that sends data.

## Before you remove it
Remove the scheduled batch jobs first.
