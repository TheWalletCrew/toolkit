---
name: troubleshoot
description: Find out why something went wrong on a Wallet Crew tenant — it stopped working, it worked last week, errors last week, a failing automation, a failed import, a 401 or 403 — by walking errors, configuration history and telemetry down to the cause and a fix. Use for "troubleshoot", "what changed", "since when", "what failed last week", "why does X fail".
---

# troubleshoot

Start from the symptom, end at a cause and a fix. For a checklist of known problems, use `audit`.

Use the environment the user names (`prod` for a live problem; otherwise `qa` when the optional
`twc-mcp-qa` server is connected, else `prod`, and say so) and its server only. A tenant id comes only from `twc_tenants_list` of that environment, never from a name.

## 1. Pick the path

| Symptom                              | Tools, in order                                                                   |
| ------------------------------------ | --------------------------------------------------------------------------------- |
| "It stopped working", "since when"   | `twc_config_test` → `twc_config_history_list` (filter `paths`) → `twc_config_files_diff` |
| "What failed last week"              | the `runtime`, `scheduler` and `sftp` rulesets of `audit`, then §3                |
| Volumes, trends, did X happen        | `twc_insights_schema_get` once → `twc_insights_query` (time-bound, `summarize`)   |
| An automation did not run            | `twc_automations_list` (`enabledOnly=false`) → `twc_automations_executions_list`  |
| An SFTP import                       | `twc_sftp_files_list` → `twc_sftp_import_log_get` → `twc_sftp_files_read`          |
| 401 / 403                            | `twc_security_api_keys_list` or `_users_list` → `_roles_list` → `_permissions_list` |
| One holder's pass                    | `twc_passes_get`, then `twc_passes_preview` to show it (max three per answer)     |

Telemetry lags a few minutes: widen the window before concluding an event did not happen.
Passes, SFTP rows and logs hold customer data: quote only what the diagnosis needs.

## 2. Find the change

1. Bound the time: when it last worked, when it was first seen broken. Find the first occurrence
   in telemetry instead of trusting memory: `Logs` (`SeverityLevel >= 3`) or `Requests`
   (`Success == false`), `summarize First = min(Timestamp)`, over a wider window than the estimate.
2. `twc_config_history_list` (page until before the window) and `twc_config_test` now. Keep the
   changes between "last worked" and "first broken". `isApiKey=true` is usually a deployment
   pipeline. Narrow with `paths` (exact, no globs): pass type `server/passes/{name}.yml`, script
   `server/scripts/{file}.js`, automation `server/scheduler.yml`, access `security.yml`,
   extensions `server/extensions.yml`, texts `locales/{folder}/{lang}.yml`.
3. `twc_config_files_diff` per candidate, `fromDate` just before the change's `date`, `toDate` its
   `date`. `truncated=true`: the line counts still cover the whole file; read the rest with
   `twc_config_files_get` at both dates.

The culprit touches what the symptom depends on and lands just before the first occurrence. If
none does, say so: the cause may be outside the configuration (data, client system, platform
release): read the Requests and Logs of the first occurrence.

## 3. Trace an error

- Group the same error across sources (a failing script shows in Logs, Requests and automations).
- Trace one occurrence end to end:
  `Logs | where Timestamp > ago(7d) | where OperationId == operationId | order by Timestamp asc`
  (supply `operationId` as a query parameter).
- New or recurring: compare with the 7 days before.
- Adapt column names to `twc_insights_schema_get`; never guess a column.

## 4. Fix

Propose the smallest correction, not a blind revert: a revert also undoes the other edits of the
same change. Pass types: `twc_pass_types_upsert` (the write rules of `audit` (§7)). Other files: the corrected
file locally under `twc-config/{environment}/{tenantId}/…`, to apply in the console. The old
version is `twc_config_files_get` with `date` before the change. Known causes have a fix guide in
the `## Fixing` section of each ruleset.

## Answer

Environment, tenant, window. Symptom · first occurrence · the change (date, author, files) · the
diff lines that cause it · the fix; or, for a week of errors, a table: error group · count ·
first/last seen · impact · likely cause · fix, most impactful first, obsolete-API notices in their
own "to clean up" group. If uncertain, the two or three candidates ranked, with why.
