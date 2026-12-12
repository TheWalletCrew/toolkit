# The Wallet Crew: Apple Wallet and Google Wallet passes

Skills and MCP servers from The Wallet Crew to build, audit and troubleshoot **Apple Wallet and Google Wallet passes** (loyalty cards, gift cards, event tickets, coupons, membership cards) on your tenant. The plugin is named `twc`.

Documentation: [docs.thewalletcrew.io](https://docs.thewalletcrew.io)

## How it works

1. **Your account:** a Wallet Crew contract, a tenant, and a login to the admin console.
2. **Connect:** install the plugin and sign in once (OAuth) on the first MCP call.
3. **Ask your assistant:** a skill reads the tenant and reports findings. It works on production, read-only, unless you add the optional qa server.
4. **Apply fixes:** pass types are previewed, then applied after your confirmation. Other files are applied in the console, qa first.

## Before you start

This is a **business tool for The Wallet Crew platform**, not a general-purpose plugin. Most of it
talks to a live tenant through the Wallet Crew MCP servers, so you need:

- a **contract with The Wallet Crew** and at least one **tenant** on the platform;
- a **login to the admin console** with access to that tenant.

Without them the MCP servers refuse to authenticate and the tenant skills have nothing to work on.

- **First connection:** the first call to a `twc-mcp-*` server opens a sign-in (OAuth). In Claude, `/mcp` shows the status.
- **Access:** the tenants and environments you can reach follow your account.
- **Writes:** a write only runs when the tenant allows MCP writes and you have enabled them in the console for a limited time. Every write shows a preview and needs your confirmation. Skills are read-only by default.
- **Who for:** customers and the support team working on a tenant.
- **Access or onboarding help:** contact your Wallet Crew account manager or support.

## Quick start

After installing (below), ask for example:

- "Audit tenant X before go-live."
- "Check the translations of tenant X."
- "Who has access to tenant X?"
- "What failed last week on tenant X?"
- "Why did last night's SFTP import fail on tenant X?"
- "Review the Apple Wallet and Google Wallet pass templates of tenant X."
- "Preview a pass of tenant X as it appears in both wallets."

## Contents

| Item                        | Purpose                                                      |
| --------------------------- | ------------------------------------------------------------ |
| skill `audit`               | Audits a tenant against the rulesets, helps fix the findings, adds a rule after an incident |
| skill `troubleshoot`        | Finds why something went wrong: errors, history, telemetry   |
| MCP `twc-mcp-prod`          | Production: `https://api.thewalletcrew.io/api/mcp`            |
| MCP `twc-doc`               | Documentation search: https://docs.thewalletcrew.io/~gitbook/mcp |

Each skill is a `skills/<name>/SKILL.md` file with a `name` and a `description` in its
frontmatter, and plain Markdown instructions. Nothing in them depends on one assistant.

## Work on qa (optional)

The plugin connects to production. If your tenant also lives on the qa environment, add the qa
server yourself; the skills then default to it:

```
claude mcp add --transport http twc-mcp-qa https://api-qa.thewalletcrew.io/api/mcp
```

It receives and returns the same data as the production server, for qa. It is not part of the
plugin, so installing the plugin never contacts it.

## Install

### Claude

```
/plugin marketplace add thewalletcrew/toolkit
/plugin install twc@thewalletcrew
```

The skills load on their own based on the request, and can be called by name (`/twc:audit`, `/twc:troubleshoot`).

### Other tools

The MCP servers above work with any client that supports remote MCP over HTTP. The skills are
plain `SKILL.md` files: copy `skills/` into the folder your tool reads skills from.

## Layout

| Path                         | Purpose                                      |
| ---------------------------- | -------------------------------------------- |
| `.claude-plugin/plugin.json` | Claude plugin manifest: name, version        |
| `skills/<name>/SKILL.md`     | The skills                                   |
| `.mcp.json`                  | The MCP servers the plugin provides          |
| `agents/rules-worker.md`     | Worker the `audit` skill starts for each package of rulesets |
| `skills/audit/rulesets/` | The rulesets, one file each; format in `FORMAT.md`     |

## Test locally

```bash
claude --plugin-dir ./toolkit/plugins/twc
```

Or through the marketplace of this folder:

```
/plugin marketplace add ./toolkit
/plugin install twc@thewalletcrew
```

## Writes

Only two things are written through MCP: pass types (templates, `dataProviders`, `previewData`,
`twc_pass_types_upsert`) and automations (pause, fix, or delete one the user confirms is obsolete,
`twc_automations_update` and `twc_automations_delete`). Locales and scripts have no write tool: the
skills write the corrected files to `twc-config/{environment}/{tenantId}/…`, to be applied in the
admin console, on qa first.

## Data and privacy

The plugin contains instructions and server addresses only. It runs no code on your machine, has no
scripts or hooks, and stores nothing itself. Everything it does goes through two remote servers,
over HTTPS:

| Server | Receives | Returns |
| --- | --- | --- |
| `twc-mcp-prod` (`api.thewalletcrew.io/api/mcp`) | The tenant id and the parameters of each tool call, with your Wallet Crew sign-in | Data of the tenant you chose, in production: configuration files and their history, pass types, themes, benefit templates, automations and their runs, users, roles and API key names, SFTP import logs and file rows, telemetry |
| `twc-doc` (docs.thewalletcrew.io/~gitbook/mcp) | A search text or a page path | Public documentation pages; no tenant data and no sign-in |

- **What your assistant sees:** what the tools return becomes part of your conversation, so it is
  processed by the assistant you use, under that provider's terms. That can include customer data
  held in a tenant (SFTP rows, pass holders' data in telemetry). The skills read only what the
  question needs, but you should use them on tenants you are allowed to work on.
- **What is kept:** the Wallet Crew servers record each call (tool, tenant, user) for audit and
  operations. The `audit` skill can write an HTML report and corrected files on your machine, under
  `twc-config/`; nothing else is written locally.
- **Credentials:** sign-in uses OAuth in your client. The plugin never sees or stores your password
  or token.
- **Privacy policy:** [thewalletcrew.io/en/legales/politique-de-confidentialite](https://www.thewalletcrew.io/en/legales/politique-de-confidentialite),
  questions to privacy@thewalletcrew.com.
