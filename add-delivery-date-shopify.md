---
layout: guide
title: How to Add a Delivery Date Picker to Shopify
heading: How to add a delivery date picker to Shopify
description: Shopify has no setting that lets customers choose a delivery date. Compare the three ways to add one, and how to make the date required at checkout.
lead: Shopify has no setting that lets customers choose a delivery date. You can add one three ways. Paste Shopify's cart page code, add a date field to checkout on Shopify Plus, or install a delivery date app. To make the date required on any plan, you need an app with a checkout rule.
last_modified_at: 2026-12-07
---

## The three ways compared

| | Shopify's cart code | Checkout date field | Delivery date app |
|---|---|---|---|
| Plan | Any, except vintage themes | Shopify Plus only | Any |
| Where | Cart page only, not a cart drawer | In checkout | Depends on the app |
| Date required | No | Yes, if you set it | Yes, with a checkout rule |
| Code edits | Yes | No | Depends on the app |

Shopify's own delivery dates are something else. They calculate a date range from your fulfillment and transit times, and customers can't choose it.

## Shopify's cart page code

Shopify's Help Center has a free tutorial, [Adding a delivery date picker to the cart page](https://help.shopify.com/en/manual/online-store/themes/customizing-themes/common-customizations/add-date-picker). You paste code into your theme: a `delivery-date` snippet and one line in the cart section, plus a jQuery script in `theme.liquid` on some themes. The date goes on the order as a cart attribute.

Check the limits before you start:

- It only works on a cart page (your-store.com/cart), not in a cart drawer or pop-up cart, and not on vintage themes.
- Nothing makes the date required, so customers can check out without one.
- Buy it now buttons skip the cart and go straight to checkout, so those customers never see the field.
- Links that go straight to checkout skip the cart too, like a [cart permalink](https://help.shopify.com/en/manual/checkout-settings/cart-permalink) you share by email or chat.
- The sample code blocks weekends and today, and allows dates up to two months ahead. Any other rule, like a holiday or a daily cutoff, means changing the code.

## A date field in checkout (Shopify Plus)

Shopify's Checkout Blocks app has a custom field block with a date and time picker. You can make the field required, so checkout won't finish without it. Creating these blocks is only available on Shopify Plus.

Shopify is also adding custom fields to checkout, including a Date type for a preferred delivery date. On 7 December 2026, its Help Center listed them as coming soon, with the Date type on Shopify Plus only.

## A delivery date app

An app works on any plan and adds a calendar to your store without you writing code. Before you choose one, check these five things:

- **A checkout rule.** A calendar can grey out days, but only a checkout rule can stop a checkout that arrives without a date. Shopify's developer docs say these rules cover express checkouts, "such as Shop Pay, PayPal, Google Pay, and Apple Pay."
- **Where the date lands on the order.** Your team should see it on the order without opening another app.
- **Your rules.** Notice time, a daily cutoff, the days you're closed every week, and holidays.
- **What happens if the app has a problem.** Does checkout keep working, or does it stop?
- **Theme code.** An app embed adds the calendar without editing your theme, and uninstalling the app removes it.

After you install any app, place a few test orders: one with no date, one for a day you're closed, and one through an express checkout. Then open each order and check the date.

## Adding it with DateLock

When a customer clicks **Check out**, on the cart page or in a cart drawer, a calendar asks for a delivery date before checkout opens. Days you can't deliver are greyed out.

<figure class="shot">
  <img src="{{ '/assets/setup-calendar.jpg' | relative_url }}" alt="The DateLock calendar titled Choose your delivery date, with past days and days inside the lead time greyed out" width="397" height="507" loading="lazy" tabindex="0">
  <figcaption>The calendar on our test store, with a 2-day lead time.</figcaption>
</figure>

Setup takes three steps:

1. **Turn on the app embed.** This adds the calendar to your store. It works on any theme and changes no theme code. See [step 2 of the setup guide]({{ '/setup-guide/#2-turn-on-the-app-embed' | relative_url }}).
2. **Set your delivery rules.** Choose how many days' notice you need, the time each day when ordering for the earliest day stops, the days you're closed every week, and the dates you can't deliver. See [step 3]({{ '/setup-guide/#3-set-your-delivery-rules' | relative_url }}).
3. **Turn on enforcement.** Once the calendar shows on your store, this makes the date required. See [step 5]({{ '/setup-guide/#5-turn-on-enforcement' | relative_url }}).

## Make the date required

Enforcement is what makes the date required. It adds DateLock's checkout rule. With it on, checkout stops and asks for another date when the date is missing, in the past, a blackout date, a day you're closed every week, or inside your lead time. Shopify runs the rule on express checkouts like Shop Pay and PayPal too.

The rule runs in checkout, so it also stops customers who never saw the calendar. On our test store on 7 December 2026, a cart permalink with no date opened checkout with "Please choose a delivery date before checking out." Going back to the cart, choosing a date and checking out again cleared the message.

If the rule can't run, the checkout goes through, so you might miss a date but never a sale. The order is tagged `DateLock: missing-date` so you know which one to follow up. This relies on Shopify's "Block checkout if app experiences a problem" setting staying off, which is the default.

## Where the date ends up

Each dated order carries the date in three places in your Shopify admin: a **Delivery date** field, `delivery_date` under Additional details, and a tag like `Delivery: 2026-12-01`. Filter your orders by the tag to see what's due on a day. To print the date on your packing slips, see [the delivery date on packing slips]({{ '/shopify-packing-slip-delivery-date/' | relative_url }}).

<figure class="shot">
  <img src="{{ '/assets/setup-order-date.jpg' | relative_url }}" alt="A Shopify order showing Delivery date Dec 1, 2026 under Metafields, delivery_date 2026-12-01 under Additional details, and the tag Delivery: 2026-12-01" width="1094" height="191" loading="lazy" tabindex="0">
  <figcaption>The same date in three places on the order.</figcaption>
</figure>

You can also show the date to the customer on the Thank-you and Order status pages ([step 6]({{ '/setup-guide/#6-optional-show-the-date-on-the-thank-you-and-order-status-pages' | relative_url }})) and in the order confirmation email ([step 7]({{ '/setup-guide/#7-optional-add-the-date-to-the-order-confirmation-email' | relative_url }})). Orders your staff take by phone can get a date too, through draft orders ([step 8]({{ '/setup-guide/#8-optional-dates-on-draft-orders' | relative_url }})).

## A delivery date is not a delivery estimate

Shopify's **Delivery estimates** setting shows Shopify's own predicted arrival dates. DateLock's date is the day your customer chose. If both show at checkout, they can disagree, so check that setting too ([step 9]({{ '/setup-guide/#9-recommended-avoid-two-different-delivery-promises' | relative_url }})). More on the difference: [estimated delivery date vs date picker]({{ '/shopify-estimated-delivery-date/' | relative_url }}).

## What it doesn't cover

Point of Sale sales, subscription renewals and orders created by other apps. Shopify doesn't run checkout rules on these, so DateLock can't require a date on them. DateLock has no pickup locations, time slots or daily order limits.

For every step in detail, see the [setup guide]({{ '/setup-guide/' | relative_url }}).
