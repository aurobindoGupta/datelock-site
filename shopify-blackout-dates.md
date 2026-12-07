---
layout: guide
title: "Shopify Blackout Dates: Block Delivery Days"
heading: Blackout dates on Shopify
description: Shopify's local delivery and pickup settings have no blackout dates. Block single days, date ranges and weekly closed days, and stop checkout on them.
lead: Shopify's local delivery and pickup settings have no blackout dates. They come with whatever adds the date picker to your store. Here's how to block single days, date ranges and the days you're closed every week, and how to stop checkout on a blocked day.
last_modified_at: 2026-12-07
---

## Blackout dates and closed days

There are two kinds of days off:

- **Blackout dates** are particular days: a holiday, a day off, a day you're already full.
- **Closed days** repeat every week, like every Sunday.

In DateLock they're separate settings, so you don't add every Sunday by hand. Customers see both the same way: the day is greyed out in the calendar and can't be chosen.

## What Shopify has built in

Shopify's [local delivery](https://help.shopify.com/en/manual/fulfillment/setup/delivery-methods/local-delivery) and [pickup in store](https://help.shopify.com/en/manual/fulfillment/setup/delivery-methods/pickup-in-store) settings have no holiday or closed-day option, and customers can't pick a delivery date without something added to your store. Blackout dates depend on what you add:

- **Shopify's cart page code.** Its sample code greys out weekends, but no particular dates. Blocking a holiday means editing the code each time, and nothing checks the date at checkout.
- **A date field in checkout (Shopify Plus).** Shopify's help page for the Checkout Blocks date and time picker doesn't describe blocking particular dates.
- **A delivery date app.** Check that a blocked day is refused at checkout, not only greyed out in the calendar.

See [how to add a delivery date picker to Shopify]({{ '/add-delivery-date-shopify/' | relative_url }}) for how the three compare.

## Block days in DateLock

In DateLock, open **Delivery rules**:

- **One day.** Under **Blackout dates**, choose **Block individual dates**, pick the day and click **Add date**.
- **A range.** Choose **Block a date range**, pick the first and last day under **From** and **To**, and click **Add range**. 24 December to 2 January is one range.
- **Every week.** Under **Closed days**, tick the days you're closed. You can't close all seven.

Then click **Save rules**.

<figure class="shot">
  <img src="{{ '/assets/rules-closed-blackout.jpg' | relative_url }}" alt="DateLock's Delivery rules page with Sunday ticked under Closed days, blackout dates from 24 December 2026 to 2 January 2027 shown as one range, and past dates in their own list" width="987" height="691" loading="lazy" tabindex="0">
  <figcaption>Closed days and blackout dates in DateLock, on our test store.</figcaption>
</figure>

Days in a row show as one range, like `2026-12-24 – 2027-01-02 (10 days)`. Click it to see each day and remove one. You can have up to 366 blackout dates, and each day of a range counts as one. Days that have passed move to their own list. Click **Remove past dates**, then **Save rules**, to clear them.

Blackout dates and closed days apply to every product in your store.

## What customers see

The calendar greys out every blocked day, and pointing at one shows "Not available for delivery." When the calendar tells a customer the earliest day they can pick, it skips your blocked days.

## Checkout refuses a blocked day

Once enforcement is on, DateLock's checkout rule checks the date again. A blackout date or a closed day is refused with "The selected delivery date isn't available. Please choose another date." Shopify's developer docs say checkout rules from apps cover express checkouts, "such as Shop Pay, PayPal, Google Pay, and Apple Pay."

This also covers days you block late. If a customer picked a day before you blocked it, checkout refuses it and asks for another date.

## Orders already placed keep their date

Blocking a day doesn't change or cancel orders already placed for it. Each dated order has a tag like `Delivery: 2026-12-24`, so filter your orders by that tag to find them.

## Lead time counts the days you're closed

Lead time counts calendar days, including blackout dates and closed days. Say your lead time is 2 days and you're closed for a week. Two days before you reopen, a customer ordering before your cutoff can already pick your first day back. If you need that day to get ready, block it too.

## Fully booked days

DateLock doesn't limit how many orders you take for a day. When a day is full, add it as a blackout date. The calendar stops offering it, and with enforcement on, checkout won't accept it.

Closing over Christmas and New Year? See [Holiday closures]({{ '/holiday-closures/' | relative_url }}).

## What it doesn't cover

Shopify doesn't run checkout rules on Point of Sale sales, subscription renewals or orders created by other apps, so DateLock can't stop those for a blocked day. Draft orders are covered once draft-order dates are on.

DateLock has no pickup locations or time slots, so a blocked day is blocked for the whole store.
