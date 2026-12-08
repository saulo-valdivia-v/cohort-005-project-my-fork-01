# Hosted notification providers for Cadence

Research for issue #2. Sources checked on **2026-12-08**. Pricing pages change often, so recheck them before deciding.

A **Notification** here means an in-app message to one person (see the glossary). The constraints are:

- hosted and production-grade, with no self-hosting
- a free tier that covers development and a small launch (~1–10k MAU), then under ~$50/month
- real-time delivery preferred but not required
- other channels count only as a tiebreaker. Transactional email goes through Postmark today (`app/lib/mailer.server.ts`).

Only primary sources were used: vendor docs, vendor pricing pages, and vendor SDK repos. Where a vendor page does not say something, this file says "not stated" rather than guessing.

## How the vendors bill

No candidate bills by MAU. They bill by messages, runs or sends, so the cost of ~1–10k MAU depends on how many Notifications each user gets. In the table, **N** is the number of billable units per month.

| Provider | Free tier | First paid step | Cost at N = 10k | Cost at N = 30k | Cost at N = 50k |
| --- | --- | --- | --- | --- | --- |
| Knock | 10,000 messages/mo | Starter $250/mo (50k) | $0 | $250 | $250 |
| Novu Cloud | 10,000 workflow runs/mo | Pro $30/mo (30k, then $1.20/1k) | $0 | $30 | ~$54 |
| Courier | 10,000 sends/mo | Business: $0.005 per send, every send billed | $0 (Developer) | $150 | $250 |
| SuprSend | 10,000 notifications/mo | Essentials $100/mo (50k) | $0 | $100 | $100 |
| MagicBell | 1,000 deliveries/mo | Startup $249/mo (50k) | $249 | $249 | $249 |

The unit differs by vendor:

- **Knock** counts one message per recipient per channel. A workflow that sends both in-app and email to one user counts as 2 messages ([Knock plans](https://docs.knock.app/manage-your-account/knock-plans)).
- **Novu** counts one workflow run per subscriber per trigger, whatever the number of channels ([Novu billing](https://docs.novu.co/platform/account/billing)).
- **Courier** counts one send per template per recipient, even when the template goes to several channels. Sends from the Test environment are billed like Production ([Courier billing](https://www.courier.com/docs/workspaces/billing), [Courier pricing](https://www.courier.com/pricing)).

## Candidates

### Knock

- **Pricing** ([pricing](https://knock.app/pricing)):
  - Free: 10,000 messages/mo, unlimited environments, 30-day logs, and in-app feed retention listed as "Unlimited" (configurable).
  - Starter: $250/mo for 50k messages, then $0.005 each.
  - Knock does not hard-cap the free tier. It contacts you about billing instead.
  - Free shows Knock branding. Removing it is a paid feature.
  - Above 10k messages/mo, the cost goes well over the $50 ceiling.
- **Hosting:** SaaS only, with a 99.9% uptime SLA on Free ([pricing](https://knock.app/pricing)).
- **In-app feed:**
  - `@knocklabs/react` ships `NotificationFeedPopover`, `NotificationFeed`, and `NotificationIconButton` (a bell with a badge), plus headless hooks for your own UI ([React overview](https://docs.knock.app/in-app-ui/react/overview)).
  - Styling uses `--rnf-*` CSS variables, a `colorMode` prop for dark mode, or a full replacement of the `rnf-` class stylesheet. A `renderItem` prop replaces the notification cell ([React feed](https://docs.knock.app/in-app-ui/react/feed)).
- **Real-time:** Yes, over a managed WebSocket that the SDK runs. The SDK can drop the socket on inactive tabs and reconnect later ([socket behavior](https://docs.knock.app/in-app-ui/feeds/socket-behavior), [React feed](https://docs.knock.app/in-app-ui/react/feed)).
- **Server integration:**
  - The Node SDK is `@knocklabs/node`, with `knock.workflows.trigger(key, { recipients, data })` ([knock-node repo](https://github.com/knocklabs/knock-node)).
  - Recipients are user IDs, or inline user objects that Knock upserts. A trigger takes up to 1,000 recipients ([trigger API](https://docs.knock.app/api-reference/workflows/trigger)).
  - Client auth uses a public key plus the user id. In production, "enhanced security mode" is required. Your server signs an RS256 JWT with `sub` set to the user id, and the client passes it to `authenticate` ([security & auth](https://docs.knock.app/in-app-ui/security-and-authentication)).
- **Other channels:**
  - Supports email, SMS, push, and chat.
  - Postmark is a supported email provider, with delivery webhooks. Cadence could route its existing Postmark account through Knock rather than replace it ([Postmark integration](https://docs.knock.app/integrations/email/postmark), [email overview](https://docs.knock.app/integrations/email/overview)).
- **Preferences and read state:**
  - Each user has a preference set keyed by `workflows`, `categories`, `channel_types`, and `channels`. Unset values default to on. Knock offers a hosted preference center, or you can build your own on the API ([preferences](https://docs.knock.app/preferences/overview)).
  - Engagement states are `seen_at`, `read_at`, `interacted_at`, and `archived_at` ([message statuses](https://docs.knock.app/send-notifications/message-statuses)).
  - The feed can be filtered by status, and the API returns unread and unseen counts ([feeds](https://docs.knock.app/in-app-ui/feeds/overview)).
- **Local dev and tests:**
  - A development environment with separate keys and data, and commits promoted to production ([environments](https://docs.knock.app/concepts/environments)).
  - `sandbox_mode` on a trigger and sandboxed channels skip delivery and are not billed. **The in-app channel does not support sandbox mode**, so you use channel conditions instead ([Knock plans](https://docs.knock.app/manage-your-account/knock-plans)).
  - In tests, `workflows.trigger` is the single server call site, so it is easy to fake.

### Novu Cloud

- **Pricing** ([pricing](https://novu.co/pricing)):
  - Free: 10k workflow runs/mo with no overage (you must upgrade), 2 environments, 5 workflows, 30-day Inbox retention, 24-hour activity feed, 99% SLA.
  - Pro: $30/mo for 30k runs, then $1.20 per 1k. It adds 20 workflows, 90-day Inbox retention, and a 99.9% SLA.
  - Novu does not throttle when you exceed the included runs ([billing](https://docs.novu.co/platform/account/billing)).
  - Removing Novu branding needs a paid plan ([prepare for production](https://docs.novu.co/platform/inbox/prepare-for-production)).
- **Hosting:** Novu Cloud is hosted. Self-hosting exists (Community Edition, or Enterprise) but is not required ([pricing](https://novu.co/pricing)).
- **In-app feed:**
  - `<Inbox />` from `@novu/react` has Bell, Notifications, and Preferences sub-components. You can also go headless with `@novu/react` hooks or `@novu/js`. It needs React 18 or later, and React 19 is supported ([Inbox overview](https://docs.novu.co/platform/inbox/overview)).
  - Styling goes through an `appearance` prop with `baseTheme`, `variables`, `elements` (per-element classes or styles, including functions), `icons`, and `animations` ([styling](https://docs.novu.co/platform/inbox/configuration/styling)).
- **Real-time:** Yes. The pricing page describes the Inbox as "a real-time inbox, drop-in". The client connects to a WebSocket (`socketUrl` `wss://…socket.novu.co`) ([pricing](https://novu.co/pricing), [prepare for production](https://docs.novu.co/platform/inbox/prepare-for-production)).
- **Server integration:**
  - The Node SDK is `@novu/api`. `trigger` takes a workflow id, recipients by `subscriberId`, and a payload. Unknown subscribers are created automatically ([trigger workflow](https://docs.novu.co/platform/workflow/trigger-workflow)).
  - Production Inbox needs HMAC. Your server computes `subscriberHash` = HMAC-SHA256(subscriberId, secret key) and passes it as a prop. If HMAC is enabled and the hash is missing, the Inbox does not load ([prepare for production](https://docs.novu.co/platform/inbox/prepare-for-production)).
- **Other channels:** Supports email, SMS, push, and chat. Postmark is a supported email provider ([Postmark](https://docs.novu.co/platform/integrations/email/postmark)).
- **Preferences and read state:**
  - The Inbox has built-in preference management per workflow and channel ([Inbox overview](https://docs.novu.co/platform/inbox/overview)).
  - States are read/unread, seen (one-way, set automatically when an item is visible), archived, and snoozed. Snooze is cloud-only ([snooze](https://docs.novu.co/platform/inbox/features/snooze), [@novu/js](https://docs.novu.co/platform/sdks/javascript)).
  - Inbox retention is 30 days on Free and 90 days on Pro ([pricing](https://novu.co/pricing)).
- **Local dev and tests:**
  - Development and Production environments come with separate keys ([pricing](https://novu.co/pricing)).
  - A local Studio (`npx novu dev`) previews code-first workflows ([local studio](https://docs.novu.co/framework/studio)).
  - Runs count across all environments ([billing](https://docs.novu.co/platform/account/billing)).
  - In tests, the single `trigger` call is easy to fake.

### Courier

- **Pricing** ([pricing](https://www.courier.com/pricing)):
  - Developer (free): 10k sends/mo, no overage (you move to Business).
  - Business: pay-as-you-go at $0.005 per send, with every send billed, including the first 10k. At 10k sends/mo that is about $50.
  - Inbox has no separate fee ([billing](https://www.courier.com/docs/workspaces/billing)).
  - Retention and environment limits are not stated on the pricing page.
- **Hosting:** SaaS ([pricing](https://www.courier.com/pricing)).
- **In-app feed:**
  - `@trycourier/courier-react` ships `<CourierInbox />` (a panel), `<CourierInboxPopupMenu />`, `<CourierToast />`, and `<CourierPreferences />`.
  - The `useCourier()` hook supports headless use.
  - Styling uses theme objects (`CourierInboxTheme` and others) shared across frameworks. Feeds and tabs are configured with filters ([React SDK](https://www.courier.com/docs/platform/inbox/web/react-sdk)).
  - The older `@trycourier/react-inbox` is deprecated ([in-app overview](https://www.courier.com/docs/in-app/overview)).
- **Real-time:** Yes, over a WebSocket opened by `inbox.listenForUpdates()`. Without that call, the inbox loads once and does not update again ([React SDK](https://www.courier.com/docs/platform/inbox/web/react-sdk)).
- **Server integration:**
  - The Node SDK uses `client.send.message({ to: { user_id }, …, routing: { channels: ["inbox"] } })` ([Node SDK](https://www.courier.com/docs/sdk-libraries/node), [send to inbox](https://www.courier.com/docs/in-app/send-to-the-inbox)).
  - The client always needs a JWT. Your server mints it with the API key, with scopes such as `inbox:read:messages`. The SDK does not refresh it, so you re-run `signIn` before it expires ([React SDK](https://www.courier.com/docs/platform/inbox/web/react-sdk), [courier-react README](https://github.com/trycourier/courier-web/tree/main/@trycourier/courier-react)).
- **Other channels:** Supports email, SMS, push, and chat. Postmark is a supported provider, with overrides for MessageStream and templates ([Postmark](https://www.courier.com/docs/integrations/email/postmark)).
- **Preferences and read state:**
  - Subscription topics are grouped in sections, each with a default of OPTED_IN, OPTED_OUT, or REQUIRED. Courier offers a hosted preference page and an embeddable `<CourierPreferences />` ([preferences editor](https://www.courier.com/docs/recipients/preferences/preferences-editor), [model](https://www.courier.com/docs/recipients/preferences/model)).
  - Messages carry `read`, `opened`, and `archived` timestamps ([React SDK](https://www.courier.com/docs/platform/inbox/web/react-sdk)).
  - Inbox retention: **not stated** in the pages checked.
- **Local dev and tests:**
  - Production and Test environments, plus up to 18 custom ones, each with its own API keys ([workspaces](https://www.courier.com/docs/workspaces/overview)).
  - **Test sends are billed like Production.** Free mock keys are Enterprise-only ([billing](https://www.courier.com/docs/workspaces/billing)).
  - In tests, the single `send.message` call is easy to fake.

### SuprSend

- **Pricing** ([pricing](https://www.suprsend.com/pricing)):
  - Free: 10k notifications/mo, 30-day logs, multiple environments. SuprSend keeps processing above the limit and then contacts you.
  - Essentials: $100/mo for 50k, then $0.002 each.
  - Business: $250/mo.
  - Above 10k/mo, the cost goes over the $50 ceiling.
- **Hosting:** SaaS by default. A self-hosted option exists but is not required ([installation guide](https://docs.suprsend.com/docs/self-hosted/suprsend-installation-guide)).
- **In-app feed:**
  - `@suprsend/react` provides a drop-in `<Inbox />` and also supports headless use. The old `@suprsend/react-inbox` is no longer supported ([React inbox](https://docs.suprsend.com/docs/inbox-react)).
  - Styling uses a `theme` object (bell, badge, header, tabs, cards), `themeType="dark"`, and replaceable components such as `notificationComponent` and `bellComponent`. A `stores` prop adds tabs ([customising](https://docs.suprsend.com/docs/react-customize-inbox)).
- **Real-time:** Yes. The SDK runs a socket, and the docs show "Feed is live" and reconnect states ([customising](https://docs.suprsend.com/docs/react-customize-inbox)).
- **Server integration:**
  - The Node SDK uses `workflows.trigger`. Recipients are a `distinct_id` or inline objects, up to 100 per trigger ([Node trigger](https://docs.suprsend.com/docs/node-trigger-workflow-from-api)).
  - The client takes a public key, a distinct id, and a server-signed ES256 JWT. A `refreshUserToken` callback keeps the token current. Enhanced Security Mode should be on in production ([client auth](https://docs.suprsend.com/docs/client-authentication)).
- **Other channels:** Supports email, SMS, push, and chat. Postmark is a supported vendor ([Postmark](https://docs.suprsend.com/docs/postmark)).
- **Preferences and read state:**
  - Category and channel opt-outs are checked before the run and at each send step, and SuprSend offers a hosted preference page ([user preferences](https://docs.suprsend.com/docs/user-preferences)).
  - States are seen, read/unread, archived, and interacted ([customising](https://docs.suprsend.com/docs/react-customize-inbox)).
  - Retention: you set a per-notification expiry, after which the item is deleted. No default retention is stated ([in-app template](https://docs.suprsend.com/docs/in-app-inbox-template)).
- **Local dev and tests:**
  - Sandbox, Staging, and Production workspaces. Staging has Test Mode, which delivers only to internal testers.
  - Content moves between workspaces by cloning or through the CLI ([go-live checklist](https://docs.suprsend.com/docs/go-live-checklist)).

### MagicBell

- **Pricing** ([pricing](https://www.magicbell.com/pricing)):
  - Builder (free): **1,000 deliveries/mo**, 1 project.
  - Startup: $249/mo for 50k deliveries, then $0.0025 each.
  - **This fails the budget constraint** above 1k deliveries/mo.
- **In-app feed:**
  - `@magicbell/react` ships `Inbox`, `FloatingInbox`, `UserPreferences`, and `ToastContainer`. Styling uses importable stylesheets, class names, and `--magicbell-*` CSS variables ([React](https://www.magicbell.com/docs/libraries/magicbell-react)).
  - `@magicbell/react-headless` supports headless use ([react-headless](https://www.magicbell.com/docs/libraries/react-headless)).
- **Real-time:** WebSocket, through the JS Realtime client ([magicbell-js](https://www.magicbell.com/docs/libraries/magicbell-js)).
- **Auth:** The client always needs a server-generated user JWT ([API auth](https://www.magicbell.com/docs/api/authentication)).
- **Preferences:** Per-category channel preferences, through `/channels/user_preferences` ([magicbell-js](https://www.magicbell.com/docs/libraries/magicbell-js)).
- **Not covered in the pages checked:** retention and environments.
- **Shortlist:** Excluded on price.

### Others considered

- **Pingram (formerly NotificationAPI):** It has a React in-app popup over WebSocket and a hashed-user "secure mode" ([in-app docs](https://www.pingram.io/docs/channels/inapp)). Its current pricing page lists only email, SMS, and voice budgets, with a free tier of 3,000 emails/mo, and **does not price in-app** ([pricing](https://www.pingram.io/pricing)). In-app cost could not be checked from a primary source, so it is not shortlisted.
- **Engagespot:** No vendor pricing page was found in this pass. Not assessed.

## Shortlist (no winner picked)

### 1. Novu Cloud

- **Strengths:**
  - The only candidate with a cheap step between free and ~$50: $30/mo for 30k runs.
  - Billing is per run, not per channel, so adding email later does not double the bill.
  - A capable `<Inbox />` with fine-grained styling through `appearance`, plus snooze.
  - WebSocket real-time.
- **Trade-offs:**
  - Novu branding on Free.
  - 30-day Inbox retention on Free (90 days on Pro).
  - A 5-workflow cap on Free.
  - A 99% SLA on Free.
  - Auth is HMAC, which is simpler than a JWT but is a static hash per user that does not expire.

### 2. Knock

- **Strengths:**
  - Mature feed components and hooks.
  - The richest engagement states (seen, read, interacted, archived).
  - Unlimited environments and commit/promote content versioning.
  - Unlimited configurable feed retention on Free.
  - Signed-JWT auth (RS256).
- **Trade-offs:**
  - A cliff from free (10k messages) to **$250/mo**, with nothing in between. Above 10k messages, Cadence would be well over the ceiling.
  - Billing is per channel, so in-app plus email for the same event counts twice.
  - The in-app channel has no sandbox mode.

### 3. Courier

- **Strengths:**
  - Pay-as-you-go above free with no fixed fee.
  - Per-send billing covers all channels in a template.
  - Postmark routing via overrides.
  - JWT auth with scopes.
  - Drop-in inbox, popup, toast, and preferences components.
- **Trade-offs:**
  - Once you leave the free tier, **every** send is billed. 10k sends is about $50, and the ceiling is exceeded just above that.
  - Test-environment sends are billable.
  - You must call `listenForUpdates()` yourself for real-time.
  - You handle JWT refresh yourself.
  - Inbox retention is not documented on the pages checked.

SuprSend matches Knock on features (signed JWT with refresh, themable drop-in inbox, Staging Test Mode). It falls just outside the shortlist because its first paid step is $100/mo. If volume stays under 10k/mo, where all four are free, it is interchangeable with Knock.

## Open gaps

- Courier and SuprSend default inbox retention: not stated on the pages checked.
- Whether Knock's Free "unlimited feed retention" stays unlimited at scale: the pricing page says only "Unlimited, configurable".
- Cadence's expected Notifications per user per month. This drives which free tier is outgrown first, and it should be estimated before deciding.
