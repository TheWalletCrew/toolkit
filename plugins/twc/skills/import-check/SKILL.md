---
name: import-check
description: 'Check the file imports of a Wallet Crew tenant: stuck or failed files, refused rows, unmatched rows, format changes and files that stopped arriving. Reports pass, warning or failed per check. Use for "why did the import fail", "check the imports", "are files still arriving".'
---

# import-check

Checks the file imports of one Wallet Crew tenant and explains what went wrong. Read-only: it changes nothing. Imported files hold customer data: quote only what a finding needs, and mask it.

## Steps

1. Choose the tenant. List the tenants with `twc_tenants_list`. A tenant id comes only from that list, never from a name the user gives. Work on production and say so.
2. List the files with `twc_sftp_files_list`, with no status filter, and follow the next page until every file is listed. If the tenant has file imports switched off, mark every check informational and stop.
3. For the files that need it, read the import log with `twc_sftp_import_log_get`. Logs are kept for 90 days: for an older file, judge only from its name, type and status.
4. Run the checks below and answer with a count per status, then each warning or failure with what was found and what to do.

## Checks

- Stuck files: failed for each pending file that has waited more than a few hours, because the import is blocked.
- Failed files: failed for each file in error, with the reason given in its log.
- Files keep arriving: infer the usual rhythm, daily or weekly, from the file dates. Warn when the last activity is clearly older than that rhythm, because the sending side probably stopped.
- Refused rows: for each file of the last 30 days, compare the refused rows with the total rows. Warn above 5 percent, failed above 50 percent. Group the refusals by reason across files, because refused rows are customers or passes that were silently not updated.
- Unmatched rows: warn for each file where more than 5 percent of rows match no pass or customer.
- Same format: compare each file with the previous ones. Warn when columns are ignored, or when the row count or the size jumps or drops, because the client probably changed the file. To show the cause, read the header and one offending line with `twc_sftp_files_read`, masked. This needs the file read permission on the tenant.
- Per-pass failures: failed for each file where some passes failed to update, and report the errors given for those passes.
- Real imports only: warn for each file of an unexpected type, such as a spreadsheet dropped where a CSV is imported, and for manual test files left in the inbox.

## Fixing

Only when asked. Imports are fixed on the sending side or in the admin console: say which file or column to correct and what to change. Then run the checks again and list what remains.
