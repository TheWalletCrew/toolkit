---
name: scheduler
applies: always
group: tenant
files:
calls: twc_automations_list, twc_automations_get, twc_automations_executions_list, twc_config_history_list, twc_insights_query, twc_benefit_templates_list, twc_pass_types_list, twc_themes_list, twc_config_files_list
---

# Ruleset: Scheduler

> Verifies that automated tasks are configured, enabled, and set to fire at the correct times for the client's requirements.

When the tenant has no automation, mark every rule `INFORMATIONAL`.

## Rules

| ID | Name | Description | How to verify | Type |
|----|------|-------------|---------------|------|
| SCH-2 | All required tasks are enabled | No required task should have `isEnabled` set to false. | Use `twc_automations_list`. Mark `WARNING` for each disabled task that is still due to run (a future `triggerDetails.runAt`, or a recurrence or event trigger) and ask the human to confirm it is intentional; mark `FAILED` only when the human says it is not. A disabled one-shot whose date has passed is `INFORMATIONAL`. | automated |
| SCH-3 | No fixedDate tasks are in the past | A `fixedDate` trigger in the past will never fire again. | Use `twc_automations_list`, following `nextCursor` until every automation is listed. For any task with `triggerType` `fixedDate`, check whether `triggerDetails.runAt` is in the past (the `triggerSummary` also says so). Mark `WARNING` and list each enabled fixedDate task that has already passed: it cannot fire again, and finished one-shots can usually be deleted. | automated |
| SCH-4 | Recurrence triggers are in UTC and correct | Cron expressions are evaluated in UTC. The configured times must match the client's intended local time when adjusted for their timezone. | Use `twc_automations_list`. Display each recurrence task's cron expression alongside its human-readable description. Ask the human to confirm the firing times are correct for the client's timezone. | manual |
| SCH-5 | No automation fails repeatedly | An automation whose last attempts all fail does nothing useful and may retry forever. | Use `twc_automations_executions_list` without `automationId` (every attempt of the last 90 days, following `nextCursor`). Group attempts by `correlationId`: an occurrence fails when its last attempt has `success` false (`null` means postponed, not failed). Mark `FAILED` for an enabled automation whose last 3 occurrences all failed, `WARNING` when some failed. Report failure rate and last success. To read the cause, query Logs with the `correlationId` through `twc_insights_query`. | automated |
| SCH-6 | Enabled automations actually run | An enabled automation that never fires is silently broken. | Use `twc_automations_list` and `twc_automations_executions_list`. Mark `WARNING` for an enabled automation with no attempt in a window where its trigger (`triggerSummary`) should have fired. | automated |
| SCH-7 | Automations point to things that exist | A settings value naming a benefit template, pass type, theme or script that was deleted makes every run fail. | Use `twc_automations_get` for each automation, then compare the references in its settings with `twc_benefit_templates_list`, `twc_pass_types_list`, `twc_themes_list` and `twc_config_files_list` on `server/scripts/`. Mark `FAILED` for each reference absent from its catalogue. | automated |
| SCH-8 | No test automation left running | A recurring test or debug automation calling an external system costs a call on every run for nothing. | Use `twc_automations_list`. Mark `WARNING` for an enabled recurring automation whose name or id suggests test, debug or bat and whose type calls an external system (a scriptable type counts as calling an external system: name its script so the human can check it). | automated |
| SCH-9 | No duplicate or unlabelled automation | Two enabled automations with the same type, trigger and settings run twice; one without a `displayName` has no known purpose. | Use `twc_automations_list` and `twc_automations_get`. Mark `WARNING` for each duplicate pair and for each automation with no `displayName`. | automated |
| SCH-10 | Disabled automations are not forgotten | A disabled automation untouched for months is probably obsolete. | Use `twc_automations_list` and `twc_config_history_list` with `paths` `["server/scheduler.yml"]`. Mark `INFORMATIONAL` for each disabled automation whose last change is older than 90 days, and propose deleting it after the human confirms. | automated |

## Fixing

Read only when the user asks to fix findings; workers ignore this section. Local files go under `twc-config/{environment}/{tenantId}/…` (no MCP tool writes raw configuration files). Writes through MCP: qa first, preview, explicit yes.

### Fix

Only on request, (qa first, preview, explicit yes):
- pause: `twc_automations_update` with `isEnabled=false` (keeps it, reversible);
- fix a reference: `twc_automations_update` with the whole `settings` corrected;
- delete: `twc_automations_delete`, only for an automation the user confirms is obsolete, and
  propose pausing first. An enabled one-shot in the past can be deleted, or disabled to keep it
  as a model.

### Answer

A table: automation · type · enabled · last success · failure rate · finding · proposed fix.
Most impactful first (failing and enabled before disabled).
