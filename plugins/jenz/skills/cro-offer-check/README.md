<p align="center"><img src="../../../../assets/banners/cro-offer-check.png" alt="Free shipping threshold and average order value check against a store's own orders, with bundles and quantity breaks" width="100%"></p>

# Free shipping threshold and average order value check

`cro-offer-check` · one of the free [Jenz CRO skills](../../../../README.md) · MIT

`cro-offer-check` tests your free shipping threshold and average order value against your store's own orders. It
reads the offer the way a shopper sees it on a phone, runs the numbers on 90 days of orders, and checks that your
shipping, returns and guarantee promises say the same thing everywhere. It's for owners of Shopify, WooCommerce or
Magento stores who want a bigger basket that still makes a profit.

```bash
npx skills add jenz-ai/cro-skills --skill cro-offer-check
```

In the Claude app or ChatGPT, see [Install](../../../../README.md#install).

## What it does

1. It asks where it can read your orders: the Shopify connector, WooCommerce, a CSV upload, or no order data at all.
   It tests the connection with one small read and never asks for a password.
2. It pulls the last 90 days of orders and your product list, then cleans them. Test orders, refunded and cancelled
   orders, zero-value orders such as samples, and tagged wholesale orders are removed, and it tells you how many. If
   you sell in more than one currency, every threshold check runs per market.
3. It opens your best seller on a 390 x 844 phone screen, declines the cookie banner and goes to the cart with the real
   buttons. It records every pack size, bundle and quantity break, the subscription terms, any price per day, and where
   free shipping, shipping cost and delivery time are first shown. Then it redoes the per-unit math itself.
4. It checks the basket against real orders: order values, the free shipping threshold, two units of the best seller,
   how people really buy, subscriptions and discount codes.
5. It collects every statement of your returns window, guarantee, delivery time and shipping cost, from the product
   page to the policy pages, and lists the ones that disagree.
6. A strict reviewer recomputes every number in the draft and checks every price against a screenshot or the product
   data. Any figure without a source is removed.

## How it checks the free shipping threshold

- First it finds out what the threshold is measured on: before or after discount codes, with or without tax, and per
  market.
- It counts the share of orders already at or above it.
- It counts the near misses, orders between 80% of the threshold and the threshold, per month, with the average gap in
  money and the shipping you charged on them.
- It compares orders just above the threshold with orders just below it. More just above is a sign the threshold
  already nudges baskets up. The report treats it as a sign and stops short of calling it proof.
- It models 2 or 3 alternative thresholds from your data: how many orders would qualify, the new near-miss band, and the
  shipping revenue you'd give up. They're shown as scenarios. If your shipping cost per order is unknown, it says
  profit couldn't be checked.

## What you get

A report of under 5 minutes of reading:

- A two-sentence headline with your own numbers.
- Your offer in numbers: average order value, median order, the threshold, the share of orders above it, near misses
  per month and their gap, 1 and 2 units of the best seller against the threshold, and the subscription first-order and
  recurring price.
- Up to 5 offer changes to test first, ranked by the monthly money at stake. Each has the problem, the steps with an
  exact new price, threshold or wording from your data, what is at stake as a scenario, the number that decides it and
  the time it takes.
- A table of promises that don't match, such as 30 days on the product page and 14 days in the refund policy.
- A "Please double-check" list, and details with the order value spread, threshold scenarios, bundle mix and
  calculations.

Any change that touches "was" prices, percent-off claims, bundle savings, price anchors or subscription terms carries
the line "Check with your lawyer before changing".

## What it needs

Order data from the Shopify connector, WooCommerce (MCP or read-only API access), or a 90-day order export:

- Shopify: Orders > Export
- WooCommerce: Analytics > Orders > Download
- Magento: Sales > Orders > Export

Add the product export too. With no order data at all, it still reads the offer and checks the promises, and says in
Method that the basket checks were skipped. It only calls a pattern when at least 100 orders sit behind it, and gives
the count for smaller groups.

It is read-only. It never changes prices, settings or discount codes, never types into the checkout, never places an
order, and empties the cart afterwards. It never invents a price, cost, margin or conversion rate: if one is unknown,
the report says "unknown".

## How to run it

- *Check my offer and free shipping threshold.*
- *Is our free shipping threshold set right?*
- *Here's our order export. Do 2 units of our best seller qualify for free shipping?*

## Average order value questions

### What is a good free shipping threshold?

The one that fits your own order values. The skill doesn't use a general benchmark from memory. It looks at where your
orders actually land, how many fall just short, and what 2 or 3 other thresholds would mean for your store, including
the shipping revenue you'd give up.

### How do I increase average order value?

Start with the shoppers who are close already. The check finds the near misses under your threshold, and whether 2
units of your best seller, or its most common pairing, reach free shipping. A near miss is a basket short by less than
the price of your cheapest product, and the report gives the gap in money.

### How do I increase AOV with Shopify bundles?

Look at whether shoppers actually pick them. The check counts the share of orders that choose each bundle or pack size.
A bundle nobody picks is either badly presented or not a real deal, and the page check shows which.

### Do quantity breaks work on Shopify?

Only if the math holds up. The skill recomputes every quantity break and flags a larger pack that costs the same or
more per unit, a middle tier that's worse than buying singles, and rounding that flatters the deal. It also shows the
share of best seller orders with 1, 2, or 3 or more units.

## Related skills

- [`jenz-cro-audit`](../jenz-cro-audit/) runs the full store audit, including the cart against the free shipping
  threshold.
- [`cro-page-audit`](../cro-page-audit/) checks the product page and cart on phone and desktop.
- [`cro-test-sizing`](../cro-test-sizing/) works out whether your traffic can test a new threshold or bundle.

## Next step: Jenz

Change 1 from the report is worth testing on half your shoppers before you change it for everyone.
[Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills&utm_content=cro-offer-check)
builds the test on top of your store in your own design, runs it and calls the winner, and you approve every step. With
Jenz MCP connected, you can keep asking about your orders and baskets in plain words while Jenz watches the numbers and
flags the next leak in Slack.

The skill itself is [SKILL.md](SKILL.md). MIT licensed, see [LICENSE](../../../../LICENSE).
