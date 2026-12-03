# CloseBot HubSpot Marketplace: Is It a Native App? What the Free Plan Covers, What Business and Agency Cost, and Who Should Skip It

CloseBot is a native OAuth app listed in the HubSpot marketplace, with three subscription tiers: Free, Business and Agency. The free tier costs nothing and asks for no card; Business and Agency each come with a 7-day trial. HubSpot's listing publishes no prices, and CloseBot's own numbers changed more than once during 2026, so the dollar figures below are the ones circulating publicly and are worth re-checking on the checkout page before you commit.

The rest of this article covers what each tier actually limits, the two permission settings that decide whether an install does anything useful, and the cases where CloseBot is the wrong purchase.

> **Quick verdict:** A single business should start on Free. 100 AI replies a month is enough to judge whether the conversation quality holds up on your real leads, and it costs nothing to find out. Move to Business once you're consistently above that ceiling and want the template library and human support. Agency only pays off if you're reselling AI appointment setting under your own brand.
> 👉 [Start free on CloseBot and connect your HubSpot portal](https://app.closebot.com/a?fpr=li87)

## Plans compared: what Free, Business and Agency actually give you

All three tiers appear on the HubSpot listing. Only the trial lengths are published there: Free is "100% free, no credit card needed," Business and Agency each list a 7-day free trial.

| Plan | What you get | Price | Best for | Entry |
| --- | --- | --- | --- | --- |
| **Free** | 100 AI replies/month, 1 user seat, 1 MB knowledge storage, unlimited portal connections | $0, no card required | One-person businesses testing conversation quality | [Free plan](https://app.closebot.com/a?fpr=li87) |
| **Business** | 500-message monthly ceiling on a slider you can raise from 100 to 100K+, 15+ prebuilt agent templates (50+ on annual), 1 seat included, extra seats $5 each, 1 MB storage with paid expansion | Not shown on the listing. Publicly reported at $64/mo monthly and $97/mo in a September 2026 CloseBot post, with annual equivalents around $53–$81/mo | A business running its own inbound pipeline | [Business trial](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Unlimited agents and sources, white-label client portal, client wallets with your own markup on messages, 15+ templates | Reported at $397/mo. Per-message wholesale rate is quoted at $0.006 in the help docs and $0.012 in third-party write-ups | Agencies and HubSpot partners reselling AI setters | [Agency trial](https://app.closebot.com/a?fpr=li87) |

That price column is messy on purpose. HubSpot's listing states plainly that the pricing shown is for display only and that buyers should contact the partner for current numbers. A third-party review from November 2026 found the plans page HTML still carrying "Core $64/mo" while a September 2026 CloseBot post announced $97/mo, and the help center still describes an older structure entirely. Anyone quoting you a single firm number without checking the checkout page is guessing.

## What the app does once it's connected

Three jobs, all inside HubSpot rather than in a separate dashboard:

1. **Qualification across whatever channels your portal already runs.** Live chat, SMS, email, Facebook Messenger and custom conversation providers. The agent asks your qualifying questions and holds the thread instead of running a decision tree that collapses on the first unexpected reply.
2. **Booking, rescheduling and cancelling meetings on HubSpot calendars.** Everything stays logged in HubSpot, not in a second system your reps have to check.
3. **Writing back to the record while the conversation is happening.** Contact properties and list memberships update mid-chat, and the actions land in the activity feed.

The data model matters here. Contact data stays in HubSpot. CloseBot subscribes to app webhook events to hear about changes and calls the HubSpot API to set fields, reply to messages and book appointments. Contacts, conversations, lists, meetings and owners all sync between the two.

Two features are easy to miss and worth trying during a trial. The **Testing Portal** lets you preview how the agent will answer a given lead and which properties, lists and calendars it would touch before anything goes live. **List and channel filters** decide who the agent is allowed to talk to at all, so you can exclude newsletter subscribers or restrict it to live chat only.

## How far the free plan goes, and when the meter starts running

Every message the agent sends counts against the ceiling. A qualification thread that runs eight agent turns consumes eight of your hundred, so the free tier realistically covers a handful of real conversations a week, not a department's inbound volume. It also caps you at one user seat, one agent and 1 MB of knowledge storage, which is roughly 1,000 pages of text according to CloseBot's own docs. The help docs add a five-action cap on flows and access to two of the five supported AI providers.

Go over 100 on the free tier and messages continue at $0.08 each on a pay-as-you-go basis. On Business, the ceiling starts at 500 and is adjustable upward, with overage billed at **2x rate from a prepaid wallet** rather than the agent going quiet on a live lead. If you're regularly paying overage on Free, the arithmetic already points at Business.

👉 [Create a free CloseBot account and see what 100 replies covers on your own leads](https://app.closebot.com/a?fpr=li87)

## Installing it: the admin permission and the checkbox

Setup is an OAuth handshake, which means whoever clicks Connect needs permission to install apps in that HubSpot portal. For a business owner that's a non-event. For an agency working inside a client's portal, it's the step that turns a one-minute job into a two-day email thread if authorization wasn't arranged beforehand.

The second trap is a single checkbox. If you don't grant CloseBot permission to create and update fields, the agent will still hold conversations and book meetings, but your contact properties and lists won't be written back automatically. You'd be maintaining records by hand, which removes a large part of the reason to install it.

The flow itself:

1. In CloseBot, open **Sources** and add a new source.
2. Choose **HubSpot** and click **Connect**. An OAuth popup opens.
3. Pick the HubSpot workspace you want to authorize.
4. Approve the permissions in the HubSpot tab and scroll to the bottom to confirm.
5. Name the connection so you can tell portals apart later.
6. Tick the box allowing CloseBot to create and update fields.
7. Click **Add Source**.

CloseBot advertises "30 seconds or less." With portal admin access already in hand, that's close to accurate; the marketing is in the framing, not the mechanics.

👉 [Start the 7-day Business trial with your portal already connected](https://app.closebot.com/a?fpr=li87)

## Where CloseBot stops: channels, voice, support

This is the part most reviews skip, and it decides more purchases than any feature list.

**CloseBot doesn't connect SMS or Facebook Messenger itself.** It answers messages HubSpot passes to it. If your SMS channel isn't already wired into the portal, there's nothing for the agent to reply to.

**It's text only.** No voice, no phone calls.

**It doesn't do support triage.** The product is built for sales qualification and booking. If your main problem is ticket deflection or routing customer service conversations, this is the wrong category of tool, and CloseBot's own comparison material says as much when it positions itself against support-first platforms.

**Language coverage needs a test.** The HubSpot listing shows Dutch, English, Portuguese and Spanish. CloseBot's site claims 40+ languages. Those aren't necessarily contradictory (interface versus conversation), but if your leads write in something outside the four listed, verify it during the trial rather than after.

## CloseBot vs HubSpot Breeze AI

Breeze is HubSpot's own AI layer and it's included in the platform you're already paying for. CloseBot's argument is narrower: Breeze can draft suggested messages and automate Q&A, but it isn't built for extended qualification and booking conversations. A third-party comparison puts it similarly, with Breeze assisting your team across the platform while CloseBot takes over inbound qualification as a dedicated sales agent.

|  | HubSpot Breeze AI | CloseBot |
| --- | --- | --- |
| Scope | Assistance across the HubSpot platform | Inbound sales qualification and booking only |
| Where conversations run | Inside HubSpot's own surfaces | Across HubSpot's connected channels, driven by your flows |
| Best fit | Teams wanting AI help inside the tools they already use | Teams whose bottleneck is unqualified or unanswered inbound leads |

Both of those characterizations come from CloseBot and from third-party reviewers, not from HubSpot. If your need is light assistance inside the CRM, Breeze is already there and costs nothing extra. If leads sit unanswered for hours and nobody qualifies them, that's the gap CloseBot is selling into.

## The pricing trap: two structures are still in circulation

CloseBot's help center still publishes a per-job-flow structure: $64 for one flow, $197 for three, $297 for ten, $397 for unlimited. The current plans page is a different shape entirely, with a single Core business tier and a message slider that adjusts price by volume.

Those two structures can't both be current, and the $64/$197/$297/$397 sequence is not the price of the plans in the table above. Before you budget, ask support which structure applies to the account you're opening. This is also why the Business figure above is written as a range: the entry price has moved at least twice in 2026, and a review from November 2026 reports that monthly plans carry no contract while the terms state no refunds, including on annual plans and wallet balances.

## What to confirm before you pay

Match the tier to your monthly reply volume, not to the feature list:

- **Under 100 AI replies a month, or still testing:** Free. One agent, one seat, real HubSpot portal, no card.
- **Consistently above 100, running your own pipeline:** Business. The 500-message ceiling with a 2x overage rate is more forgiving than a hard stop, and the template library plus human support is what you're paying the difference for.
- **Building AI setters for clients and rebilling them:** Agency. White-labeling and markup don't exist on the Business track, even during the trial, so testing the wrong tier tells you nothing.

Two checks before checkout: confirm the actual price on the billing page rather than in a blog post or help article, and confirm that the SMS, chat or Messenger channel you care about is already live in your HubSpot portal, because CloseBot can only answer what HubSpot sends it.

👉 [Check the current CloseBot plans and start the 7-day trial](https://app.closebot.com/a?fpr=li87)
