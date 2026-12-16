# Table size: what leaves your environment

The add-on stores its data in your own database. It communicates with one server: the address in Table size parameters, Portal URL. The default is https://tsize.sims-service.com/ .

## When the server is contacted
Installation and database synchronization do not contact it, and the add-on does not schedule any job that does.

Without an API key (downloads only, no data about your tables is sent):
- **Refresh recommendations from portal**, run by a user or by a batch job you schedule. It requests the public recommendations feed. The only extra value sent is the version tag of the feed you already have.
- **Test connection**, and the same test when you confirm the environment. It requests the same address and reads only the status.

With an API key and a confirmed environment:
- **Send size snapshot to portal**, run by a user or by a batch job you schedule.
- **Send daily series to portal**, run by a user, a batch job, or the "Send to portal when finished" option of the daily series rebuild. It also needs **Send daily series** turned on, which is off by default.

Like any web server, the portal can see the network address your requests come from.

## What is sent
| Send | Content |
|---|---|
| Both | API key, which identifies your project on the portal |
| Snapshot | Capture time, snapshot label, part number and count. Per table: name, row count, data, index and total size in MB, and age of the oldest record in months when known |
| Daily series | Per table and day: name, date, row count, data, index and total size, whether the value was measured or interpolated, and the interpolation method |

Table names include your custom and third-party tables, and names outside the dbo schema carry the schema. Table names can reveal which solutions you use. To keep a table out, mark it **Exclude from capture**. The add-on does not send table contents, user names or company data.

## What is received
The recommendations feed: table groups, recommendations with steps and risk notes, and links to their sources. **Open on portal** and **Open source** open a link in the user's own browser.

## Safeguards
- The address must use https (http is accepted only for the local machine).
- The API key is stored encrypted and is not shown again.
- Sending stops if the environment or the portal address changes (for example after a database copy) until you confirm again, and enter the key again when asked.
- Sends, downloads and connection tests are recorded in the Table size send log.

## How to turn it off
- **Stop sending:** remove the API key in Table size parameters, and remove any scheduled send jobs.
- **Stop all contact:** remove the API key, then empty **Portal URL**. Refresh and test then refuse to run.
- **After every deployment or update:** an emptied Portal URL stays empty. Only a new parameters record starts with the default.
