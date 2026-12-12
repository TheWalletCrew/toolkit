---
name: audit
description: Audit a Wallet Crew tenant against the rulesets (security and access, media, SFTP imports, runtime errors), report PASS, FAILED or WARNING per rule, help fix the findings, or add a rule after an incident. Use for "audit this tenant", "is it ready to go live", "what is wrong with this tenant", "who has access", "check the translations", "fix the findings", "add a rule".
---

# audit

Runs the rulesets in `rulesets/` against one tenant. Format: `rulesets/FORMAT.md`. Rulesets with the
same `group` run in one worker so shared files are fetched once; groups run in parallel.

## 1. Scope

Settle two things, asking only for what is missing: the **tenant** (its id comes from
`twc_tenants_list`, never from a name), and the **rulesets** (all, or a list).
The plugin provides the `twc-mcp-prod` server: work on `prod`, read-only unless the user asks for a fix,
and name the environment in every answer.

## 2. Common data: one parallel batch

`twc_tenants_get`, `twc_config_test`, and one search for the header lines `name:`, `applies:`,
`group:`, `files:`, `calls:` across `rulesets/*.md`. If `twc_config_test` fails because it has too
many errors to return, record the configuration test as `FAILED` and carry on.

## 3. Select

Keep the rulesets asked for, or all. Drop those whose `applies` is false for this tenant and list
them as not applicable.

## 4. Run one worker per group

In one message, start one `rules-worker` per group with: tenant id, environment, the paths of its
rulesets, today's date, and the common data (the summary and the test result, not file contents).
Without workers, run the groups yourself one after another.

## 5. Manual questions: one message

List every manual rule and every question an automated rule raised, numbered: ID and name, the
exact URL or action, and `Options: pass | fail | skip`. Wait for one reply. Unanswered rules are
`BLOCKED`; `skip all` marks the rest `SKIP`.

## 6. Report

Answer with: tenant, environment, date; a count per status; **READY** when nothing is `FAILED` or `BLOCKED` and a rule ran, else
**NOT READY**; the `FAILED` and `WARNING` rules with the value found next to the value expected and the
fix. A check that cannot run is `BLOCKED` with the error. Personal data (emails) only where needed.

Then write the **report** as one self-contained page, following `report-layout.md`, from the merged results (answers from step 5 go into the results, manual rules included; the manual list keeps only what is still unanswered). Save it in a local folder named twc-reports, named after the tenant and the date. Several tenants audited together make one comparison report, named after the date. Tell the
user where it is. The file is self-contained; do not publish it anywhere unless asked.

## 7. Fix

Only when asked. Read the `## Fixing` section of each ruleset with findings. Writes through MCP:
`get` then send the whole definition back for pass types, show the preview and wait for an
explicit yes. Then run the ruleset again and list what remains.

## Add a rule

After an incident: follow "Adding a rule" in `FORMAT.md` — append a row with the next free ID, update the
header if the rule reads another file, leave existing IDs alone, and show the row.
