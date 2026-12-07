---
layout: guide
title: Add the Delivery Date to Shopify Packing Slips
heading: The delivery date on Shopify packing slips
description: Shopify's packing slip doesn't print the delivery date your customer chose. Add it with one snippet, check it in preview, and print a day's slips together.
lead: Shopify's packing slip lists the items and addresses, but not the delivery date your customer chose. Whoever packs the order needs that date. Here's how to print it, and how to print one day's slips together.
last_modified_at: 2026-12-07
---

## What a Shopify packing slip prints

Shopify builds packing slips from a template under **Settings → Shipping and delivery → Documents**. By default, a [packing slip](https://help.shopify.com/en/manual/fulfillment/managing-orders/printing-orders/customizing-packing-slips) lists each item with its product title, variant and SKU, the quantity, and the shipping and billing addresses.

Shopify's [list of packing slip variables](https://help.shopify.com/en/manual/fulfillment/managing-orders/printing-orders/packing-slip-variable-reference) has the order number, the date the order was placed and the order note. There's no delivery date. To print one, you add code to the template that reads where your date picker saved the date.

## Print the delivery date with DateLock

DateLock saves the date on every dated order. To print it on your packing slips:

1. In your Shopify admin, go to **Settings → Shipping and delivery**.
2. Under **Documents**, click your packing slip template.
3. Find the line that starts with `<div class="customer-addresses` and paste the snippet below on a new line just above it. If you changed your template before, paste it where you want the date to show.
4. Click **Save**.

The same snippet is on DateLock's home page in your admin.

{% raw %}
```liquid
{% assign dl_date = order.metafields.datelock.delivery_date | append: "" %}
{% if dl_date == "" %}{% assign dl_date = order.attributes.delivery_date | append: "" %}{% endif %}
{% assign dl_parts = dl_date | split: "-" %}
{% if dl_parts.size == 3 %}
  {% assign dl_months = "January,February,March,April,May,June,July,August,September,October,November,December" | split: "," %}
  {% assign dl_midx = dl_parts[1] | plus: 0 | minus: 1 %}
  {% if dl_midx >= 0 and dl_midx < 12 %}
    <p style="font-size: 16px; margin: 16px 0;">
      Delivery date selected: <strong>{{ dl_months[dl_midx] }} {{ dl_parts[2] | plus: 0 }}, {{ dl_parts[0] | plus: 0 }}</strong>
    </p>
  {% endif %}
{% endif %}
```
{% endraw %}

Your packing slips then show "Delivery date selected:" and the date under your store name. Orders without a delivery date print as before.

<figure class="shot">
  <img src="{{ '/assets/packing-slip-delivery-date.png' | relative_url }}" alt="The top of a Shopify packing slip for order 1028, placed November 28, 2026, with the line Delivery date selected: November 30, 2026 under the store name" width="600" height="82" loading="lazy" tabindex="0">
  <figcaption>The top of a packing slip on our test store, with the snippet added.</figcaption>
</figure>

## Check it before you print

In the template editor, click **Preview** and pick an order that has a delivery date. The preview shows that order's packing slip, with the date.

## Print one day's packing slips

Each dated order has a tag like `Delivery: 2026-12-24`. On your **Orders** page, filter by that tag, select the orders, then click **Print → Print packing slips**.

DateLock adds the tag when the order comes in. If you add or change an order's delivery date later, update its tag too, so the order shows up on the right day.

## Which date it prints

The snippet reads the order's **Delivery date** under Metafields. If an order only has the date under **Additional details**, it prints that one. See [where to find the date on an order]({{ '/setup-guide/#where-to-find-the-date-on-an-order' | relative_url }}).

## Good to know

Shopify's list of packing slip variables doesn't include the order fields the snippet reads. We tested it on our test store on 7 December 2026, in the template preview and in the PDF Shopify makes when you print, for one order and for a day's orders at once. After you save, preview an order to check the date shows.

The date can also go in the [order confirmation email]({{ '/setup-guide/#7-optional-add-the-date-to-the-order-confirmation-email' | relative_url }}) and on the Thank-you and Order status pages ([step 6]({{ '/setup-guide/#6-optional-show-the-date-on-the-thank-you-and-order-status-pages' | relative_url }})).
