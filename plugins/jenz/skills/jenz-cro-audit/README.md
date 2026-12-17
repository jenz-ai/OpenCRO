<p align="center"><img src="../../../../assets/banners/jenz-cro-audit.png" alt="Shopify store audit for conversion rate optimization: your funnel, your biggest leak and 5 fixes in order" width="100%"></p>

# Shopify store audit for conversion rate optimization

`jenz-cro-audit` · one of the free [Jenz CRO skills](../../../../README.md) · MIT

This is a Shopify store audit for conversion rate optimization that your own AI agent runs on your own store data. It
finds the funnel stage where the store loses the most money, walks your best seller's product page, cart and checkout
like a shopper on a phone, and gives you 5 fixes in the order to do them. It also works on WooCommerce, Magento (Adobe
Commerce) and any store that can export its orders to CSV.

```bash
npx skills add jenz-ai/cro-skills --skill jenz-cro-audit
```

In the Claude app or ChatGPT, see [Install](../../../../README.md#install).

## What it does

1. It asks which platform your store is on, and for the URL if no connected tool gives it. A missing connector gets
   set up one step at a time and tested with one small read. Stuck? It offers a CSV route.
2. It builds your funnel for the last 28 days, humans only, from product page sessions (homepage and blog bounces
   would drag the add to cart rate down): add to cart, reached checkout and completed checkout, by device and page.
3. It compares each stage with your own best page and the tiers below, then puts a money figure on each gap: extra
   orders per month times your average order value. The biggest amount is your biggest leak. If every stage is
   healthy, it says so and looks for growth instead.
4. It opens the product page with the biggest opportunity, usually the best seller, as a first-time visitor on a
   375 x 812 phone screen, and follows the shopper's path through cart and checkout up to the payment step. It also
   reads your newest 20 or more reviews for objections the page leaves unanswered.
5. A strict reviewer (a sub-agent, or a second pass) checks every finding against the evidence and recomputes every
   number. Anything that couldn't be verified twice goes to a "Please double-check" list.
6. If you want it, it turns the landing page plan into a page brief and a mobile visual preview. Nothing goes live.

### The bar it measures against

These are the skill's own working ranges for a typical store, not figures from a single published study. Each stage is
also compared with your store's own best page.

| Stage | Problem | Below par | Healthy | Strong |
| --- | --- | --- | --- | --- |
| Add to cart per product page session (products under about $50) | Under 8% | 8 to 12% | 12 to 18% | Over 18% |
| Cart to reached checkout | Under 50% | 50 to 60% | 60 to 75% | Over 75% |
| Checkout completion | Under 45% | 45 to 53% | 53 to 68% | Over 68% |

For products over about $150 it lowers the add to cart tiers by about a third and says so. It only flags a stage or
page with at least 100 sessions and 10 events, and gives a range when the sample is small.

### The conversion rate optimization checklist it walks

| Area | What it looks at |
| --- | --- |
| First screen | Cookie banner and pop-ups, hero image, title, rating, price, the buy button and a sticky buy bar on mobile |
| Offer | Default selection, bundles, subscription terms and the recurring price, price per day |
| Proof and trust | Where reviews start, customer photos, one guarantee length everywhere, delivery times that match shipping settings |
| Missing pieces | Results timeline, objection block, comparison table, founder story, FAQ, ingredient or material details |
| Cart | Free shipping progress, whether 2 units reach the threshold, upsell, shipping cost, express checkout |
| Checkout | Shipping cost and options, delivery time, local payment methods, forced account creation, extra fields |

## What you get

A report as a shareable doc, written to be read in under 6 minutes, about 750 words before the optional details.

- A two-sentence headline with your biggest leak and what fixing it is worth per month.
- Your funnel at a glance: three stages next to the healthy range, each marked Good, Below par or Problem.
- 5 fixes in the order to do them. Each one gives the problem with the real number, 1 to 3 steps you can do without a
  developer (or a note that you need one), why it matters, the time it takes and the impact.
- A plan: fix 1 today, fixes 2 and 3 this week, fixes 4 and 5 this month, and how to measure the result.
- A recommended landing page of 6 to 9 sections, built from your real offer, reviews and photos. Each section names
  the finding or customer objection it fixes.
- Details for later: a 1 to 5 score across 13 areas, up to 5 customer objections with quotes, more one-line fixes, how
  the estimate was worked out, and the method. Each finding is tagged Verified on screen, Verified from data or Code
  only.

Code-only findings never make the top 5. Fixes that touch price anchors, health claims, consent or subscription terms
carry "Check with your lawyer before changing".

## What it needs

| Platform | Store data | Funnel data |
| --- | --- | --- |
| Shopify | The Shopify connector | Shopify analytics, through the same connector |
| WooCommerce | WooCommerce's MCP endpoint with read-only API access | Google Analytics 4 with ecommerce events |
| Magento / Adobe Commerce | An MCP extension your developer installs, or CSV exports | Google Analytics 4 with ecommerce events |
| Other | CSV exports of orders and products | Google Analytics 4, if you have it |

The CSV route works on any platform: 90 days of orders, your product list and, if you have one, a Google Analytics 4
funnel export. A browser tool, an ad account and a support tool all help, and none is required: the audit skips the
checks that need a missing tool and lists them under Method. Broken or missing ecommerce tracking counts as a finding.
Read-only access is enough, and it never asks for a password, enters personal data or places an order.

## How to run it

- *Run the Jenz CRO audit on my store.*
- *Why isn't my Shopify store converting?*
- *Do a CRO audit of my WooCommerce store. Here are my order and product CSVs.*

## Shopify conversion rate optimization questions

### What is a CRO audit?

In ecommerce conversion rate optimization, a CRO audit finds where a store loses buyers and what to change first.
This one starts from your numbers, finds the
stage that costs the most money, and then looks at that stage on screen the way a shopper would. It aims for profit per
visitor, so a change that adds low-quality orders or hurts retention doesn't count as a win.

### How do I improve my Shopify conversion rate?

Start with the biggest leak. The audit puts a monthly amount on each funnel stage and picks the 5 fixes with the most
money at stake for the least effort. Each fix starts with a verb and is meant to be done this week.

### Is this the same as a conversion rate optimization checklist?

It uses one, shown above, to decide what to look at. The report then keeps only what your data and screenshots back up,
ranked by money. Anything it couldn't confirm twice is set apart for you to double-check.

### How do I know a fix increased my ecommerce conversion rate?

Compare your funnel for the 4 weeks before and after, as the plan in the report says. Below about 1,000 product page
sessions a month, the audit makes no promises about A/B tests.

## Related skills

- [`cro-page-audit`](../cro-page-audit/) goes deeper on one page, on phone and desktop.
- [`cro-offer-check`](../cro-offer-check/) checks your free shipping threshold and bundles against real orders.
- [`cro-customer-voice`](../cro-customer-voice/) counts what your reviews and support tickets say.

## Next step: Jenz

The audit looks at your store once. [Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills&utm_content=jenz-cro-audit)
watches the same numbers every day, flags the next leak in Slack before it costs you, sends weekly reports and makes
changes only after you approve them. The report also offers a walkthrough of your 5 fixes with a Jenz specialist, and
help building the landing page it recommends.

The skill itself is [SKILL.md](SKILL.md). MIT licensed, see [LICENSE](../../../../LICENSE).
