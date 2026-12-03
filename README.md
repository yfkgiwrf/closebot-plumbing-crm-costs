# AI appointment setter for plumbing: what CloseBot costs, which CRM it actually books into, and when the $0 plan is the right call (full plan table)

CloseBot sells three plans. The free tier includes 100 agent messages a month at no charge, Business plans start at a 500-message ceiling and let you pay more to raise it, and the Agency plan is a flat **$397/month** built for marketing agencies that resell the service. A plumbing company with steady lead flow ends up on Business. A one-truck shop that wants to find out whether AI booking works at all should sit on the free plan until the messages run out.

The price is the easy part. The part that decides whether CloseBot fits your shop is what it connects to. Its plans page names **HubSpot and HighLevel** as the native integrations, and its documentation describes agents that qualify leads and book inside those CRMs. Nothing on the pricing page or in the help docs describes a phone-answering product or a Jobber, Housecall Pro or ServiceTitan connection. If your actual requirement is "the phone gets answered at 11pm and the job lands in ServiceTitan", read the integration section below before you type in a card number.

> **Which plan fits:** one truck and a handful of enquiries a week → free plan, 100 messages, $0. Already running HighLevel or HubSpot with steady inbound volume → Business, priced by the message ceiling you pick. The $397 Agency plan exists for the agency managing your leads, not for the plumbing company itself.
> 👉 [Start on CloseBot's free plan and see how far 100 messages get you](https://app.closebot.com/a?fpr=li87)

## CloseBot's plans, side by side

| Plan | What you get | Price and billing | Who it suits | Start |
| --- | --- | --- | --- | --- |
| **Free** | 100 agent messages/month included, 1 MB knowledge library, build your own agents | **$0**; $0.08 per message beyond 100 | Testing the idea, one-person shops with tiny volume | [Start free](https://app.closebot.com/a?fpr=li87) |
| **Business** | 500 messages/month at the base ceiling; raise the ceiling to raise the monthly fee and lower your effective per-message cost | Monthly, scaled to your message ceiling; overage billed at 2× your in-plan rate from your wallet | Plumbing companies already running HighLevel or HubSpot | [See Business pricing](https://app.closebot.com/settings?tab=subscription&plan=business&toggle=monthly&fpr=li87) |
| **Agency** | Unlimited agents and sources, re-bill all usage costs, white-label client portal, 50+ extra templates, 24/7 human support | **$397/month** | Marketing agencies serving plumbing and home-service clients | [See the Agency plan](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

CloseBot's plans page also advertises unlimited team seats, unlimited training uploads and up to 100k AI replies across its paid tiers. Every paid plan comes with a **7-day trial** before the first charge, and there are **no refunds** once you're billed.

## The costs that don't show up in the plan price

CloseBot bills per message, not per call or per minute, and three line items sit outside the headline number.

| Detail | What CloseBot states |
| --- | --- |
| Free plan overage | $0.08 per message past the 100-message cap |
| Business plan overage | 2× your in-plan rate, drawn from your wallet |
| Agency per-message rate | Plans page quotes $0.012; the help doc quotes $0.006 |
| Knowledge library | 1 MB included, add-on storage $0.10–$3.00 per MB/month |
| AI provider tokens | **Not included.** V2 requires your own OpenAI or Anthropic API key |
| Trial | 7 days on any paid plan |
| Refunds | None |

The API key line is the one people miss. Whatever you pay CloseBot, you also pay your model provider directly for the tokens behind every reply. On the free plan that turns "free" into "a small OpenAI bill", which is fine for testing and worth knowing before you promise a client a fixed price.

There's also a counting quirk worth understanding. CloseBot's plans page states that one message equals one segment, unless you're using the Agent Node with the unlimited option unlocked, in which case you're billed token costs and a single message can consume more than one segment. Simple replies are cheap. Agents with lots of tools attached are not, and that's a design choice you control.

## What 500 messages actually buys you

A booking conversation is never one message. Your agent asks what the problem is, whether water is actively running, which fixture or line is involved, what the address is, offers two slots, confirms one, and summarises. Eight to ten agent replies is realistic for a clean booking, more when the homeowner goes quiet mid-thread and the agent follows up.

At ten replies per booking, 100 free messages covers roughly ten bookings a month. A 500-message Business ceiling covers about fifty. A three-truck shop fielding 60 inbound conversations a month at nine replies each needs about 540 messages, so it sits roughly 40 messages over the base ceiling and pays the 2× overage rate on that slice.

That arithmetic is an estimate built on CloseBot's stated message rules, not a published figure, and the variable you control is how talkative you build the agent. Keep the qualification script tight and the same ceiling covers more jobs. Let the agent chase every "just checking" enquiry with a five-message nurture sequence and it won't.

Per-minute billing is easier to forecast for phone work, which is why the two models are worth comparing directly. LobbyStack charges $30/month for 150 voice minutes and $0.20 for every minute after that, or $100/month for 500 minutes at $0.18 overage, with 20% off annual billing and no setup fee. Three-minute calls map neatly onto that budget. Message billing maps onto how long your conversations run.

👉 [Check the current Business plan price at your message ceiling](https://app.closebot.com/settings?tab=subscription&plan=business&toggle=monthly&fpr=li87)

## What a plumbing shop needs, and where CloseBot's published material stands

Plumbing is the one home-service trade where a single lead type, the emergency, can be worth five to ten times a routine call and needs a completely different response path. A burst pipe at 9pm on a Friday doesn't get three quotes. Sewer line work, water heater replacement and whole-house repiping run into the thousands, and the window to win them is measured in minutes. One 2025 trade survey cited in industry coverage puts more than 68% of residential plumbing calls outside standard business hours, which is the whole reason this category exists.

So the checklist for any AI appointment setter in this trade is short and specific. Here's how CloseBot's published material lines up against it.

| Requirement | What CloseBot publishes |
| --- | --- |
| Answers the phone after hours | Not described. Plans and docs cover message-based agent conversations; no voice product is listed |
| Emergency vs routine triage | You build it. Agents run on your own instructions, tools and actions; nothing plumbing-specific ships with it |
| Writes the job into field service software | Native integrations are HubSpot and HighLevel. Jobber, Housecall Pro and ServiceTitan are not named |
| Confirmation and reminder texts | Not described on the pages reviewed |
| Human handoff when the agent is stuck | Not described on the pages reviewed |

Read that table as "what to interrogate on a sales call", not as a verdict. CloseBot is a builder. You or your agency write the qualification logic, and a well-built agent can absolutely ask about water pressure, visible flooding and whether the main line is backing up before it offers a slot. What it won't do is arrive with that script pre-loaded, and the plumbing-specific integrations that make a dispatch workflow painless aren't in its published list.

The speed argument still applies to whatever you build. Benchmarks published by ServiceTitan in March 2026 and quoted by one review site put the booking-rate penalty for replies slower than 10 seconds at roughly 22%, and a message-based agent that answers in two seconds clears that bar comfortably.

## What users actually say

CloseBot's Trustpilot page is mixed and small. The recurring complaints are complexity and churn: one reviewer calls it "too complicated and features are constantly changing", another reports a support issue that went unresolved for months. A third review is positive specifically because it does things HighLevel's built-in AI doesn't.

On G2, a founder working with service clients describes the same shape from the other side. CloseBot responds immediately, keeps the conversation going and qualifies people without sounding robotic, and connecting it to GoHighLevel made the flow consistent. His stated dislike is the learning curve: "It's not something you can just switch on and expect perfect results."

The pattern across both is consistent. People who connect it to HighLevel and keep the logic simple report it working. People who expect a plug-in-and-go receptionist bounce off it.

## Who should not buy CloseBot

A solo plumber who takes fewer than 20 inbound enquiries a week and already answers the phone within two minutes doesn't have the problem this solves. Neither does a shop whose leads all arrive as phone calls and whose entire workflow lives in ServiceTitan. In both cases you'd be paying for a conversation platform and then rebuilding the plumbing parts yourself.

The same logic rules out the Business plan for anyone still testing. Start free, watch how many messages a real week consumes, and only then pick a ceiling. Going straight to a paid tier to "save setup time" is the mistake that shows up in the one-star reviews.

Where CloseBot earns its money is a specific setup: leads arriving as messages and web enquiries, a GoHighLevel or HubSpot account already in place, an agency or an in-house operator willing to write the qualification logic once and refine it weekly. Under those conditions the free plan is a genuinely useful trial and Business is a cheap way to stop losing enquiries that never got a reply.

👉 [Compare all three CloseBot plans on one page](https://closebot.com/plans?fpr=li87)

## CloseBot next to the voice-first options

If what you actually need is a system that picks up the phone and books the job, the comparison set looks different. These are published prices and stated capabilities, nothing more.

| Platform | Price | What it does | Fits |
| --- | --- | --- | --- |
| LobbyStack | $30/mo for 150 voice minutes, $0.20/min after; $100/mo for 500 minutes, $0.18/min after; annual billing 20% less, no setup fee | Inbound voice booking into Google Calendar, Cal.com or Calendly, with confirmation and 24-hour reminder texts | Solo and small shops that mainly need calls answered |
| Nard.ai | From $149/mo | Inbound calls, texts and social DMs in one dashboard; Housecall Pro and Google Calendar | Small teams and one-person operators |
| CallQore AI | From $299/mo | Voice agent with emergency severity routing straight to the on-call tech; Jobber, Housecall Pro, ServiceTitan | Mid-size plumbing companies |
| LeadPilot | $499/mo | Managed AI receptionist, configured around your qualification rules and handoffs | Shops that want the work done for them |

CloseBot is the cheapest entry point on this list by a wide margin and the only one built as a platform rather than a receptionist. That's the trade: less plumbing-specific machinery, more control, and a lower floor on cost.

## Five things that decide whether this works after you sign up

1. **Do the onboarding properly.** Skipping the kickoff call and improvising the workflow is the most common way these deployments underdeliver. Map your intake questions before you build anything.
2. **Filter non-buyers out of the message budget.** Vendor calls and job applicants will happily eat through 500 messages. Build the exclusions on day one.
3. **Review the funnel weekly.** Where do conversations die? Which question loses people? A setup nobody looks at stops improving within a month.
4. **Don't override the agent constantly.** Constant manual intervention trains the system to defer rather than decide. Set clear rules and let it run.
5. **Add a review request after the job.** Service-completion review prompts are one of the cheapest wins in an automated booking flow.

## FAQ

**Can CloseBot handle a burst pipe or sewage backup at 2am?**
Only in the sense that you can build the triage logic into the agent. CloseBot doesn't ship a plumbing emergency protocol, and its published material doesn't describe a phone-answering product. Ask sales to demonstrate the exact emergency flow on a call before you commit.

**Does it connect to ServiceTitan, Housecall Pro or Jobber?**
Not according to its published integrations, which name HubSpot and HighLevel. If your dispatch board is ServiceTitan, confirm the connection in writing during the trial.

**Can the agent quote prices on the phone?**
You control the instructions and tools, so you can give it approved ranges. Anything binding should wait for an on-site diagnosis, which is the same rule the managed services in this category follow.

**How does overage work?**
On the free plan you pay $0.08 per message past 100. On Business, anything past your ceiling is billed at twice your in-plan rate from your wallet, so a bad month costs more per message than a good one.

**Is there a refund?**
No. CloseBot offers a 7-day trial on paid plans and no refunds after billing, so use the trial to test the actual workflow rather than the demo.

## Which plan, by shop size

**One truck, under 20 enquiries a week:** free plan. 100 messages is roughly ten bookings' worth of conversation, and that's enough to judge whether the logic works before you spend anything.

**Three to five trucks, already on HighLevel or HubSpot:** Business. Pick a ceiling from a real week of message volume, not a guess, and keep the qualification script short so the ceiling stretches further.

**Multi-trade or multi-location with an agency running your lead gen:** the Agency plan at $397/month, because re-billing and the white-label portal are the point. Confirm the per-message rate with CloseBot first, since its plans page and help doc quote different numbers.

Two things to nail down before you pay: how many messages your real conversations consume during the trial week, and whether the CRM you actually dispatch from is supported. Get both answers and the plan choice makes itself.

👉 [Start with the free plan, then move to Business when you hit the ceiling](https://app.closebot.com/a?fpr=li87)
