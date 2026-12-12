# The Wallet Crew: Apple Wallet and Google Wallet passes

Create, animate and distribute **Apple Wallet and Google Wallet passes** by talking to your AI assistant. The plugin connects it to your own tenant on The Wallet Crew, so it can build your loyalty cards, gift cards, coupons, membership cards and event passes, keep them alive on your customers' phones, and get them into their wallets. The plugin is named `twc`.

## Create

- **Pass templates:** create or change a pass template, its texts in every language and its images.
- **Themes:** design reusable looks (colours, logos, strip and hero images, titles) for Apple Wallet and Google Wallet, such as a VIP tier or a seasonal design.
- **Benefits:** define offers and rewards as benefit templates: discount, free product, gift card or access, one-time or multi-use, with a shared or generated code and a validity period.
- **Passes:** issue a pass for a customer, then preview it inside the conversation as Apple Wallet and Google Wallet draw it.

## Animate

- **Live updates:** change a pass and it updates at once on every phone that holds it, with a notification on the lock screen.
- **Rewards and looks:** grant a benefit to a pass, switch it to another theme or template, or change its data.
- **Automations:** let the platform do it for every matching pass: a welcome message after a pass is added, a birthday offer a week before, a reminder before a reward expires, a scheduled drop for a whole audience, a follow-up when a benefit is fully redeemed. Pause, fix or stop an automation, and see what each run did.

## Distribute

- **Campaigns:** create a campaign for a mailing, a text message or a newsletter. Each recipient gets their own pass the first time they open it, and every pass added is credited to the campaign and the channel that sent it. Generate a few personal entries to test it or to send to one customer.
- **Pass pages:** brand the page where customers add their pass to Apple Wallet or Google Wallet: colours, logo, title, texts in every language, and whether the pass is added without a tap.

## Measure and fix

- **Activity:** query telemetry to see how many passes were added, from which campaign, and when an error started.
- **Configuration:** read the configuration, the history of every change, what changed between two dates, and whether it is valid.
- **File imports:** follow the SFTP inbox, read the log of each import, and see which rows were refused and why.
- **Access:** list users, roles, permissions and API keys. Key values are never exposed.
- **Documentation:** search the public documentation of The Wallet Crew without leaving the conversation.

## Things you can ask

- "Create a gold theme for our loyalty card and show me a pass with it in both wallets."
- "Give this customer a free coffee reward and tell them on their phone."
- "Set up a birthday offer: a 20 percent coupon one week before each member's birthday, with a notification."
- "Create a campaign for our spring newsletter so every subscriber gets their own loyalty card."
- "Restyle our pass page in our brand colours."
- "How many passes were added last week, and from which campaign?"
- "Why did last night's file import fail?"

## Who it is for

Brands, retailers and agencies that run Apple Wallet and Google Wallet programs on The Wallet Crew. Working on a tenant needs a Wallet Crew account and a login to the admin console with access to that tenant. Without them, the production server refuses to sign you in.

Not a customer yet? The documentation server needs no account: ask your assistant how wallet passes, campaigns or automations work on The Wallet Crew.

## What it contains

| Item                  | Purpose                                         |
| --------------------- | ----------------------------------------------- |
| server `twc-mcp-prod` | Your tenants on The Wallet Crew, in production  |
| server `twc-doc`      | Search in the public documentation              |

## Data and privacy

The plugin holds the definition of two remote servers only. It runs no code on your machine and stores nothing itself.

- **Production server:** receives the tenant id and the parameters of each tool call, with your Wallet Crew sign-in, and returns data of the tenant you chose.
- **Documentation server:** receives a search text or a page path and returns public pages. No tenant data, no sign-in.
- **What your assistant sees:** what the tools return becomes part of your conversation, so it is processed by the assistant you use, under that provider's terms. Use it on tenants you are allowed to work on.
- **What is kept:** the Wallet Crew servers record each call (tool, tenant, user) for security and operations.
- **Credentials:** the sign-in happens in your client. The plugin never sees or stores your password or token.
- **Changes:** a change only runs when the tenant allows it and you have enabled changes in the console for a limited time. Every change shows a preview first and needs your confirmation. A pass update reaches holders' phones at once and its notification cannot be taken back; the preview says so before you confirm.
- **Help:** contact your Wallet Crew account manager or support.
