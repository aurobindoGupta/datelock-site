---
layout: guide
title: Shopify Estimated Delivery Date vs Date Picker
heading: Estimated delivery date or delivery date picker?
description: Shopify can show an estimated delivery date at checkout on its own. A date picker lets customers choose the day. Which one your store needs.
lead: Shopify can show an estimated delivery date at checkout on its own. A delivery date picker is different, because the customer chooses the day. Here's what each one does, which one your store needs, and why showing both can confuse customers.
last_modified_at: 2026-12-07
---

## The difference

| | Estimated delivery date | Delivery date picker |
|---|---|---|
| Who sets the date | Shopify calculates it | The customer chooses it |
| Example | Estimated delivery Mon, Jun 30 | Delivery on 14 March |
| Built into Shopify | Yes | No, it needs theme code or an app |
| Best for | Parcels sent by carrier | Cakes, flowers, meal kits, local delivery |

An estimate tells customers when a parcel should arrive. A picker lets them say when they want it.

## Shopify's estimated delivery dates

Shopify's [delivery date options](https://help.shopify.com/en/manual/fulfillment/setup/delivery-expectations/overview) are under **Settings → Shipping and delivery → Delivery estimates**, with three choices:

- **Automated.** Shopify predicts a date from your shipping performance. It needs the Basic plan or higher, a fulfillment location in an eligible country (Australia, Canada, New Zealand, the United States and some European countries), and at least one fulfilled domestic order.
- **Manual.** Shopify calculates a date range from the fulfillment time and transit time you set, like Wednesday, October 27 – Thursday, October 28. It's on every plan, and your shipping rates need a transit time.
- **Off.** Customers see only the transit time or description on your shipping rates.

When estimates are on, Shopify shows them at checkout, in express checkouts like Shop Pay, in the order confirmation email, and on the Thank you and Order details pages. With automated dates, eligible product pages can also show a Christmas delivery message.

If you ship parcels and want customers to know roughly when they'll arrive, this is enough. You don't need an app for it.

## When customers need to choose the day

Some orders are made for a particular day:

- A birthday cake for Saturday.
- Flowers for an anniversary.
- A meal kit for the start of the week.
- Anything you deliver yourself on set days.

An estimate can't do this. It's worked out from your shipping times, and the customer can't change it. You need a calendar the customer picks from, with your rules built in: how much notice you need, a daily cutoff, the days you're closed and your [blackout dates]({{ '/shopify-blackout-dates/' | relative_url }}).

Shopify has no setting for this. See [how to add a delivery date picker to Shopify]({{ '/add-delivery-date-shopify/' | relative_url }}) for the three ways to add one, and how to make the date required at checkout.

## Showing both can confuse customers

If estimates are on and you add a picker, Shopify still shows its own estimate at checkout and in the order confirmation email. Your customer picked one day in the calendar, and Shopify shows another. Customers don't know which one to trust.

If every order is delivered on the day the customer picks, check your **Delivery estimates** setting, and the transit times on your shipping rates. The [setup guide]({{ '/setup-guide/#9-recommended-avoid-two-different-delivery-promises' | relative_url }}) shows where both are.

## Which one you need

- **You ship parcels and the arrival day doesn't matter much.** Use Shopify's estimates.
- **The order is for a particular day.** Use a delivery date picker that checkout enforces.
- **You use a picker.** Check that Shopify's estimate doesn't show a different date.

DateLock is a delivery date picker. It doesn't show estimates on product pages.
