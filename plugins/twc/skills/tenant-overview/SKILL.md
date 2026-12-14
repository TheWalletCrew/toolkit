---
name: tenant-overview
description: 'Get oriented on a Wallet Crew tenant: its status, languages, custom domain, enabled extensions and whether its configuration is valid. Use for "tell me about this tenant", "is tenant X healthy", "which tenants do I have".'
---

# tenant-overview

A short, accurate picture of a Wallet Crew tenant, to read before any other work. Read-only: it changes nothing.

## Steps

1. Choose the tenant. List the tenants with `twc_tenants_list`. A tenant id comes only from that list, never from a name the user gives. If the user has one tenant, use it; if several, ask which one.
2. In one parallel batch, read the tenant with `twc_tenants_get` and check its configuration with `twc_config_test` (fast tests only: say so, and point to config-check for the full run).
3. Answer in a few lines: the tenant name and id, its status and purpose, its languages, its custom domain, the extensions that are enabled, and whether the configuration is valid. Name the environment: this plugin works on production.

## How to read the result

- A status of disabled means admin calls are refused and no automation runs; holder pages keep working.
- A status of onboarding means missing configuration is expected.
- A purpose of demo or test is not evidence about production.
- A custom domain that is not live yet but is ready is a pending switch, not a fault. An unknown check time means the certificate state is unknown.
- An invalid configuration is the most common cause of something that stopped working: report the errors the test returns, and the warnings with their recommendation. To explain them in detail or fix them, follow the config-check skill.
- The test lists only what needs attention. A finding that needs review cannot be decided by the server, because it has no language model: it comes with a prompt and data, so judge it yourself and say it is your judgment.

End by offering what to look at next: passes, themes, automations, imports or access.
