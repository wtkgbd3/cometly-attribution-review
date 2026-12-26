# cometly review: Pricing, Pros, Cons, and Who Should Actually Buy It

Cometly is a strong contender if you spend meaningfully on ads, generate leads or sales that can be tied to a CRM or payment system, and have someone who will act on the data. It is a weak fit if you want transparent self-serve pricing, a free trial, or a simple Shopify analytics dashboard that you can switch on this afternoon.

The most important thing to know before reading older reviews is that Cometly has changed. It began as a Facebook-ads tracking and attribution product, then positioned itself around B2B SaaS attribution. Its current homepage goes further: “Your AI marketing team that runs on autopilot, powered by accurate marketing & sales data.” You are no longer evaluating only an attribution dashboard. Depending on the plan, you may also be buying an AI-agent platform with implementation and ongoing tuning.

**Disclosure:** If you use my links to explore or buy Cometly, I may earn a commission. It does not add to your price. That also gives me a good reason to be direct about the drawbacks: an opaque quote, no free trial, and a setup process can all lead to buyer’s remorse if they do not fit how your company works.

You cannot complete a conventional self-serve checkout. The normal next step is to describe your business, discuss traffic and agents, and receive a quote.

[👉 Check Cometly’s current plans and request your quote](https://www.cometly.com/?fpr=li-d48998)

## Cometly pricing and plans: what is currently offered

Cometly’s current pricing page lists **Pro, Core, and Enterprise**, with **no published dollar prices**. Pricing is tailored to the traffic you track and the agents you run. The pricing FAQ describes a one-time setup with Cometly’s team followed by a monthly cost.

| Plan | Price and billing | Key differences | Get started |
| --- | --- | --- | --- |
| **Pro — Data Platform** | **Quote.** One-time setup followed by monthly cost; exact amount is not public | Tracking audit and setup with Cometly’s team; ad accounts, CRM and payments connected; on-site and server-side tracking; leads, calls and sales attributed to their sources; conversions sent back to ad platforms; dashboards and reporting; **90+ integrations** | [ Request a Pro quote and see whether you need agents](https://www.cometly.com/?fpr=li-d48998) |
| **Core — Data Platform + Agent Platform** | **Quote.** One-time setup followed by monthly cost | Everything in Pro, plus strategy and implementation, a plan for your first agents, setup live in **7–10 days**, ongoing reviews and tuning, Henry AI agent, ad agents, AI Search/SEO/content agents, outbound and sales follow-up agents, funnel and reporting agents, shared agent memory, and approval before anything is sent out | [ Discuss Core pricing and your first agent rollout](https://www.cometly.com/?fpr=li-d48998) |
| **Enterprise — Data Platform + Full Agent Platform** | **Custom quote.** Confirm setup, term and billing arrangements in writing | Everything in Core, plus agents for every department, custom internal apps, custom agent and integration builds, a dedicated solutions engineer and success manager, SSO, two-factor authentication, data warehouse sync, Snowflake and BigQuery support, higher traffic and AI usage, and first access to new features | [ Ask Cometly for an Enterprise quote](https://www.cometly.com/?fpr=li-d48998) |

**Pro can now be bought without the agents.** That matters if you only want attribution. The current pricing page explicitly says Pro is the Cometly data platform on its own and that you can move to Core later. Ask whether adding Core later would trigger another setup fee.

### Be careful with prices in older Cometly reviews

If you find a review saying Cometly has only Core and Enterprise, prices by pageviews with 20% off annual billing, or mentions a $600 monthly quote, you are looking at an older commercial structure.

A few concrete examples:

- One buyer on Reddit reported being quoted **$600 per month**. That is one buyer’s historical quote, not a current list price, and it predates the current Pro/Core/Enterprise structure.
- A directory has been reported with a **$199 per month** starting figure. Treat that as directory-reported information, not a dependable Cometly quote for your account.
- Older pages and reviews discuss **pageview tiers, 20% annual savings, and moving customers to the next tier after crossing a usage threshold**. The current pricing page emphasizes traffic and agents but does not publish a dollar tier schedule.

Cometly has described traffic in pageviews, where a tracked page load through the Comet Pixel or a server-side event counts as a pageview, and has estimated that a visit is usually about **1.5 pageviews**. Verify the counting rule in your own quote rather than using that estimate to calculate a contract commitment.

There is **no free trial** in the current offer. The rationale Cometly gives is that attribution has to be connected to your CRM and ad platforms before it can be evaluated meaningfully. The practical consequence is that you pay for setup and commit before seeing a month of results on your own traffic. I did not find a general money-back guarantee on the current pricing material. Do not assume one exists.

## What Cometly actually does

Underneath the new AI-agent packaging, Cometly is still an attribution and conversion-data platform.

### 1. It tries to connect ad clicks to revenue, not just form fills

The Comet Pixel captures on-site activity, while server-side events provide a second path that is less dependent on a browser pixel surviving. Cometly describes its tracking as cookieless and cross-device, with the goal of preserving one person’s journey across devices and sessions.

The commercially useful part is what happens after capture. Cometly connects touchpoints to leads in CRMs such as HubSpot and Salesforce and to paying customers in systems such as Stripe. That allows reports to follow a campaign beyond a lead or trial into:

- MQL and opportunity stages
- Closed-won revenue
- MRR and ARR
- Trial-to-paid conversion
- Customer value over time, when the necessary payment data is connected

Booked meetings from Calendly, Chili Piper and Cal.com can count as conversions, and call tracking can come through CallRail. For B2B companies where revenue happens weeks after the first click, this is substantially more useful than reporting form submissions as if they were the final outcome.

Cometly names customers including ClickFunnels, Trainual, Design Pickle and IndeVets. Those are vendor-published case-study signals, useful starting points for reference calls, but not a substitute for checking your own tracking.

### 2. It sends conversion events back to ad platforms

Cometly’s server-side Conversion API capability sends deal-stage-aware events to **Meta, Google, LinkedIn, TikTok, Microsoft, Reddit and Snapchat**. The point is to give bidding systems signals about qualified leads and customers, rather than only top-of-funnel actions.

Cometly has claimed Meta event match quality of up to **9.3 out of 10**. Treat that as a vendor claim and understand what event match quality measures: it helps indicate how well an ad platform can match an incoming event to a user. It does **not** prove that Cometly assigned revenue to the right campaign.

Some customer reviews describe striking match-score changes. One reviewer said their score went from **4.5 to 9.4**; another reported **5.2 to 9.3**. Those are self-reported individual outcomes. A higher score can help platform delivery and optimization, but it is not a guarantee of lower acquisition cost or higher revenue.

Google has additional requirements worth knowing before you buy. Cometly’s own Google Conversion API guidance says to:

- Enable enhanced conversions for leads in Google Ads.
- Confirm events are tracking accurately in Cometly.
- Wait at least **7 days** after events begin flowing before turning on data sharing.
- Use the appropriate offline conversion actions as secondary actions during setup.
- Wait for roughly **35–50 conversions** on the secondary offline conversion action before testing Google campaigns with a custom goal.

That is a good indication of what “server-side tracking” really involves. It is not only connecting an account and admiring a dashboard. Feed quality, event mapping, conversion actions and bidding goals all need attention.

### 3. It offers multiple attribution models

Cometly documents eight models:

- First touch
- Last touch
- Last non-direct touch
- Source-specific first touch
- Source-specific last touch
- Linear
- Linear paid
- U-shaped

Attribution windows run from **one day to lifetime**. Reports can be segmented by channel, campaign, ad, landing page, CRM stage or cohort. Customer journeys can be inspected at the account and contact level, and touchpoint history can be written onto deals in HubSpot or Salesforce.

That flexibility is valuable when a six-week sales process cannot be understood through last click. It also creates room for confusion. First-touch, lead-generating and pipeline-influencing views answer different questions. Before implementation, decide which model will govern budget decisions and which views are only diagnostic.

### 4. The agents are a separate buying decision

Core adds Henry and specialized agents covering ads, AI search, SEO, content, outbound follow-up, funnels and reporting. These agents share memory, and Cometly’s team helps plan, implement, review and tune them. Enterprise extends the approach across departments with custom apps and integrations.

One phrase deserves scrutiny: Cometly’s homepage describes a marketing team running “on autopilot,” while Core’s feature list says **approval before anything goes out**. Those are not necessarily contradictory—an agent can do most of the work and still require approval—but you should establish exactly where human approval is required.

In a demo, ask:

- Which ad platforms can the ad agents manage **today**?
- Which actions are recommended, and which can the agents execute?
- Which changes always require approval?
- What does the weekly human review include, and who performs it?
- What counts as an agent’s traffic or AI usage for pricing purposes?
- Can I start with Pro and add agents later without paying setup twice?

Do not pay for Core because the homepage sounds impressive. Pay for it if you can name the recurring work the agents will do, who will review it, and how you will measure whether it was worth the monthly difference over Pro.

## Cometly reviews: what the ratings actually tell you

The public review picture is more nuanced than a headline star score.

| Source | Snapshot reviewed | How much weight I would give it |
| --- | --- | --- |
| **G2** | **4.8/5 from 36 reviews**; 34 five-star ratings were reported in a distribution check. G2 also showed very few reviews arriving in the last 12 months | The best third-party signal for product experience, but a small sample with limited recent volume |
| **Trustpilot** | A current page snapshot showed **4.0/5 from 94 reviews**, with **five reviews in the previous 12 months** | Useful for support and customer-service anecdotes; weaker as evidence about the current SaaS-and-agents product |
| **TrustRadius, Capterra and similar directories** | TrustRadius had a single **6/10** rating rather than a meaningful average. A September 2026 check found no clear Capterra, GetApp or Software Advice listing | Too thin to use as the basis for a buying decision |

Trustpilot’s displayed score has varied considerably in checks made on different dates, with figures between roughly **3.6 and 4.1** and totals between **92 and 109 reviews** appearing in different snapshots. Reviews can be added or removed, so do not treat a competing article’s exact score as fixed. Trustpilot has also flagged that Cometly had not recently invited customers, meaning reviews might not be representative, and that it had not replied to negative reviews at the time of those checks.

The biggest interpretive problem is age and audience. Many reviews predate the B2B SaaS and agent positioning. They often come from agencies, ad buyers, funnel businesses and ecommerce sellers. They can tell you a lot about support, dashboards and tracking; they tell you much less about whether today’s Core agents will improve your marketing team’s output.

### What reviewers consistently like

G2’s review summary clusters praise around:

- **Clean, centralized cross-channel dashboards and report building** — the most frequently mentioned theme in that summary.
- **Accurate ad tracking and attribution**.
- **Reliable, human customer support**.
- **Easy day-to-day navigation** without an overwhelming interface.
- **Easy installation and setup**, although this praise is not universal.

Custom-event tracking also receives specific praise. Erick A. reported managing more than **$100,000 per month in ad spend**, said tracking worked accurately, and credited support with resolving an issue the same day. Another reviewer reported accurate tracking across substantial ad spend and liked seeing paid channels together in one dashboard.

Support is one of the strongest positive themes across platforms. Multiple Trustpilot reviewers mention a representative named Tom by name and describe onboarding, troubleshooting and report configuration that went well beyond an automated chatbot. Other reviewers praise the broader team’s responsiveness and say the dashboard gives them the important data without too much clutter.

### Where the complaints are

The negative feedback is not random. It falls into recurring categories:

- **Price and value.** A G2 review is bluntly titled “Not worth of it’s price.” A Trustpilot reviewer described Cometly as a tool with complicated options and pricing that was too high.
- **Changing or difficult setup.** A June 2024 one-star reviewer described setup processes changing and campaigns stopping tracking. Other buyers mention documentation that lags behind the actual app.
- **Pricing changes after signing.** At least one reviewer reported pricing changing after they signed. That is an allegation from a reviewer, not something I can independently verify, but it justifies putting renewal and upgrade terms in writing.
- **Complexity.** Buyers expecting a simple ad dashboard can find more options and configuration than they wanted.
- **Support inconsistency.** Most feedback praises support, but at least one 2024 reviewer said support was difficult to reach. A support team can be excellent for some customers without being uniformly available to everyone.

My read is that Cometly’s strongest evidence concerns **tracking, dashboards and human help when implementation goes well**. Its weaker evidence concerns **predictable pricing and current-product performance at scale**. With only a handful of recent reviews, public sentiment has not caught up with the company’s new direction.

## Where Cometly is genuinely good—and where it can disappoint

### Reasons to shortlist it

- **It connects ad spend to commercial outcomes.** CRM deal stages and Stripe revenue matter more to many B2B companies than lead counts alone.
- **It combines browser and server-side tracking.** That gives you a more resilient setup than relying on a browser pixel alone.
- **Its G2 feedback is unusually positive about day-to-day use.** A 4.8 average from 36 reviews is not definitive, but it is better product evidence than a single glowing case study.
- **Support appears capable of doing real implementation work.** Named reviewers repeatedly describe human help with onboarding, troubleshooting and dashboard setup.
- **The attribution model set fits longer sales cycles.** Eight documented models and windows from one day to lifetime give you ways to examine different stages of influence.
- **Pro offers an exit from agent overbuying.** If all you need is attribution, you do not have to buy the full agent platform on day one.
- **Core includes human involvement and an approval layer.** That is more credible than expecting autonomous agents to understand your offer, margins and sales process immediately.

### Reasons to hesitate

- **You cannot compare cost without a sales call.** That makes spreadsheet comparisons artificially difficult and increases the chance of anchoring on an irrelevant historical quote.
- **There is no free trial.** Setup and integration quality matter enormously, yet you pay to find out how well they work for your stack.
- **Setup is both a selling point and a complaint category.** Done-for-you onboarding can save weeks; changing requirements and stale documentation can still cause frustration.
- **Attribution will not reconcile perfectly everywhere.** Cometly, Meta, Google, GA4 and your bank statement use different rules and observation methods. Expect differences, and investigate unexplained changes rather than demanding identical numbers.
- **Your CRM and UTM discipline become part of product quality.** If campaigns lack consistent UTMs, lifecycle stages are messy, or sales teams create duplicate records, software cannot cleanly invent the missing history.
- **No backfill of events that were never recorded.** Attribution starts once tracking and systems are connected. It cannot reconstruct historical touchpoints your source platforms never captured.
- **Evidence outside G2 is mixed and dated.** Many reviews evaluate an earlier product and customer profile.
- **Security procurement may need extra verification.** A fact-sheet snapshot last updated May 16, 2026, and checked in October, listed SOC 2 Type I and Type II as **in progress**. That may have changed, so request current trust-center documentation rather than assuming certification.

## The break-even math: what quote can actually make sense?

Because there is no public price, return-on-investment math is more useful than searching for a leaked list price.

Suppose better attribution lets you identify campaigns that consume budget without producing closed revenue. You move money into campaigns with stronger gross-profit returns.

The following are **illustrative planning numbers, not Cometly prices or promised results**. They assume you can move 20% of ad spend and that the receiving campaigns produce **$3 in gross profit for each additional $1 spent**.

| Monthly ad spend | Budget moved at 20% | Potential additional monthly gross profit | What an all-in monthly cost would need to be |
| --- | ---: | ---: | --- |
| $5,000 | $1,000 | Up to $3,000 | Well below $3,000, with setup cost amortized into the calculation |
| $15,000 | $3,000 | Up to $9,000 | Well below $9,000 on the same basis |
| $50,000 | $10,000 | Up to $30,000 | Well below $30,000 on the same basis |

That last row is why attribution can look very attractive at high spend. It is also why you should not multiply the scenario blindly.

The gain appears only if someone acts. A person has to pause or rebuild weak campaigns, change creative, investigate sales quality, and move budget. If nobody does that work, you have paid for a sharper picture of the same results.

If you are considering **Core**, calculate agent value separately. For example, estimate how many hours of content briefs, follow-up, reporting or campaign analysis the agents will actually remove, then subtract the cost of reviewing and correcting their work. Do not count the same budget reallocation as both an attribution benefit and an ad-agent benefit.

A sensible internal hurdle is to require a conservative payback after setup, not a best-case payback on the demo’s best day.

## Cometly versus alternatives: choose by business model, not star rating

Competitors are easier to compare when you match them to the job you need done. Pricing below is informational; the important point is how each product is organized.

| Your situation | Direction worth considering | Why |
| --- | --- | --- |
| B2B SaaS with HubSpot or Salesforce, Stripe revenue, and a long CRM-driven sales process | **Cometly is a serious option**; also evaluate B2B attribution platforms such as Dreamdata or HockeyStack | Cometly’s CRM-stage and payment linkage fits this buying journey. Alternative evaluation is necessary because Cometly’s quote includes commercial and setup variables you cannot see upfront |
| Ecommerce store with no CRM pipeline, primarily wanting order-level attribution | Look first at store-oriented tools such as **Triple Whale, Northbeam or Polar Analytics** | These products are built around orders and store economics. Cometly’s own fact sheet has said pure ecommerce or DTC teams without a CRM may get more from Shopify-native attribution tooling |
| Direct-response lead generation where sales quality and offline conversion feedback are central | Compare **Cometly and Hyros** on your actual funnel | Both can be relevant, but compare implementation responsibility, offline event quality, pricing basis and the reports you will use weekly—not just event match scores |
| You want Northbeam’s more transparent entry pricing | Northbeam had published starting rates of **$1,500/month on Starter** and **$3,500/month on Professional** in pricing material checked in December 2026 | Cometly may justify a custom quote, but Northbeam gives you a visible benchmark before entering procurement |
| You do not have attribution capacity but also have nobody running ads | Do not assume attribution software solves the execution gap | An attribution platform can show where budget should move; someone still has to move it, unless you buy a separate execution service or the relevant agent capability proves itself in your demo |

Cometly’s Shopify App Store listing was reported as **unavailable** in an October 2026 check, although Cometly still listed Shopify, WooCommerce and BigCommerce integrations for businesses selling both SaaS and products. If you sell through Shopify, confirm the exact current integration and workflow on a call. Do not assume that a listed integration equals the full Shopify-native analytics experience you may have had in mind.

## Who should buy Cometly, and who should walk away?

**Buy or seriously negotiate for Cometly if most of these describe you:**

- Your ads generate leads, meetings, calls or trials that eventually become CRM opportunities or customers.
- You already use a structured CRM and can connect revenue through Stripe or comparable systems.
- Monthly ad spend is large enough that moving a small share of bad budget pays a meaningful fee.
- You need to send qualified conversion events back to several ad platforms.
- You value done-for-you setup and responsive human help enough to pay for them.
- Someone on your team will own the data and make weekly budget or funnel decisions.
- For Core, you have specific recurring workflows for the agents and a person accountable for reviewing their output.

**Look elsewhere if these describe you:**

- You want to know the full monthly cost from a pricing table before talking to sales.
- You need a free trial to prove value on your own data before paying.
- You run a pure Shopify or DTC operation with no CRM pipeline and primarily want order-based store analytics.
- Your ad spend is small enough that even a strong budget shift cannot cover the subscription and setup.
- Your tracking, UTMs and CRM stages are chaotic, and you are not prepared to clean them up.
- You expect AI agents to replace marketing strategy and supervision.
- You require a completed SOC 2 report immediately and cannot verify its current status.

## Before you sign: questions that protect your renewal

This is where an opaque quote becomes manageable. Ask for answers in the order form or contract, not only in a sales deck.

1. **What is the one-time setup fee, and what exact work does it include?** Specify CRM, payment platform, ad accounts, call tracking and offline conversions.
2. **What is the monthly charge at my current traffic and selected agents?** Include whether pageviews or other traffic units are the meter and how they are measured.
3. **What happens when traffic or AI usage grows?** Ask about warning thresholds, overages, tier changes and whether upgrades require your approval.
4. **What is the initial term, auto-renewal notice window and cancellation process?** Also ask whether monthly and annual commitments produce different pricing.
5. **Can pricing change at renewal, and how much notice will I receive?** Given the isolated historical complaint about pricing changing, this belongs in writing.
6. **Is setup really 7–10 days for my stack?** That timeframe is explicitly attached to Core’s setup on the current page. Confirm whether it starts after you provide access and data and what dependencies can delay it.
7. **What happens if tracking is wrong after launch?** Ask who investigates, response expectations, and whether fixes are included in ongoing support.
8. **Can I start with Pro and upgrade to Core without a second setup fee?** Also ask what a downgrade from Core involves.
9. **Which agent actions require approval, and what does the monthly tuning service include?** Request a concrete example using your channels.
10. **Who owns and can export the tracking and attribution data if I leave?** Confirm export formats and warehouse or API access, especially since Enterprise lists capabilities such as warehouse sync that should not be assumed on lower plans.
11. **Can you show a live report built from a funnel like mine?** During the demo, trace one lead from first touch through CRM stage and revenue. Then inspect a contact with multiple campaigns and an offline conversion.
12. **Can I receive current security documentation and reference customers?** Ask for two customers using the same CRM, similar ad spend and a sales cycle like yours.

[👉 Take these questions into a Cometly demo and request a written quote](https://www.cometly.com/?fpr=li-d48998)

## Final verdict

Cometly earns its strongest recommendation as **revenue-connected attribution for companies with a CRM and a sales process**, not as a universal replacement for every ecommerce analytics tool. Its G2 record supports the view that many customers find the tracking accurate and the interface manageable, and the volume of specific praise for human support is meaningful. The review sample is small and mostly older, so that confidence should be qualified rather than absolute.

The current agent platform makes the purchase bigger and more contextual. Pro lets you buy the data foundation without agents. Core is justified only when its implementation, ongoing tuning and specific agents are worth more than the incremental quote over Pro. Enterprise belongs on the shortlist when cross-department agents, custom builds, security controls and warehouse support are genuine requirements.

The deciding factor is not whether Cometly’s dashboard looks good in a demo. It is whether you can get a quote whose all-in cost—including setup and expected traffic growth—is comfortably below the budget and labor value you can realistically capture, with renewal terms you are willing to keep when the next invoice arrives.

If it passes that test, Cometly is a credible buy. If the vendor will not put usage, upgrade, renewal and setup boundaries in writing, walk away regardless of the star rating.

[👉 Visit Cometly, compare Pro with Core, and get your own quote](https://www.cometly.com/?fpr=li-d48998)
