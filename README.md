# GHL Missed Call Text Back AI Setup: Two Ways to Configure It, the 20-Second Timeout That Decides Whether It Fires, and How to Hand the Reply to an AI Agent

Missed Call Text Back ships inside GoHighLevel on every plan, Starter included at $97/month, with no separate feature fee. The recurring cost is the SMS itself, billed per 160-character segment through GoHighLevel's LC Phone messaging.

Three settings decide whether it works: the Incoming Call Timeout (20 seconds), whether the built-in toggle and a workflow are running at the same time (they shouldn't be), and whether your message carries an opt-out line.

The demand side is well documented. A 2016 study by 411 Locals tracked calls to 85 small businesses for 30 days and found 62% went unanswered, with 38% reaching voicemail and 24% getting no response at all. Pew Research reported in December 2020 that about eight in ten Americans don't answer calls from numbers they don't recognize. A 2025 CallRail survey of 1,000 US adults found 78% had abandoned a business after an unanswered call.

What follows covers the five-part flow, both setup paths, four ways to keep your current number, the copy that gets replies, the A2P items that decide delivery, and where an AI layer takes over once someone answers your text.

> **Quick pick:** most readers should run the workflow version with the native toggle switched off, and put the AI layer on CloseBot's free plan, which includes 100 messages a month. Move to a paid tier once you're past that ceiling or reselling to clients. 👉 [Start free on CloseBot](https://app.closebot.com/a?fpr=li87)

## What the AI layer costs: CloseBot's three plans, and GoHighLevel's $97 on top

Two separate bills are involved. GoHighLevel charges $97/month for Starter and includes Missed Call Text Back in it. CloseBot sits above that as the conversation layer that answers replies, qualifies the caller and books the slot, and it bills on message volume rather than seats.

| Plan | Who it fits | Pricing and message economics | Billing | Start |
| --- | --- | --- | --- | --- |
| Free | One-person shops, low volume, anyone testing whether an AI can hold a real conversation before paying | $0, with 100 messages/month included; $0.08 per message beyond that | Monthly or annual | [Open the free plan](https://app.closebot.com/a?fpr=li87) |
| Business | Businesses running their own agents, where message volume is predictable | Message costs sit inside the plan price, with wallet-based overage protection if you go past your limit | Monthly or annual | [Check the Business plan](https://app.closebot.com/a?fpr=li87) |
| Agency | Agencies building done-for-you AI services and reselling them | Billed per message and re-billed to clients at your markup; client wallets top up through your Stripe account | Monthly or annual | [Open the Agency plan signup](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Two things worth confirming before you compare numbers. CloseBot's plans page states that bring-your-own-key isn't supported, for security reasons, and that AI provider token costs aren't billed on top; older documentation described a BYOK model where you paid Anthropic or OpenAI directly, so check which applies to your account. Message metering also changes with the Agent Node: one message equals one segment normally, but an agent with many tools and long instructions gets billed on token costs instead, which can mean more than one segment per message.

I couldn't verify current Business and Agency list prices from CloseBot's public pages, so the table shows the billing structure rather than a headline figure. The exact amount appears when you open the plan.

## What actually happens between the missed call and the booked job

Five parts run in sequence, and only the first one is about the phone.

1. Someone dials your business number and nobody picks up, or it's after hours. The call logs as missed.
2. A text goes out from the number they just dialled, usually inside a minute, so it lands in the same thread as their call. HighLevel tries the called number first; if that number can't send SMS, it falls back to a number you've successfully messaged that contact from before, then your default outbound number, then any other eligible number in the location.
3. They reply, usually in one sentence: a quote request, a question about Thursday, a price question.
4. An AI agent or a person answers from your services, pricing and calendar. Anything it can't handle goes to a human.
5. The appointment gets booked, reminders fire, and the contact lands in your pipeline tagged as a missed call that converted.

The text opens the conversation. Whether anything is standing behind that door decides whether you booked a job or just sent a notification.

## Path 1: the native toggle, about five minutes

Open your sub-account, go to **Settings → Phone System → Voice**, then **Voicemail & Missed Call Text Back** and **Missed Call Text Back** in the side panel. Tick **Enable Missed Call Text Back**, click **Customize** to write the message (merge fields like `{{contact.first_name}}` work), send yourself a test from the field below the editor, then save. The Incoming Call Timeout sits in the same panel.

You get one text per missed call, every missed call, any hour of any day. You don't get business-hours branching, tag-based duplicate suppression, or any way to stop the reply from triggering account-wide AI SMS handling. That last point catches people: turning on AI conversation with SMS at the account level makes the bot answer every inbound text in the account, not just the missed-call replies.

## Path 2: the GHL missed call text back workflow

Go to **Automations → Workflows → Create Workflow**, then either start from scratch or search the template library for the pre-built Missed Call Text Back recipe.

- Trigger: **Call details**.
- Filters: **Call Direction** = incoming; **Call Status** = no-answer, busy and voicemail.
- **Allow Re-Entry** = off, so a caller who rings three times gets one text.
- Action: **Send SMS** with your copy.
- Optional: an **If/Else** before the SMS step, built from **Current Day of the Week** and **Current Hour**, so after-hours callers get different wording or get skipped entirely.

Publish, then call the number from a mobile and let it ring through to voicemail. Confirm the text lands within 30 seconds.

Does building this cost anything extra? No. The feature carries no fee on any plan, and you pay per SMS segment the same way you would with the toggle. 👉 [Set up the AI layer on CloseBot](https://app.closebot.com/a?fpr=li87) once the workflow is sending cleanly, and let the agent handle what comes back.

## Three settings that decide whether any of this fires

**Turn the built-in toggle off before you publish the workflow.** With both running, the caller receives two texts. The built-in default message also carries no STOP line, which matters for the compliance section below. The switch lives at Settings → Phone System → Voice.

**Set Incoming Call Timeout to 20 seconds.** HighLevel's own guidance is 10 to 20 seconds. Push it longer and calls can reach the carrier's voicemail before HighLevel registers a miss, which skips the workflow entirely.

**Add the tag-and-wait dedupe.** Put an If/Else right after the trigger that checks whether the contact already carries the tag `missed-call-texted`; if yes, stop the workflow. If no, send the SMS, add the tag, wait 20 minutes, then remove the tag. Repeat callers inside that window get nothing, and the tag clears itself afterwards.

One behaviour to test rather than assume: whether a call that lands in voicemail counts as missed can vary with how the outcome gets classified, particularly when the caller leaves a message. Keep voicemail in your trigger filters and check it on your own number with a real recording.

## Keeping your existing number: four options and what each one costs you

The workflow only fires on calls that arrive at a GoHighLevel number. If your main line lives with another carrier, you have four routes.

1. **Port the number into HighLevel.** Fill in the porting form and all inbound and outbound traffic moves to HighLevel.
2. **Forward your number to a GHL number.** Buy a GHL number first, then set forwarding with your current carrier following their documentation. Your team loses the ability to answer from the original number; every call lands in HighLevel instead.
3. **Use a dedicated tracking number.** Swap the number on your ads, Google Business Profile listing and website for a GHL tracking number and leave the main business line alone. Marketing calls trigger the AI, the front desk keeps answering the phone it always answered.
4. **IFTTT plus a webhook.** Detect missed calls on the existing line and fire a webhook that starts a HighLevel workflow, leaving the phone system untouched. This needs an IFTTT subscription and a one-time webhook setup.

Two hard limits apply to all four. Forwarding is configured with your carrier, not inside HighLevel. And calls that come through a Google Business Profile tracking number work with the feature as well, which makes option three the cheapest way to test it without touching your main line.

If you're adding numbers or routing across several locations, that's the point where a dedicated agent starts paying for itself. 👉 [See CloseBot's current plans](https://app.closebot.com/a?fpr=li87) before you buy a second number.

## The message: three sentences, 160 characters, one opt-out line

A good missed-call text does three jobs: acknowledge the call, ask a question, offer a way forward. Anything longer reads like marketing and gets ignored, and "we'll call you back" gives the caller no next step at all.

Keep it under 160 characters so it bills as one segment. Merge fields that expand past that length, or any Unicode characters, push it into multiple segments. Check that the contact actually has a first name stored, because an empty field sends a blank.

Two templates you can paste in and adjust:

> Hi {{contact.first_name}}, sorry we missed your call. What can we help with? Reply here or grab a time: [link]. Reply STOP to opt out.

> Hi {{contact.first_name}}, we're closed until 8am. Tell me what you need and I'll get it queued for the morning. Reply STOP to opt out.

The STOP line isn't in HighLevel's built-in default message, and you won't find it in most tutorials either. Adding it is a compliance recommendation from practitioners working on A2P submissions rather than a stated HighLevel requirement, and it costs you 22 characters.

## A2P 10DLC decides delivery, not the workflow

US local numbers need A2P 10DLC registration before missed-call texts deliver reliably; toll-free numbers need toll-free verification instead. Without it, delivery rates drop and failed attempts show up in the contact's conversation with a reason attached, which is at least visible rather than silent.

If a registration comes back with error 30923, the fix is in your forms, not your messaging. Every SMS consent checkbox on your forms, surveys and booking pages has to be optional and unticked by default, and the form has to submit without it. Split consent into two boxes, one for marketing texts and one for everything else. Resubmission is free.

On consent itself: no HighLevel or carrier documentation states that an inbound call counts as consent to receive a text. Keep the message to one reply about the call they just made, leave offers out of it, and list that copy as a campaign sample message in your registration.

Opt-outs and do-not-disturb settings are respected by the system, so a contact who replied STOP earlier gets nothing, and the workflow will look like it failed when it didn't. 👉 [Start with the free CloseBot plan](https://app.closebot.com/a?fpr=li87) while your A2P registration clears, and have the agent ready before the first text goes out.

## Where the AI takes over, and the three numbers to watch

HighLevel's own Conversation AI can answer replies, and it's the cheapest way to keep the thread alive. The scoping problem from Path 1 applies: account-level AI SMS replies answer everything, so if you want the agent confined to missed-call conversations, turn the native toggle off and route through the workflow instead.

CloseBot connects to HighLevel natively, and the integration pattern most setups use is two workflows: the first sends the opening text and tags the contact, the second triggers on Customer Replied with the SMS channel and that tag, then posts to the agent so it can qualify and book. The agent's job starts where the text ends, which is exactly the gap that a one-off auto-reply leaves open.

Three numbers tell you whether any of it works, and they belong on the dashboard you already review weekly. Texts sent should track missed calls one for one. Replies rise and fall with the quality of your copy. Appointments booked from the thread is the only one that covers the platform cost. Tag every contact that comes through the workflow so your pipeline report shows what those missed calls turned into.

## Picking your setup

If you want one automatic text and nothing else, the native toggle is five minutes of work and it's free. If you care about duplicates, after-hours wording, or handing the conversation to an AI, the workflow is the only path that does all three, and it means switching the toggle off first.

On the AI side: the free plan covers 100 messages a month, enough to find out whether the agent handles your actual enquiries. Business makes sense once the volume is yours and predictable, since message costs sit inside the plan price. Agency is for reselling, where per-message billing and a white-label portal are the whole point.

Two things to confirm before you pay for anything. Your number can send SMS and has cleared A2P, otherwise the best agent in the world answers nothing. And check whether the AI layer bills per message or per seat, because that single difference decides whether a busy month costs you $30 or $300.

👉 [Compare CloseBot's plans and start free](https://app.closebot.com/a?fpr=li87)
