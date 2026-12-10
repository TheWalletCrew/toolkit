---
name: general
applies: always
group: tenant
files: server/account.yml
calls: twc_tenants_get, twc_config_files_list, twc_pass_types_list, twc_pass_types_get
---

# Ruleset: General Tenant Readiness

> Verifies common baseline readiness for any tenant before go-live work proceeds.

## Rules

| ID | Name | Description | How to verify | Type |
|----|------|-------------|---------------|------|
| GEN-1 | Tenant identifier matches configuration | Every configuration response must belong to the tenant requested at session start. | Call `twc_tenants_get` with the tenant provided by the user and read `identity.tenantId`. Mark `FAILED` if it is missing or is not exactly the requested tenant identifier. Mark `PASS` otherwise. | automated |
| GEN-2 | Tenant slug format is sane | Tenant identifier should be stable and URL-safe to avoid downstream routing and tooling issues. | Use the tenant identifier verified by GEN-1 and validate it against a conservative slug pattern: lowercase letters, digits, and hyphens only. Mark `WARNING` if it contains uppercase, spaces, or special characters. | automated |
| GEN-3 | Configuration validation has no errors | A tenant configuration must pass platform validation before any go-live decision. | Run `twc_config_test`. Mark `PASS` only if `isValid` is true and the returned `errors` list is empty. Mark `FAILED` if any validation error is returned, or if the call fails because its response is too large (more errors than one response holds): say so in the notes. | automated |
| GEN-4 | Tenant status target is active | The expected operational status is `active`. | Use `twc_tenants_get` and read `lifecycle.status`. Mark `FAILED` if it is missing or unknown. Mark `PASS` if `status` is `active`. For any other known status value (`onboarding`, `disabled`, etc.), mark `WARNING` and include the current value. | automated |
| GEN-5 | Tenant purpose matches current environment | Purpose must align with the environment selected for the current session. | Determine the expected purpose automatically from the selected MCP environment: `prod` requires `lifecycle.purpose = production`, while `qa` requires `lifecycle.purpose = test`. Read `lifecycle.purpose` with `twc_tenants_get`. Mark `FAILED` if it is missing or unknown. Mark `PASS` only when it exactly matches the expected value; otherwise mark `WARNING` and include the environment, expected purpose, and actual purpose. | automated |
| GEN-6 | No certificate or key stored as a configuration file | A signing certificate or private key kept as a plain configuration file is readable by everyone with access to the configuration. | Use `twc_config_files_list` with prefix `server/assets/`. Mark `WARNING` for each `.p8`, `.p12` or `.pfx` file, and check that its name matches the tenant. | automated |
| GEN-7 | Scripts match the enabled extensions | A script named after an extension that is not enabled is either dead or wired somewhere else. | Use `twc_tenants_get` (`integrations.enabledExtensions`) and `twc_config_files_list` on `server/scripts/`. For each script named after a disabled extension, check `server/account.yml` and the pass types' `dataProviders` before calling it unused: a tenant script can be wired there without any extension. Mark `INFORMATIONAL` for each one that is not referenced. | automated |
