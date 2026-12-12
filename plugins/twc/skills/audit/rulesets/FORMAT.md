# Ruleset format

One Markdown file per ruleset in this folder. `FORMAT.md` is the only file here that is not a
ruleset. The format is checked automatically before anything is published.

## Header

Every ruleset starts with a front-matter block. The orchestrator reads only this block to decide
which rulesets apply and how to share the work, so keep it accurate.

```
---
name: wallet
applies: always
group: wallet
files: security.yml
calls: twc_passes_list, HTTPS calls to the tenant's pass endpoints
---
```

| Key       | Meaning                                                                                      |
| --------- | -------------------------------------------------------------------------------------------- |
| `name`    | Same as the file name without `.md`.                                                         |
| `applies` | `always`, or a condition the orchestrator can check from the tenant summary, for example `the Cegid Y2 extension is enabled`. |
| `group`   | Rulesets with the same group run in the same worker. Group rulesets that read the same files, so those files are fetched once. |
| `files`   | Configuration files the rules read, comma separated: an exact path, a `*` glob, or a prefix ending in `/`. Empty when the rules read none. |
| `calls`   | Other tools or requests the rules use, comma separated. Informational.                       |

List every file the rules read in `files`. A small file read by several groups is fine; large
files shared by several rulesets belong in one group. A file missing from `files` is not fetched.

## Rules

After a title and a one-line summary, a `## Rules` section holds one table:

| ID | Name | Description | How to verify | Type |
| -- | ---- | ----------- | ------------- | ---- |

- `ID` is a short prefix plus a number (`WAL-4`). IDs are unique in the file, in numeric order, and
  stable: never renumber, never reuse the ID of a removed rule.
- `Type` is `automated` or `manual`. An automated rule may end with a question for the human; the
  question is asked in the single manual questionnaire after the sweep.
- `How to verify` names the exact file, key and expected value, and the status for each outcome.
  Prefer values that can be compared mechanically over judgement.

## Fixing section

A ruleset may end with a `## Fixing` section: how to correct its findings. The orchestrator reads it only when the
user asks to fix; workers ignore it. Keep it next to the rules it belongs to, so a rule and its fix change in one file.

## Adding a rule

1. Pick the ruleset whose subject matches, or create one (new file with the header above).
2. Append a row with the next free ID.
3. If the rule reads a file the header does not list, add it to `files`.
4. Describe the check so someone who has never seen the incident can run it.
5. Rules are published: never put a customer or tenant name, an internal host or an internal identifier in a rule.

## Status vocabulary

Use only these values, with this exact casing:

- `PASS`: requirement met.
- `FAILED`: mandatory requirement not met.
- `WARNING`: suspicious but allowed; needs awareness or confirmation.
- `INFORMATIONAL`: no action required, including when a rule does not apply.
- `BLOCKED`: the check could not run because of an error or missing access.
- `SKIP`: the user explicitly skipped the check.

Rules name the applicable status explicitly instead of "true", "false" or "not applicable". A rule that cannot apply to this tenant (a cross-language rule on a tenant with one language, a script rule when there is nothing to check) is `INFORMATIONAL`, never `SKIP`.

## Environment mapping

- `prod`: the production admin console.
- `qa`: the pre-production admin console.
- `staging` and `test` are treated as `qa`.

## Admin URL pattern

`{adminBaseUrl}/tenant/<tenantId>/<settings-path>`, for example
`{adminBaseUrl}/tenant/<tenantId>/settings/wallet-providers/apple`. `{adminBaseUrl}` is the address of
the admin console of the environment: ask the user for it once, then reuse it.
