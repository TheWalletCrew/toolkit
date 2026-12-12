---
name: sftp
applies: always
group: sftp
files:
calls: twc_sftp_files_list, twc_sftp_import_log_get, twc_sftp_files_read, twc_insights_query
---

# Ruleset: SFTP imports

> Verifies that files dropped on the tenant's SFTP inbox are processed, that imports are not losing rows, and that the format of the files has not drifted.

SFTP content is customer data: quote only what a finding needs, masked. When the `sftpEnabled` flag of `twc_sftp_files_list` is false, mark every rule `INFORMATIONAL`.

## Rules

| ID | Name | Description | How to verify | Type |
|----|------|-------------|---------------|------|
| SFTP-1 | No file is stuck | A `Pending` file that stays unprocessed means the import is blocked. | Use `twc_sftp_files_list` without a status filter, following `nextCursor`. Mark `FAILED` for each `Pending` file whose `lastModified` is older than a few hours. | automated |
| SFTP-2 | No failed file | An `Error` file was not imported. | Use `twc_sftp_files_list`, then `twc_sftp_import_log_get` for each `Error` file. Mark `FAILED` for each one and report its `failureReason`. Logs are kept 90 days: for an older file, judge only from its name, extension and status and do not call the log tool. | automated |
| SFTP-3 | Files keep arriving | A `lastActivity` much older than the usual drop rhythm means the client side stopped sending. | Use the `lastActivity` of `twc_sftp_files_list` and infer the rhythm (daily, weekly) from the file dates. Mark `WARNING` when the silence is clearly longer than the rhythm. | automated |
| SFTP-4 | Few rows are rejected | Rejected rows are customers or passes silently not updated. | Use `twc_sftp_import_log_get` for each file of the last 30 days. Compute the share of `refusedCount` in `rowCount` per file and group `refusals` by `reason` across files. Mark `WARNING` when a file refuses more than 5% of its rows, `FAILED` when more than 50%. | automated |
| SFTP-5 | Few rows are unmatched | Unmatched rows name a pass or customer that does not exist. | Use `twc_sftp_import_log_get`. Mark `WARNING` for each file with `noMatchCount` above 5% of `rowCount`. | automated |
| SFTP-6 | Files keep the same format | A new `ignoredColumns`, or a jump or drop in `rowCount` or `sizeInBytes`, means the client changed the file. | Compare each file with the previous ones. Mark `WARNING` for each change. To show the cause, read the header and one offending line with `twc_sftp_files_read` (needs the tenant's SFTP file-read scope), masked. | automated |
| SFTP-7 | No per-pass failure | `failedCount` counts rows whose pass update failed. | Use `twc_sftp_import_log_get`. Mark `FAILED` for each file with `failedCount` above 0 and report the errors of `passOutcomes`. | automated |
| SFTP-8 | The inbox holds only real imports | A file with an unexpected extension (a spreadsheet dropped where CSV is imported) or a manual test file (an untitled spreadsheet, "test") left in the inbox is noise or a mistake. | Use `twc_sftp_files_list`. Mark `WARNING` for each such file. | automated |

## Fixing

Read only when the user asks to fix findings; workers ignore this section. Local files go under `twc-config/<environment>/<tenantId>/` (no MCP tool writes raw configuration files). Writes through MCP: preview, explicit yes.

### Answer

The inbox summary, then a table per file of the window: date · rows · applied · unmatched ·
refused · failed · finding. Then the causes, grouped, with the fix: on the client side (file
format, identifiers) or on ours (mapping, configuration).
