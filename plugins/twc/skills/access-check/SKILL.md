---
name: access-check
description: 'Check who has access to a Wallet Crew tenant and how it is secured: API keys, back-office users and roles. Reports pass, warning or failed per check. Use for "who has access", "check the API keys", "is this tenant secure".'
---

# access-check

Checks the access and security setup of one Wallet Crew tenant and reports what to review. Read-only: it changes nothing.

## Steps

1. Choose the tenant. List the tenants with `twc_tenants_list`. A tenant id comes only from that list, never from a name the user gives. Work on production and say so.
2. In one parallel batch, read the API keys with `twc_security_api_keys_list`, the users with `twc_security_users_list` and the roles with `twc_security_roles_list`. Follow the next page until every user is listed.
3. Run the checks below, then read the recent changes to the security settings with `twc_config_history_list`.
4. Answer with a count per status, then each warning or failure with what was found and what to do. Show personal details only in the users list, never in a summary meant for the client.

## API key checks

- Count: pass with 10 keys or fewer, warning with more. A tenant may have none.
- Disabled keys: informational. List them so they can be cleaned up.
- Tenant administrator keys have unrestricted access and should be exceptional. Warn for each one and ask the user to confirm it is intended.
- Purpose: a key named after a narrow use, such as file transfer, a till or reporting, must not carry write access to configuration or security. Warn for each key with wider permissions than its name suggests and name the extra ones. Keys marked internal belong to the platform and are never proposed for removal. Key values and last use are not available: never claim a key is unused.

## User checks

- Back-office users: show every user with their role (the invited role for a user who has not accepted) and last login, and ask the user to confirm the list and point out anyone who should not have access.
- Invitations: list each user whose status is pending or expired. They hold no access yet; an expired invitation needs an administrator to invite them again. Ask whether the invitation should be withdrawn.
- Stale access: warn for each user whose last login is more than a year ago, and ask whether access should stay.
- Outsiders: warn for each user who belongs neither to the client nor to the platform, such as someone from an agency or using a private account, and ask to confirm.
- Administrators: warn when more than five users have the administrator role, and for each active user with no role.
- Blocked users: informational. List them as clutter to delete.

## Role checks

- Failed for a role that holds a scope that no longer exists.
- Warning for a role with full access other than the administrator role, and for a role that no user holds.

## Recent changes

Read the history of the security settings and show the last changes with date and author. Ask the user to point out any author they did not expect.

## Fixing

Only when asked. Changes are made in the admin console: say which user, key or role, and what to change. Then run the checks again and list what remains.
