---
name: wallet
applies: always
group: wallet
files: security.yml
calls: twc_passes_list, HTTPS calls to the tenant's pass endpoints
---

# Ruleset: Wallet

> Verifies wallet provider setup, pass generation presence, pass endpoints, and unsigned-identifier risk posture.

## Rules

| ID | Name | Description | How to verify | Type |
|----|------|-------------|---------------|------|
| WAL-1 | Apple certificate is valid | Apple Wallet certificate must exist and be valid for the tenant. | Resolve the Admin base URL using the environment mapping in `rulesets/FORMAT.md`. Ask the human to open `{adminBaseUrl}/tenant/<tenantId>/settings/wallet-providers/apple` and confirm the Apple certificate is valid (not missing, not expired, no error state). | manual |
| WAL-2 | APN key is valid | Apple Push Notification key must exist and be valid for the tenant. | Resolve the Admin base URL using the environment mapping in `rulesets/FORMAT.md`. Ask the human to open `{adminBaseUrl}/tenant/<tenantId>/settings/wallet-providers/apple` and confirm the APN key is valid (not missing, not expired, no error state). | manual |
| WAL-3 | Google configuration is valid | Google Wallet configuration must be valid for the tenant. | Resolve the Admin base URL using the environment mapping in `rulesets/FORMAT.md`. Ask the human to open `{adminBaseUrl}/tenant/<tenantId>/settings/wallet-providers/google` and confirm Google configuration is valid and has no error state. | manual |
| WAL-4 | At least one pass exists | Endpoint checks require an existing pass identifier. | Use `twc_passes_list` and verify at least one pass is already generated. Mark `FAILED` if no pass exists. In the rules below, `<host>` is `presentation.customDomain.hostname` from `twc_tenants_get`, or the host of `publicUri` when the tenant has no custom domain. | automated |
| WAL-5 | Google pass package is generated for a test pass | Generating the package exercises the Google provider settings and the pass template, which the holder page does not. | Never call it automatically: the request records an install request and resets the pass's download source. Ask the human to pick a test pass (not a live holder's) and, with consent, call `GET https://<host>/api/<tenantId>/passes/<passId>/package/google`; a 200 with a JWT passes. A 409 with `locked: true` means that pass was already installed: try another. Any other 409 or error status is `FAILED`. | manual |
| WAL-6 | Apple pass package is generated for a test pass | Generating the package exercises the Apple certificate and the pass template, which the holder page does not. | Never call it automatically: the request records an install request and resets the pass's download source. Ask the human to pick a test pass (not a live holder's) and, with consent, call `GET https://<host>/api/<tenantId>/passes/<passId>/package/apple`; a 200 with `application/vnd.apple.pkpass` passes. A 409 with `locked: true` means that pass was already installed: try another. Any other 409 or error status is `FAILED`. | manual |
| WAL-7 | Raw pass data endpoint works for a pass | The raw payload endpoint requires authentication, so it cannot be checked without credentials. | Take one pass from WAL-4. Ask the human to call `GET https://<host>/api/<tenantId>/passes/<passId>/data/raw` with a valid API key and confirm it returns the pass data. | manual |
| WAL-8 | No unexpected allowed unsigned identifiers | `pass.allowedUnsignedIdentifiers` should normally be absent; if present, it must be explicitly justified and truly random. | Read `security.yml` with `twc_config_files_get`. Mark `PASS` if `pass.allowedUnsignedIdentifiers` is absent or an empty list. If it is present, mark `WARNING` and ask the human to confirm this is expected and that each listed identifier is truly random. | automated |
