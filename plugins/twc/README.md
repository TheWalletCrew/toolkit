# The Wallet Crew: Apple Wallet and Google Wallet passes

Skills and remote servers from The Wallet Crew to build, audit and troubleshoot **Apple Wallet and Google Wallet passes** (loyalty cards, gift cards, event tickets, coupons, membership cards) on your tenant. The plugin is named `twc`.

## How it works

1. **Your account:** a Wallet Crew contract, a tenant, and a login to the admin console.
2. **Sign in once:** the first call to a Wallet Crew server asks you to sign in.
3. **Ask your assistant:** a skill reads the tenant and reports findings. It works on production, read-only.
4. **Apply fixes:** pass types are previewed, then applied after your confirmation. Other files are applied in the console.

## Before you start

This is a **business tool for The Wallet Crew platform**, not a general-purpose plugin. Most of it
talks to a live tenant, so you need:

- a **contract with The Wallet Crew** and at least one **tenant** on the platform;
- a **login to the admin console** with access to that tenant.

Without them the servers refuse to sign you in and the tenant skills have nothing to work on.

- **Access:** the tenants you can reach follow your account.
- **Writes:** a write only runs when the tenant allows it and you have enabled writes in the console for a limited time. Every write shows a preview and needs your confirmation. Skills are read-only by default.
- **Who for:** customers and the support team working on a tenant.
- **Access or onboarding help:** contact your Wallet Crew account manager or support.

## Quick start

Once the plugin is enabled, ask for example:

- "Audit tenant X before go-live."
- "Check the translations of tenant X."
- "Who has access to tenant X?"
- "What failed last week on tenant X?"
- "Why did last night's SFTP import fail on tenant X?"
- "Review the Apple Wallet and Google Wallet pass templates of tenant X."
- "Preview a pass of tenant X as it appears in both wallets."

## Contents

| Item                 | Purpose                                                                                      |
| -------------------- | -------------------------------------------------------------------------------------------- |
| skill `audit`        | Audits a tenant against the rulesets, helps fix the findings, adds a rule after an incident  |
| skill `troubleshoot` | Finds why something went wrong: errors, history, telemetry                                   |
| server `twc-mcp-prod`| The production server of The Wallet Crew                                                     |
| server `twc-doc`     | Search in the public documentation                                                           |

The skills are called `/twc:audit` and `/twc:troubleshoot`, and also load on their own from the request.

## Writes

Only two things are written: pass types (templates, data providers, preview data) and automations
(pause, fix, or delete one the user confirms is obsolete). Locales and scripts have no write tool: the
skills write the corrected files to a local folder named twc-config, with one subfolder per environment and
tenant, to be applied in the admin console.

## Data and privacy

The plugin contains instructions and the definition of two remote servers only. It runs no code on your machine and
stores nothing itself.

| Server | Receives | Returns |
| --- | --- | --- |
| `twc-mcp-prod` | The tenant id and the parameters of each tool call, with your Wallet Crew sign-in | Data of the tenant you chose, in production: configuration files and their history, pass types, themes, benefit templates, automations and their runs, users, roles and API key names, SFTP import logs and file rows, telemetry |
| `twc-doc` | A search text or a page path | Public documentation pages; no tenant data and no sign-in |

- **What your assistant sees:** what the tools return becomes part of your conversation, so it is
  processed by the assistant you use, under that provider's terms. That can include customer data
  held in a tenant (SFTP rows, pass holders' data in telemetry). The skills read only what the
  question needs, but you should use them on tenants you are allowed to work on.
- **What is kept:** the Wallet Crew servers record each call (tool, tenant, user) for audit and
  operations. The `audit` skill can write a report and corrected files on your machine; nothing else is written locally.
- **Credentials:** the sign-in happens in your client. The plugin never sees or stores your password
  or token.
- **Privacy policy:** shown with the plugin listing. Questions go to the privacy contact of The Wallet Crew.
