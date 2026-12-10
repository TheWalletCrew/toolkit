---
name: security
applies: always
group: tenant
files:
calls: twc_tenants_get, twc_security_api_keys_list, twc_security_users_list, twc_security_roles_list, twc_config_history_list
---

# Ruleset: Security

> Verifies that API keys and back-office users are correctly set up, that no stale or over-privileged access exists, and that production credentials are in place.

## Rules

| ID | Name | Description | How to verify | Type |
|----|------|-------------|---------------|------|
| SEC-1 | API key count is reasonable | A tenant may legitimately have zero API keys. However, a very high number is suspicious and increases attack surface. | Use `twc_security_api_keys_list`. Mark `PASS` when count is `0..10`. Mark `WARNING` when count is greater than `10`. | automated |
| SEC-2 | Disabled API keys are tracked (informational) | Disabled keys are valid and non-blocking, but should be visible for cleanup and governance. | Use `twc_security_api_keys_list`. Mark `INFORMATIONAL` and report any key where `enabled` is false. | automated |
| SEC-3 | Tenant-administrator API keys are justified | Keys with `isTenantAdministrator: true` have unrestricted access and should be exceptional. | Use `twc_security_api_keys_list`. Mark `WARNING` for any key where `isTenantAdministrator` is true. Ask the human to confirm this is intentional. | automated |
| SEC-4 | Back-office users are correct | Only authorised personnel should have access to the tenant. | Use `twc_security_users_list`. Display all users with their `tenantRole` and `lastLogin`, following `nextCursor` until every user is listed. Ask the human to confirm the list and flag any accounts that should not have access. | manual |
| SEC-5 | No dormant user invitations | Invited users who have never logged in represent an unaccepted access grant. | Use `twc_security_users_list`. Mark `WARNING` and report any user with a null `lastLogin`. Ask the human whether these pending invitations should be revoked. | automated |
| SEC-6 | No stale back-office access | Users who have not logged in for more than one year may represent stale access that should be reviewed. | Use `twc_security_users_list`. Mark `WARNING` for any user where `lastLogin` is older than 365 days before today's date. Ask the human to confirm whether access should be kept. | automated |
| SEC-7 | QA and PROD secrets/API keys differ | Shared credentials across QA and PROD create cross-environment blast radius and violate environment isolation. | No tool returns secret or API key values, so this cannot be compared automatically. Ask the human to confirm that no secret or API key is shared between the QA and PROD configurations of this tenant. | manual |
| SEC-8 | Production custom domain is configured and coherent | Production tenants must expose a custom domain. This rule is informational in QA, staging, and test environments. `customDomain.domain` and `publicUri` must point to the same host. | Use `presentation.customDomain` and `presentation.publicUri` from `twc_tenants_get`. Apply only when tenant purpose/environment intent is production. Mark `FAILED` if `customDomain` is null or has no `hostname`. Compare the host of `publicUri` with `customDomain.hostname` (case-insensitive, ignoring a trailing dot). Mark `FAILED` on mismatch. Mark `INFORMATIONAL` in QA, staging, and test environments. | automated |
| SEC-9 | Production custom domain serves expected HTTPS page | The production custom domain endpoint must be reachable over HTTPS without certificate errors and must serve the application's HTML page. This rule is informational in QA, staging, and test environments. | Build `https://<customDomain.hostname>/` from `presentation.customDomain` in `twc_tenants_get` and perform an HTTPS GET request. Mark `FAILED` on any TLS/certificate error (expired, invalid chain, hostname mismatch, self-signed, handshake failure) or network failure. Mark `FAILED` unless the status is 200 and the body is an HTML page. Use a raw HTTP request (for example curl), not a tool that converts pages to text. Mark `INFORMATIONAL` in QA, staging, and test environments. | automated |
| SEC-10 | API key permissions match the key's purpose | A key named after a narrow use (an SFTP, point-of-sale or reporting key) must not carry write scopes on configuration or security. Keys flagged `internal` belong to the platform and are never proposed for removal. | Use `twc_security_api_keys_list`. Compare each key's `permissions` with what its name and tags suggest. Mark `WARNING` for each key with wider permissions than its name suggests and report the extra scopes. Key values and last use are not exposed: never claim a key is unused. | automated |
| SEC-11 | Back-office users belong to the client or the platform | An address on another domain (agency, former provider, personal address) is an access grant to confirm. | Use `twc_security_users_list`. Mark `WARNING` for each user whose email domain is neither the client's nor the platform's, and ask the human to confirm. Report emails only in the users table, never in a summary meant for the client. | automated |
| SEC-12 | Administrators are few and every user has a role | A tenant with many administrators, or a user with a null `tenantRole`, has access nobody has decided on. | Use `twc_security_users_list`. Mark `WARNING` when more than 5 users have `tenantRole` `administrator`, and for each user whose `tenantRole` is null. | automated |
| SEC-13 | No blocked user left on the tenant | A blocked user is already cut off and is clutter to delete. | Use `twc_security_users_list`. Mark `INFORMATIONAL` and list every user where `blocked` is true. | automated |
| SEC-14 | Roles are coherent | A scope that no longer exists, full access on a non-administrator role, or a role nobody holds each signal a configuration mistake. | Use `twc_security_roles_list` and `twc_security_users_list`. Mark `FAILED` for a role with a non-empty `unknownScopes`. Mark `WARNING` for a role with `fullAccess` true other than the administrator role, and for a role that no user holds. | automated |
| SEC-15 | Recent security changes are expected | A change to `security.yml` by someone unexpected is the first thing to check after an access incident. | Use `twc_config_history_list` with `paths` `["security.yml"]`. Display the last changes (date, author) and ask the human to flag any unexpected author. | manual |

## Fixing

Read only when the user asks to fix findings; workers ignore this section. Local files go under `twc-config/{environment}/{tenantId}/…` (no MCP tool writes raw configuration files). Writes through MCP: qa first, preview, explicit yes.

### Answer

Three tables (keys, users, roles): item · finding · risk · action (remove, narrow, confirm with
the client). Most exposed first. Emails are personal data: list them only in the users table,
never in a summary meant for the client.
