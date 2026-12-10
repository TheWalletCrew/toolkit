---
name: runtime
applies: always
group: runtime
files:
calls: twc_insights_schema_get, twc_insights_query, twc_config_history_list, twc_config_files_diff
---

# Ruleset: Runtime health

> Verifies that nothing is failing on the tenant right now: error logs, failing requests, failed imports and obsolete-API notices over a window, the previous 7 days unless the user gives one. Telemetry lags a few minutes, and a 4xx from bad client input is noise unless it spikes.

Call `twc_insights_schema_get` once per session and adapt column names to what it returns; never guess a column. Customer data in logs: quote only what the diagnosis needs.

## Rules

| ID | Name | Description | How to verify | Type |
|----|------|-------------|---------------|------|
| RUN-1 | No recurring error in the logs | Errors in the logs are failures somebody sees. | `Logs \| where Timestamp > ago(7d) \| where SeverityLevel >= 3 \| summarize Count = count(), FirstSeen = min(Timestamp), LastSeen = max(Timestamp), Sample = any(Message), Operation = any(OperationId) by CategoryName \| order by Count desc` through `twc_insights_query`. Mark `FAILED` for each group, ranked by count. For the top groups, trace one occurrence end to end (`Logs \| where OperationId == operationId \| order by Timestamp asc`, with `operationId` as a query parameter) and say whether it is new this week by comparing with the 7 days before. | automated |
| RUN-2 | No obsolete-API notice | Level 2 logs carry the notices of deprecated runtime names and missing keys. | Same query with `SeverityLevel == 2`. Mark `WARNING` for each group (obsolete secrets module, legacy `runtime.scriptable.customerProvider.*`, missing keys of an image service) and report them as clean-up, below the errors. | automated |
| RUN-3 | Requests do not fail | A route failing for holders is the most visible defect. | `Requests \| where Timestamp > ago(7d) \| summarize Count = count(), Failures = countif(Success == false), ResultCodes = make_set(ResultCode, 5) by Name \| where Failures > 0 \| order by Failures desc \| take 50`. Mark `FAILED` for a route whose failures are a notable share of its requests or spike, and `WARNING` otherwise. | automated |
| RUN-4 | No failed import event | An import that failed lost rows. | `Events \| where Timestamp > ago(7d) \| where Name == "Import:Failed" \| summarize Count = count(), LastSeen = max(Timestamp) by Data = tostring(EventData)`. Mark `FAILED` for each group. See the `sftp` ruleset for the files. | automated |
| RUN-5 | Errors do not follow a configuration change | A configuration change just before the first occurrence of an error is the most likely cause. | For each RUN-1 group, use `twc_config_history_list` around its `FirstSeen`, then `twc_config_files_diff` on the files the error depends on. Mark `WARNING` and name the change (date, author, files) when one lands just before it. | automated |
