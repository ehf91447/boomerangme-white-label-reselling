# Boomerangme White Label Loyalty: What Does It Cost, How Does Reselling Work, and Can You Really Keep 100% of Client Revenue? (Plan Tiers, Setup Pitfalls, and Who Should Look Elsewhere)

Boomerangme is a loyalty SaaS built for one specific buyer: agencies and freelancers who want to sell loyalty-as-a-service under their own brand. You connect your own domain and logo, set your own prices in your own currency, keep 100% of what clients pay you, and pay the platform a flat fee plus $15/month for each active client sub-account beyond the first three. This guide covers the plan framework you'll resell, the real monthly math, the setup steps that trip agencies up, and the risks worth knowing before you commit.

> **Who it suits:** digital agencies, freelancers, and SaaS builders serving local businesses who want a recurring revenue stream they fully own. **Price anchor:** a Basic plan listed at $69/month (a vendor-supplied figure on G2), with 3 free client sub-accounts and $15/month per additional active sub-account. **Guarantee:** 14-day free trial, no credit card required. 👉 [See the white-label agency page and start the free trial](https://boomerangme.com/who-its-for/agencies?fpr=vipgo)

## The plan framework you'll resell to clients

Here's the part most articles get wrong: the three tiers on Boomerangme's agency page are not what Boomerangme charges you. They're the pricing structure *you* configure and sell to *your* clients. You decide what each tier costs.

| Plan (sold to your clients) | Promotions | Geolocations | Manager seats | Start here |
| --- | --- | --- | --- | --- |
| Start | 1 | 1 | — | [Start with the 14-day free trial](https://boomerangme.com/who-its-for/agencies?fpr=vipgo) |
| Grow | 3 | 3 | 10 | [Explore the Grow tier on the trial](https://boomerangme.com/who-its-for/agencies?fpr=vipgo) |
| Business | 10 | 10+ | 50 | [Compare all tiers with a free account](https://boomerangme.com/who-its-for/agencies?fpr=vipgo) |

Every tier includes unlimited loyalty cards and free push notifications. Promotions are time-limited offers, geolocations control location-based push targeting, and manager seats let your client's staff log in.

As for what the platform charges *you*: Boomerangme's own listing on G2 shows a **Basic plan at $69/month (flat rate)**, sourced from the vendor. Third-party pricing guides that reviewed the official pricing page in November 2026 describe plans running up to $199/month for Business, or $164/month on annual billing. Since the exact current tier sheet isn't fully published in a single place I could verify, confirm the live numbers on the pricing page before committing.

## How the white label actually works

The setup runs through **Settings → White Label** in your agency dashboard. Connect a custom domain (Boomerangme recommends an `app.` subdomain), then request the SSL certificate. Issuing takes **15 minutes to 24 hours**, and you can't speed it up. Here's the detail that catches people: the branding customization tabs stay locked until the certificate is issued. Try to configure branding early and you'll get an "Access denied" error. Connecting the domain is also a prerequisite for adding sub-accounts at all.

Four setup details come straight from Boomerangme's own documentation, and they're the stuff support tickets are made of:

- **Fill in the Page Title.** In the Meta Tags section, if you leave Page Title empty, browser tabs will show the default "Digital Wallet" or "Boomerang" instead of your brand. The docs explicitly call this one of the most common issues agencies report after setting up white label.
- **Check changes in incognito mode.** Browser caching can hide your rebranding updates, so don't assume something failed just because you can't see it.
- **Brand before your first real client.** Card links and QR codes are generated using your connected domain, so changing your domain or brand after clients register means those codes point to the old address.
- **One domain per account.** If you wanted separate branded portals for different niches, that's not how it works here.

The branding itself is reasonably complete: a light logo at a 16:3 ratio (minimum 210×44 px, PNG under 3 MB), favicons in both PNG (16×16 minimum) and SVG (256×256 minimum, used on the promo page), a 1920×1080 login page image, and a dozen-plus interface color pickers covering header, menu, buttons, and hover states. The "Powered by" text can be edited or removed entirely; changes reach already-installed cards after the card refreshes, such as after a transaction or push notification.

The redemption scanner is a progressive web app, not a native app. It doesn't appear in the App Store or Google Play; staff open it from your own domain with your branding and can pin it to a phone's home screen. Some merchants and staff expect to search an app store, so set that expectation with clients up front.

One more operational limit: Boomerangme has no built-in promo code feature for sub-account discounts. Your options are Stripe promo codes (if you bill through Stripe) or manually assigning a custom rate to a sub-account from your dashboard.

## What you'll actually pay each month

The economics are simple once you separate platform cost from your revenue. Suppose you put your agency's Basic platform at $69/month and sell client subscriptions at $49/month (illustrative numbers; your pricing is entirely yours):

- **3 clients:** all three sub-accounts are free, so you pay $69 and collect $147. That's a $78 monthly margin.
- **8 clients:** you pay $69 plus 5 × $15 = $75 in sub-account fees, $144 total, against $392 in revenue. Margin: $248.
- **Growth is margin-positive by design.** Every additional client costs you $15 and pays whatever you charge, so as long as your client price clears $15 plus your platform fee per client, each new account adds profit.

You can offer clients unlimited free trials, and renewals run automatically through your connected Stripe or PayPal, or you can upgrade accounts manually. Payments land directly in your account with no revenue share. 👉 [Check the current plans and start the free trial](https://boomerangme.com?fpr=vipgo)

For contrast, most standalone loyalty SaaS (Loopy Loyalty, Stamp Me, and similar stamp-card tools) sell directly to single merchants, often capping locations per plan: Loopy Loyalty starts at $25/month with 1, 3, or 10 locations depending on tier; Stamp Me allows a single location on every plan. White-label reselling isn't their model, and where other platforms do offer agency programs, a recurring revenue share is common. Boomerangme's white-label arrangement, where you set the price and keep everything, is the differentiator.

## Three ways to partner: which one fits you?

Boomerangme offers three collaboration models, and picking the right one matters more than picking a plan.

| Model | Your revenue | How it works | Payouts |
| --- | --- | --- | --- |
| White label | 100%, you set & keep (lifetime) | Your domain + logo; you handle end-to-end (optional "fully managed" handoff); WL API, SDK, sandbox, Prospecting Tool, Richie AI SDR | Your own Stripe/PayPal, instant |
| Partner program | 40–50% lifetime rev-share | You sell; Boomerangme onboards and supports | PayPal monthly, 30-day lockup |
| Affiliate | 40% lifetime rev-share | You promote only; tracking links and promo kit | PayPal monthly, 30-day lockup |

The white-label path also includes a dedicated success manager. My read: run the white-label model if you have agency clients you already manage and want to own the customer relationship. Take the partner program if you can sell but don't want to operate accounts. Use the affiliate route only if you have an audience and want zero workload. 👉 [Compare the three partner models in detail](https://boomerangme.com/become-a-partner?fpr=vipgo)

## Getting your first clients

The cold-start problem is the real barrier for most agencies, and Boomerangme bundles tools for it. The Prospecting Tool includes a database of 33 million local businesses across 93 verticals, with 6 pre-made "snapshots" (configurable loyalty setups) you can apply to a prospect in a couple of clicks and generate a personalized proposal landing page. Richie, the platform's AI sales copilot, automates outbound prospecting, and there's a GPT-4-based feature for generating custom email sequences. Your branded promo page doubles as a lead-capture page where prospects can request a demo card.

The company publishes a partner case study: Vercle Agency went from £0 to £121,920 ARR in 2 months, picking up 16 clients at £635/month. On the end-client side, a coffee chain case (DimCoffee) reports $1.8 million in new sales over 8 months across 42 locations, with 75,779 members onboarded. Treat these as vendor-published cases, but they at least show the model being run at both levels.

## Reviews and risks: what users actually say

On G2, Boomerangme holds **4.8 out of 5 across 126 reviews** (as of late November 2026), with reviewers almost entirely from businesses under 50 employees. Verified review titles include "Launched a white-label loyalty SaaS without writing a line of code" from an IT services founder and "a top white label solution to resell as we want" from September 2026. The AI-summarized support picture is two-sided: support is often described as responsive and helpful, especially during setup, though some users report slow replies or difficulty getting issues resolved.

The negative titles are worth reading too. One reviewer titled their review "Limited customization and terrible support"; another, from October 2026, wrote "Subscription Deducted Without Me Having Access To My Account" (the review body wasn't accessible, so I can't characterize what happened). Trustpilot reviews for the company mention confusing billing terms, automatic subscription renewals, and frustrations around getting requested refunds.

On refunds specifically: I found no published refund terms on the pricing page (a third-party check in November 2026 reached the same conclusion). The only stated protection is the **14-day free trial with no credit card required**. If refundability matters to you, factor that in and use the trial window to make your decision.

**Who should skip it:** agencies that need deep UI customization beyond colors, logos, and text (one documented complaint); anyone who needs multiple branded domains (one per account); teams that require a native scanner app in the app stores; and shops looking for built-in sub-account promo codes.

Company background for due diligence: Boomerangme started in early 2019 as a two-person team with founders who'd spent 12 years in digital, incorporated in Delaware in 2021 after a pre-seed round, and reports 23 employees. It's hosted on DigitalOcean in US and German data centers. The site claims "Trusted by 30,000+ companies" and 1,800+ partners.

## FAQ

**How many languages does it support?** The official FAQ lists 32 languages, and G2's vendor data matches that. The agency page elsewhere on the site claims 44, so expect broad coverage but verify the specific languages you need.

**Does it integrate with my POS?** There's no prebuilt POS integration to point to. You get an open API, webhooks, and no-code options like Zapier; POS connections are built by customers themselves via the API.

**Can I manage multiple businesses from one account?** Yes. Sub-accounts handle that, once your custom domain is connected.

**Is the AppSumo lifetime deal still available?** No. That promotion has ended and codes can no longer be purchased or redeemed. Buyers who got in before the deadline keep their access; the old structure was 1 code = 2 sub-accounts up to 5 codes = 10, with extras at $15/month each. Don't count on it returning.

**Can I discount sub-account subscriptions?** Not natively. Use Stripe promo codes or assign a manual custom rate per sub-account.

## The bottom line

If you run an agency with local-business clients and want recurring revenue you fully own and brand, the white-label model is Boomerangme's strongest play, and the 14-day no-card trial makes it cheap to validate. If you can sell but don't want to operate, look at the 40–50% partner program instead. Audience-only? The 40% affiliate route.

Before you click buy, do three things: connect your domain on day one so the SSL wait doesn't block you, fill in that Page Title, and settle your client pricing tiers before onboarding anyone, since QR codes bake in your domain. 👉 [Start the 14-day free trial on Boomerangme](https://boomerangme.com?fpr=vipgo)
