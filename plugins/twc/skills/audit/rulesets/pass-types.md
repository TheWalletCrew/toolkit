---
name: pass-types
applies: always
group: scripts
files: server/passes/, locales/passes/, server/extensions.yml, server/scripts/
calls: twc_pass_types_list, twc_pass_types_get, twc_config_test
---

# Ruleset: Pass templates and data providers

> Verifies that each pass template reads only variables its data providers declare, that the providers are declared and used, and that the template has usable preview data. A "template" is a pass type, `server/passes/<name>.yml`, read with `twc_pass_types_get` (configuration, `dataProviders`, `previewData`, and `data`: the variables the providers declare).

Reads are the Liquid variable paths in every string of the template (Apple and Google sections, locales it references): `{{ path | filter }}`, `{% if path %}`, `{% for x in path %}`. Leave out what the renderer supplies (`tenant`, `now`, `culture`…) and what the template defines itself (loop variables, `assign`, `capture`). Declared variables are the paths in `data`, plus identifiers as `id.<key>`. The admin computes its preview warnings in the browser and no tool returns them, so rebuild them this way.
 th
## Rules

| ID | Name | Description | How to verify | Type |
|----|------|-------------|---------------|------|
| PT-1 | Every variable read is declared | A read of a variable no data provider declares is flagged in the admin preview and often renders empty. | For each pass type, compare its reads with its declared variables. Mark `WARNING` for each undeclared read. The usual fixes are a typo in the path, a provider missing from `dataProviders`, or a script provider whose `Describe()` lacks the field. | automated |
| PT-2 | No short variable name | A variable read by its short key instead of its namespaced path (`{{key}}` for `{{group.key}}`) is ambiguous and flagged by the admin. | Mark `WARNING` for each read that matches a declared variable only by its last segment, and report the namespaced path to use. | automated |
| PT-3 | Script providers write the keys templates read | A template reading `{{loyalty.points}}` from a script that writes `loyaltyPoints` renders the `default` forever, silently. A script without `Describe()` hides such a mismatch because all its variables show as undeclared. | For each read served by a script provider, open the script and check its `Fill` or mapping method writes that exact key. Mark `FAILED` for each mismatch. Do this check first for scripts without `Describe()`. | automated |
| PT-4 | Data providers are well declared | Each `dataProviders` entry needs a `provider`; a `script` entry needs a `scriptId` naming an existing script; the provider name must exist; a script namespace must not be a platform group, not be shared by two scripts, and be a valid Liquid identifier. | Use the "Pass data providers" errors of the `twc_config_test` result (`<file>: dataProviders[<i>].<member>: <message>`). Mark `FAILED` for each. | automated |
| PT-5 | Every declared provider is read | A provider none of whose fields or identifiers is read by any template of the pass type runs for nothing. A script registering a provider that no pass type declares is dead. | For each declared provider, take its fields from `data` or the script's `Describe()`. Mark `WARNING` for a provider with no read, and for a script provider declared nowhere. Removing a provider stops `Fill`: ask the human to confirm nothing outside templates (automations, emails, scripts) reads its data. | automated |
| PT-6 | No leftover in templates | Test content shipped on a real pass. | Mark `WARNING` for metadata or fields named `debug` or `test`, placeholder text (`[lien]`, an unfinished-work marker, `...`, `lorem`), and a value repeated by mistake in one field. | automated |
| PT-7 | The barcode carries a per-holder value | A barcode identical on every pass, or built only from platform store data (`data.store.*`), identifies nobody. | Mark `FAILED` for a barcode with no Liquid variable or reading only `data.store.*`. A fixed prefix followed by a provider variable is a normal pattern: do not report it, and ask the human when unsure. | automated |
| PT-8 | Templates have no validation error | Liquid and schema errors break the template. | Use the `twc_config_test` result: mark `FAILED` for each "Liquid syntax validation of passes values" or "Schema validation" error on a `server/passes/` file. | automated |
| PT-9 | Preview data covers the template | `previewData` is the list of sample sets the editor renders the template with; nothing reaches a device. One `custom` set must hold a realistic value for every read, exactly one set is `isDefault: true`, and further sets cover the branches (empty or zero values, each tier or state a `{% if %}` distinguishes, a long value that tests truncation). A `custom` set holds invented values only; a real holder's data belongs in a `type: real` set with a `passId`. | Mark `WARNING` for a pass type with no `previewData`, no or several default sets, a read missing from the custom set, or what looks like a real holder's data in a `custom` set. | automated |
| PT-10 | Providers describe their fields | `Describe()` declares what a script writes so the admin lists the variables before any pass is issued. Only `fields` is read for an extension's custom mapping; `namespace` and `identifiers` are ignored there. | Mark `WARNING` for a script provider or custom mapping without `Describe()`, and `FAILED` for one declaring a field its method never writes. See SCRIPT-15. | automated |

## Fixing

Read only when the user asks to fix findings; workers ignore this section. Local files go under `twc-config/{environment}/{tenantId}/…` (no MCP tool writes raw configuration files). Writes through MCP: qa first, preview, explicit yes.

### Fix

| Finding                                                   | Fix                                                                                  |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Undeclared read                                           | correct the path; or add the provider to `dataProviders`; or add the field to the script's `Describe()` |
| Short name                                                | replace it with the namespaced path everywhere in the template                       |
| Script writes another key than the template reads         | align the template or the script on one key                                          |
| Provider declared but never read                          | remove it from `dataProviders` once the user confirms nothing else reads it          |
| Leftover, barcode                                         | report and ask: wording and barcode values are the client's                          |

Writing a `Describe()` or fixing provider errors: see `describe.md` in the audit skill folder.

### Preview data

```yaml
previewData:
  - name: Gold member
    type: custom          # custom: values below | real: an existing pass, by passId
    isDefault: true
    data:
      crm:
        loyaltyPoints: 1250
        tier: Gold
      id:
        customerId: C-000123
  - name: Real pass
    type: real
    passId: <id from twc_passes_list>
```

Invented values only in a `custom` set, typed as declared; use `type: real` with a `passId`
(qa preferably) to show a real holder.

### Write

`twc_pass_types_upsert` (qa first, `get` then send the whole
definition back with only these changes, show the preview and wait for an explicit yes. Then run
the `pass-types` ruleset again and list the findings that remain.

### Provider errors (PT-4)

| Message                                        | Fix                                                  |
| ---------------------------------------------- | ---------------------------------------------------- |
| An entry needs a provider                      | add `provider:`                                      |
| A script entry needs the scriptId…             | add `scriptId:` naming an existing script            |
| 'X' is not an available data provider…         | use one of the names the message lists, or `script`  |
| …belongs to the platform                       | rename the script's namespace                        |
| Scripts A and B both publish under '…'         | give one of them another namespace                   |
| The namespace '…' cannot be read by a template | pick a namespace that is a valid Liquid identifier   |

Removing an unused provider stops `Fill` from running for that pass type: confirm with the user
that nothing outside templates reads its data first.

### Writes

- Pass types (`dataProviders`): `twc_pass_types_upsert` (qa first,
  whole definition, preview + confirmation).
- Scripts: no MCP write. Write the file locally under
  `twc-config/{environment}/{tenantId}/server/scripts/…` and the user applies it in the
  console; then `twc_config_test`.
