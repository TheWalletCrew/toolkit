# The Wallet Crew: Apple Wallet and Google Wallet passes

Work on your **Apple Wallet and Google Wallet passes** by talking to your AI assistant. The plugin connects it to your own tenant on The Wallet Crew platform, so it can look at the real configuration, passes and activity of your loyalty cards, gift cards, event tickets, coupons, membership cards and access badges, and explain what it finds. The plugin is named `twc`.

## What you can do

- **Understand a tenant:** its status, languages, custom domain and enabled extensions; its configuration files, the history of every change, what changed between two dates, and whether the configuration is valid.
- **Pass templates and themes:** read pass types, themes, benefit templates and pass pages, and, with your confirmation, create or update them, images included.
- **Passes and benefits:** list and read issued passes, preview a pass exactly as Apple Wallet and Google Wallet draw it, issue a pass or update one.
- **Automations and campaigns:** see every automation and what each run did, pause or fix one, and create campaigns.
- **File imports:** follow the SFTP inbox, read the log of each import, and see which rows were refused and why.
- **Access:** list users, roles, permissions and API keys. Key values are never exposed.
- **Activity and errors:** query telemetry to find when an error started, how often it happens and what it affects.
- **Documentation:** search the public documentation of The Wallet Crew without leaving the conversation.

## Things you can ask

- "Who has access to tenant X, and who has not logged in for a year?"
- "Why did last night's SFTP import fail on tenant X?"
- "What changed in the configuration of tenant X since Monday?"
- "Show me the loyalty pass of tenant X as it appears in both wallets."
- "Which automations of tenant X failed this week?"
- "What errors did tenant X have last week, and when did they start?"

## Who it is for

A **business tool for The Wallet Crew platform**, not a general-purpose plugin. You need a contract with The Wallet Crew, a tenant, and a login to the admin console with access to that tenant. Without them the servers refuse to sign you in.

## What it contains

| Item                  | Purpose                                                 |
| --------------------- | ------------------------------------------------------- |
| server `twc-mcp-prod` | The production server of The Wallet Crew                |
| server `twc-doc`      | Search in the public documentation                      |

## Data and privacy

The plugin holds the definition of two remote servers only. It runs no code on your machine and stores nothing itself.

- **Production server:** receives the tenant id and the parameters of each tool call, with your Wallet Crew sign-in, and returns data of the tenant you chose.
- **Documentation server:** receives a search text or a page path and returns public pages. No tenant data, no sign-in.
- **What your assistant sees:** what the tools return becomes part of your conversation, so it is processed by the assistant you use, under that provider's terms. Use it on tenants you are allowed to work on.
- **What is kept:** the Wallet Crew servers record each call (tool, tenant, user) for audit and operations.
- **Credentials:** the sign-in happens in your client. The plugin never sees or stores your password or token.
- **Writes:** a write only runs when the tenant allows it and you have enabled writes in the console for a limited time. Every write shows a preview and needs your confirmation.
- **Help:** contact your Wallet Crew account manager or support.
