# hihello enterprise demo: who needs Enterprise, what the booking form asks, whether Business is enough, and what five seats cost

HiHello Enterprise has no published price and no self-serve trial. It starts at 100 users, and the only way to get a number is to book a demo. If your team is between 5 and 100 people, that call probably isn't for you: Business runs $5 per user a month billed yearly ($60 per user a year) with a five-seat minimum, so five people cost $300 a year.

What follows covers the demo path itself: the fields on the form, what the implementation team scopes on the first call, where the Enterprise line actually falls, and the billing terms that decide whether cancelling hurts.

> **Fast pick**
> - **5–100 users, marketing-led rollout, CRM sync and managed signatures:** Business, $60 per user a year, $300 a year at the five-seat minimum.
> - **100+ users, or IT requires SAML SSO, SCIM or domain lockdown:** Enterprise, quote only. 👉 [Book the Enterprise demo and get the rollout scoped](https://hihello.com/contact?via=puy9h1)
> - **One person:** Personal is free, Professional is $72 a year if you want branding and analytics.

## All four plans, as listed on HiHello's pricing page

| Plan | Who it's for | Core allowances | Price and billing | Purchase |
| --- | --- | --- | --- | --- |
| **Personal** | 1 person keeping a card and signature for themselves | 2 digital cards, 5 scans a month | Free, no card required | [See the free plan](https://hihello.com/pricing?via=puy9h1) |
| **Professional** | 1 person who wants branding, NFC and analytics | 8 cards, 20 enriched scans a month, unlimited-scan add-on available | $6/mo billed yearly ($72/yr) or $8/mo monthly, 14-day trial | [Start Professional](https://hihello.com/pricing?via=puy9h1) |
| **Business** | Teams of 5–100, five-seat minimum, deployed by marketing without IT tickets | 4 cards per user, 50 scans per user a month pooled, templates, managed signatures, CRM sync | $5/user/mo billed yearly ($60/user/yr) or $6/user/mo monthly, 14-day trial | [Start Business](https://hihello.com/pricing?via=puy9h1) |
| **Enterprise** | 100+ users, IT-led rollout with a security review | Unlimited cards, templates, scans and enrichment, SAML SSO, SCIM, branded subdomain, domain lockdown | Quote only, no public price, no trial | [See what Enterprise includes](https://hihello.com/enterprise?via=puy9h1) |

The allowances are where the plans actually differ, and they changed recently enough that plenty of write-ups still have the old numbers:

| Plan | Cards | Scans per month | Worth knowing |
| --- | --- | --- | --- |
| Personal | 2 | 5 | QR exchanges don't count against the cap |
| Professional | 8 | 20, with contact enrichment | Unlimited scans add-on: $4/mo or $36/yr, taking yearly billing to $108 |
| Business | 4 per user | 50 per user, pooled across seats | 5 seats share 250 a month, 10 seats share 500 |
| Enterprise | Unlimited | Unlimited | Enrichment is unlimited too |

## What the demo form actually asks before you talk to anyone

The form on HiHello's contact page is short, but two of its fields decide how the call goes. Required: a work email (it asks for a company address) and a phone number with country code. Optional: first name, last name, job title, LinkedIn URL, website and industry.

The required dropdowns matter more. Number of employees at your company runs from 5–100 up to 10,000+. Number of users you plan to deploy runs from 5–100 up to 5,001+. Neither list has an option below five people, which tells you the demo path is built for teams. A solo user is expected to create a free account and work up from there.

The same page splits three ways: Just me (1 person), My team (5–100), and My whole organization (101+). That split mirrors the plan boundaries exactly. Choosing "my whole organization" routes you to the Enterprise conversation, and 101+ is also where the form's user-count dropdown starts overlapping with the Enterprise tier.

Have your directory setup and seat count ready. HiHello says the first call is where its implementation team scopes the rollout against your identity provider, your user count, and how many brand surfaces you're turning on.

## What the demo covers, and how long going live takes

The first call is a scoping session with an implementation specialist, not a product tour. Expect the conversation to run through directory integration (Okta, Microsoft Entra ID, Workday, Google Workspace or Microsoft 365), the CRM you're pushing leads into (Salesforce, HubSpot, Microsoft Dynamics or Marketo), and which surfaces you're standardizing: cards, signatures, virtual backgrounds, the company directory.

Security questions usually dominate the second half. HiHello is SOC 2 Type II certified, GDPR Ready, meets CCPA requirements, and is registered under the EU-US Data Privacy Framework; the company also says it's the only digital identity platform registered under all three of the EU-US DPF, the UK Extension and the Swiss-US DPF. That last claim is HiHello's own. Documentation sits in its Trust Center and can be read without a sales call, so your security team can pre-read before you book anything.

Two details worth raising on the call if your IT team cares about mail flow: signature delivery is native to Google Workspace and Microsoft 365, so your mail never routes through HiHello's servers. Provisioning runs through SAML SSO and SCIM with extension attribute mapping, plus domain lockdown and user roles from one admin console. HiHello says it supports security assessments and vendor questionnaires directly.

On timing, the company line is that most enterprise rollouts go live within weeks. The scoping happens on the first call, then implementation runs alongside your IT and marketing ops. A dedicated implementation specialist and account manager stay on after launch, and training is available live or recorded.

Two commercial points belong in the same conversation. Enterprise seats can be split: professional presence for everyone, lead capture as an add-on limited to customer-facing teams. The Brand Partner Program extends branding to contractors, affiliates and franchisees, with each partner covering their own seat cost. Both are quoted separately.

The customer proof on HiHello's own pages includes a quote attributed to Moots about capturing more than 9,000 leads and influencing over $540,000 in contract value in four months. HiHello also states that employees at 90%+ of Fortune 500 companies use it, with 77.8 million+ digital cards shared across 180+ countries. Those are vendor claims, not independent findings.

## Where Enterprise starts and Business stops

This is the decision that saves most teams a sales cycle. A long list of things people assume are enterprise-only already ship on Business:

| Capability | First plan that includes it |
| --- | --- |
| Card analytics, event tracking, NFC card programming | Professional |
| Contact enrichment on scans | Professional |
| Lead capture forms and consent capture | Business |
| Salesforce, HubSpot and Microsoft Dynamics sync | Business |
| Signatures deployed to Gmail and Outlook, banner campaigns | Business |
| Contacts stay with the company when someone leaves | Business |
| Google and Microsoft SSO with directory sync | Business |
| SAML SSO, SCIM, branded subdomain, domain lockdown, custom fonts, verified cards, CRM webhook, invoice billing | Enterprise |

Read it as a checklist. If your IT requirement says SAML, SCIM, a branded subdomain or domain lockdown, you're on the Enterprise path whatever your headcount. If the goal is consistent cards, deployed signatures and leads landing in the CRM, Business handles it up to 100 users, and marketing can run the whole thing without filing tickets. 👉 [See the full Enterprise capability list, including SAML, SCIM and domain lockdown](https://hihello.com/enterprise?via=puy9h1)

## What a team actually pays, and where the discount is thinner than advertised

Yearly billing versus monthly, at the published per-user rate:

| Seats | Yearly | Monthly |
| --- | --- | --- |
| 5 | $300 | $360 |
| 10 | $600 | $720 |
| 25 | $1,500 | $1,800 |

HiHello says the per-user price drops again at 26 users and at 51, but doesn't publish those rates, so the table stops at 25. If you're at 26 or 51 seats, ask on the call.

The annual discount isn't uniform. Professional drops from $8 to $6 a month, a 25% saving. Business drops from $6 to $5, about 17%, even though the site has labelled it as a 25% saving. The two published prices are what you're actually billed.

For a single user who scans heavily, Professional plus the unlimited add-on is $36 a year on top of $72, so $108 a year, or $12 a month on monthly billing. That add-on appeared as a checkout option from July 2026.

Enterprise has no public price and no confirmed monthly option, so don't budget from a number you saw in a review. Billing is seat-based and leads are included rather than charged per contact, per HiHello's own description. 👉 [Check the four plans and current per-user prices before you commit](https://hihello.com/pricing?via=puy9h1)

## The terms that decide what cancelling costs you

HiHello bills in advance, monthly or yearly, and subscriptions auto-renew until cancelled. You can cancel in account settings or by emailing support.

Cancellation and seat reductions take effect at the end of the current billing period, and prepaid fees are not refunded. If you're planning a six-month event season and might shrink the team afterwards, that timing matters more than the per-seat rate.

Price increases come with at least 30 days' notice by email or in-app. Billing disputes have to be raised within 60 days. Invoices are net 30, and taxes are extra. The 14-day trial applies to Professional and Business only, so there's no way to test Enterprise without going through the demo.

## Watch the allowance cuts before you budget

Comparing archived versions of the pricing page from 12 October and 2 November 2026 shows HiHello cut allowances without touching prices: the free plan went from 4 cards to 2, Professional from 16 cards to 8, and Business scans from unlimited to 50 per user a month, pooled.

That's why a lot of 2026 coverage still lists 16 Professional cards or unlimited Business scanning. HiHello hasn't said what happens to cards already over the new cap, so if a rep depends on a long list of card variants, 4 per user on Business is worth testing early.

Pooling is straightforward in practice. Five Business seats share 250 scans a month, ten share 500, and one person working a conference can draw on the whole team's allowance. Scanning someone else's HiHello QR code never counts against your limit, on any plan.

## Which plan to pick, by headcount and requirement

- **One person:** Personal is fine for sharing. Pay for Professional ($72 a year) only if you need branded cards, NFC writing or analytics, and add unlimited scans ($36 a year) only if 20 enriched scans a month isn't enough.
- **Two to four people:** Business has a five-seat minimum, so you'd pay $300 a year for fewer users. Three Professionals cost $216 a year, which is cheaper if you don't need shared templates or CRM sync.
- **Five to 100 people, marketing-owned rollout, no SAML requirement:** Business at $60 per user a year. Everything from lead forms to CRM sync to managed signatures is already included.
- **100+ users, or a security review that names SAML, SCIM or domain lockdown:** book the Enterprise demo. Expect a scoped quote, invoice billing and a multi-year option on the table.

Two things to confirm before you click anything. First, check current allowances on the pricing page on the day you buy, because the October–November 2026 cuts made a lot of published figures stale. Second, if you're buying Professional for contact sync, verify it inside the app first: HiHello's pricing grid lists Google Contacts and Outlook sync from Business up, while its plans guide also lists contact sync on Professional. The two pages disagree and haven't been reconciled publicly.

👉 [Book the Enterprise demo and get your rollout scoped against your directory and seat count](https://hihello.com/contact?via=puy9h1)
