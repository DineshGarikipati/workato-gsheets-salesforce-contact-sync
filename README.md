# Google Sheets to Salesforce Contact Sync (Workato)

A Workato integration that syncs contacts from a Google Sheet into Salesforce, with validation, duplicate prevention, lookup-based data normalisation and full error reporting. Built as a technical assignment for Twenty20 Systems, November 2026.

**Walkthrough video:** https://www.loom.com/share/1549572d4b6f4f5da37bfce4d886c55a

![Architecture](docs/Architecture.png)

## The problem

Contacts were kept in a Google Sheet and copied into Salesforce by hand. That cost time, created duplicates, and let bad data (invalid emails, inconsistent phone formats, unknown states and countries) into the CRM with nobody told when a row failed.

## The solution

| Asset | Type | Purpose |
| --- | --- | --- |
| `REC-001` G Sheets to Salesforce Contact Upsert | Scheduled recipe (hourly) | Finds rows with Sync Status = Pending, calls REC-002 once per row, counts success and failure, writes a job report record, emails each failure |
| `REC-002` Sync Single Contact | Recipe function | Validates one row, finds or creates the Account, finds or creates or updates the Contact, writes the result back to the sheet, returns Success or Failed |
| `LKP` State Codes, Country Codes | Lookup tables | Normalise "California" to CA, "India" to IN; a new code is one row, not a recipe change |
| `RPT` Contact Sync Job Report | Data table | One record per run with total, success and failed counts |
| `TMPL` Contact Sync Failure Alert | Message template | HTML failure email with contact name, Source ID and error |
| `Alert_Email` | Project property | Alert recipient, no hard-coded values |

## Design decisions

- **Two recipes, not one.** A recipe function per row isolates failures (one bad row never stops the run), can be reused by other recipes, and can be tested on a single row.
- **Scheduled search instead of a new-row trigger.** Rows reset to Pending after a fix are picked up again, and half-typed rows are never processed mid-entry.
- **Validation before any Salesforce call, outside the error block.** A business rejection (bad email) is reported differently from a technical failure (API error).
- **Match keys.** Contacts are matched on Email and Accounts on Account Name: search first, create only when nothing is found, update an existing Contact with the latest values.
- **Transformations.** Name split into First and Last Name (a single word goes to Last Name, which Salesforce requires); phone reduced to digits and a leading +; state and country through lookup tables.
- **Error handling.** Salesforce and Sheets steps sit inside a Monitor block; a failed row is marked Failed with the real error text, reported and skipped, and the run carries on.

## Test results

Seven test rows, including deliberate edge cases (single-word name, invalid email, missing phone and account, a country left out of the lookup table on purpose).

**Result:** 5 synced, 2 failed as intended, each with a clear reason written back to the sheet and emailed. Re-running the same row produced no duplicate Account or Contact.

![Job report](docs/Job_report.png)

## What I would add next

- An External ID on Contact with a single Upsert step, so Salesforce itself prevents duplicates.
- Automatic retry of transient Salesforce errors (429, 5xx), capped at three attempts.
- Custom job report columns (email, Source ID) so support can find any contact's job by searching.
- Batch or Bulk API actions for large sheets, and a header check that stops the run with one alert if a column is renamed.
- A near-real-time trigger on new rows, keeping the hourly run as a catch-up.

## Repository contents

| Path | What it is |
| --- | --- |
| `docs/Design_Note.pdf` | One-page design note: approach, assumptions, trade-offs |
| `docs/*.png` | Architecture diagram, job report, lookup tables |
| `workato-export/contact_sync_export.zip` | Workato RLCM package, importable into another workspace |
| `workato-export/*.json` | The same package unzipped, so the recipe code can be read on GitHub |
| `sample-data/Twenty20_Contact_Master.xlsx` | The test data used as the source sheet |

Connections are not included in the package; each workspace supplies its own Google Sheets and Salesforce connections.

## Tools

Workato (recipes, recipe functions, lookup tables, data tables, message templates, project properties, RLCM), Salesforce Developer Edition, Google Sheets.

---

Dinesh Garikipati
