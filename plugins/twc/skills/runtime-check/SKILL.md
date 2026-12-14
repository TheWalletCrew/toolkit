---
name: runtime-check
description: 'Check that nothing is failing on a Wallet Crew tenant: recurring errors, failing routes, failed imports and obsolete-feature notices over the last days, and whether a recent configuration change explains them. Use for "what failed last week", "any errors on this tenant", "is it healthy".'
---

# runtime-check

Checks what is failing on one Wallet Crew tenant right now and points to the likely cause. Read-only: it changes nothing. Logs can hold customer data: quote only what a finding needs.

## Steps

1. Choose the tenant. List the tenants with `twc_tenants_list`. A tenant id comes only from that list, never from a name the user gives. Work on production and say so.
2. Fix the window: the previous 7 days unless the user gives another. Telemetry lags a few minutes, so widen the window before concluding that an event did not happen.
3. Read the tables and columns once with `twc_insights_schema_get`, and adapt every query to what it returns. Never guess a column.
4. Run the checks below with `twc_insights_query`. Bound every query by time, summarize instead of listing rows, and pass any value supplied by the user as a query parameter.
5. Answer with a count per status, then each finding ranked by how often it happens: what, how many times, first and last seen, the likely cause and what to do.

## Checks

- Recurring errors: query the logs over the window for errors, grouped by category, with the count, the first and last time seen and one sample message. Failed for each group, most frequent first. For the top groups, follow one occurrence from start to end through its operation id, and say whether it is new this week by comparing with the 7 days before.
- Obsolete notices: the same query for warnings. These report retired features and missing settings. Warning for each group, listed as clean-up below the errors.
- Failing routes: query the requests over the window, grouped by route, with the total, the failures and the most common result codes, keeping routes that failed. Failed for a route whose failures are a notable share of its requests or that spikes, warning otherwise. A client error caused by bad input is noise unless it spikes.
- Failed imports: query the events for failed imports and group them. Failed for each group. The import check explains the files.
- Recent changes: for each error group, read the configuration history around the first time it was seen with `twc_config_history_list`, then compare the files the error depends on with `twc_config_files_diff`. Warning, naming the change with its date, author and files, when one lands just before the first occurrence.

## Fixing

Only when asked. Propose the smallest correction, not a blind revert: a revert also undoes the other edits of the same change. The tenant configuration is changed in the admin console: say which file and what to change. Then run the checks again and list what remains.
