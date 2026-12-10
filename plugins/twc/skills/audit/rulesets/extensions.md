---
name: extensions
applies: always
group: extensions
files: server/*.yml
calls: twc_tenants_get, twc_config_files_list
---

# Ruleset: Extensions & Integrations

> Verifies that the correct third-party extensions are enabled, that no unexpected integrations are active, and that each enabled extension has its configuration file present.

## Rules

| ID | Name | Description | How to verify | Type |
|----|------|-------------|---------------|------|
| EXT-1 | Enabled extensions are listed and confirmed | The set of enabled extensions must match what was agreed with the client. | Use `twc_tenants_get` to display all enabled extensions. Ask the human to confirm the list is complete and contains no unexpected entries. | manual |
| EXT-2 | Each enabled extension has a configuration file | Every enabled extension should have a corresponding settings file in `server/`. | Use `twc_config_files_list` with prefix `server/` and cross-reference with the extension names from `twc_tenants_get`. Settings file names can differ from extension names, and some extensions need no settings file. Mark `WARNING` and report any enabled extension without a matching file, and ask the human to confirm it needs none. | automated |
| EXT-3 | No test or placeholder API credentials | Extension configuration files must not contain test, sandbox, or placeholder credential values. | Use `twc_config_files_get` with prefix `server/`, ignoring `server/passes/`, `server/stripo/` and `server/data/`. Look only at the values of keys that hold credentials (names containing `key`, `token`, `secret`, `password`, `appId` or `clientId`) for strings like `test_`, `sandbox`, `REPLACE_ME`, an unfinished-work marker, or `xxxx`. Mark `WARNING` and flag any suspicious values for human review, without repeating the value. | automated |