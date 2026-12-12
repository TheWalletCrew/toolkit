# The Wallet Crew: Apple Wallet and Google Wallet passes

Create, animate and distribute Apple Wallet and Google Wallet passes by talking to your AI assistant. Connected to your tenant on The Wallet Crew, it builds loyalty cards, gift cards, coupons, membership cards and event passes, keeps them alive on your customers' phones, and gets them into their wallets. The plugin is named `twc`.

## What you can do

### Create

- Design pass templates and themes: colours, texts and images for both wallets
- Define offers and rewards as benefit templates, with their codes and validity
- Issue a pass and preview it as Apple Wallet and Google Wallet draw it

### Animate

- Update a pass live on every phone that holds it, with a notification
- Grant a reward, switch to a new design or change a pass's data
- Automate it: welcome messages, birthday offers, reminders, scheduled drops, follow-ups when a benefit is redeemed

### Distribute

- Run campaigns that give each recipient their own pass on first open, credited to the channel that sent it
- Brand the pass pages where customers add their pass to their wallet

### Measure and fix

- Query activity, follow automation runs and file imports, see what changed in the configuration and when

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
