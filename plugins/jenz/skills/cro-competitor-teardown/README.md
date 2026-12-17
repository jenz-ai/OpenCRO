<p align="center"><img src="../../../../assets/banners/cro-competitor-teardown.png" alt="Shopify competitor analysis: one store page side by side with 3 to 5 competitors, turned into ranked test ideas" width="100%"></p>

# Shopify competitor analysis, page by page

`cro-competitor-teardown` · one of the free [Jenz CRO skills](../../../../README.md) · MIT

`cro-competitor-teardown` runs a Shopify competitor analysis on one page at a time. It puts your product page, cart,
checkout or home page next to 3 to 5 real competitors, captured on a phone under the same conditions on the same day,
and turns the gaps into A/B test ideas in the order to run them. It's for store owners and agencies on Shopify,
WooCommerce or Magento who want to know what rivals show shoppers that they don't.

```bash
npx skills add jenz-ai/cro-skills --skill cro-competitor-teardown
```

In the Claude app or ChatGPT, see [Install](../../../../README.md#install).

## What it does

1. It asks which page to compare (product page, cart, checkout or home page), your store URL, and which competitors
   you have in mind, if any.
2. If you named fewer than 3, it searches for candidates and shows you a shortlist to confirm or swap before it starts.
   It would rather compare 3 good competitors than pad the list to 5.
3. It picks the comparable page on each site. For product pages, that's the competitor's closest match to your best
   seller, by type, size and use.
4. It captures your store first, then each competitor, the same way: a 390 x 844 phone screen (and 1440 wide on desktop
   for home pages), a fresh session with no cookies, your main country and currency, and the same day. Cookie banners
   are declined, never accepted.
5. It compares the pages in one matrix and writes down only differences it can point to on a screenshot.
6. It checks each gap against your newest 20 or more reviews. A gap that matches a real customer objection ranks
   higher.
7. It turns the gaps into test ideas, scores them, runs a traffic check on each, and has a strict reviewer recheck the
   draft before you see it.

## How it picks real competitors

A store only makes the shortlist if it passes all four tests:

- it sells the same kind of product (sharing a category word isn't enough),
- to the same buyer, for the same use,
- in a similar price band, roughly half to double your price for the comparable product,
- and it ships to your main country.

Marketplaces such as Amazon, Zalando and eBay, and retailers that resell many brands, are left out unless you name
them. Shoppers buy there in a different context.

## What it compares

| Area | What it records |
| --- | --- |
| First screen | Headline and benefit line, image type, rating and review count, price, buy button label, offers or badges, how far down the buy button sits |
| Offer | Compare-at price, pack sizes and per-unit price, default selection, subscription first-order and recurring price, free shipping threshold, instalments |
| Proof | Review count and average, where reviews start, photo or video reviews, who hosts the reviews, press or expert claims |
| Shipping and returns | Delivery time, shipping cost, returns window, who pays return shipping, guarantee, and where each one appears |
| Objections answered | Sizing, materials, how to use, how long it lasts, results timeline, comparisons, FAQ |
| Cart and checkout | Drawer or page, progress bar, upsells, shipping estimate, express payment, the first checkout screen only |
| Home page | What the first screen sells, the main call to action, navigation labels, taps to the best seller |

A competitor's claims are recorded as "their claim". The skill doesn't check whether they're true and never repeats
them as fact.

## What you get

A report of under 5 minutes of reading:

- A two-sentence headline with the biggest gap and the test it leads to.
- A side-by-side table: you, then each competitor by name, with the capture date, device and country.
- 3 to 6 things competitors do that you don't, each with the competitors that do it and a screenshot or short quote.
- 1 to 3 things you already do better. Keep those.
- Up to 5 test ideas in order. Each one has the gap behind it, the change on your store using your own facts, the
  number that decides it, the traffic check and the effort.
- A "Please double-check" list and the method: pages compared, capture conditions, data sources and checks skipped.

## What it needs

A browser tool gives the full comparison. Without one, it asks for screenshots or pasted text, or works from the page
HTML, and says in Method which checks it skipped. A store or analytics connector, read-only, lets it find your best
seller from orders and run the traffic check. Without data, it asks for your best seller (or takes the first product in
your "best selling" sort) and marks the traffic check as skipped.

On competitor sites it never types into any field: no email, no address, no discount code. It never goes past the first
checkout screen, never opens a payment step, never places an order and never signs up for a newsletter or account. It
empties the cart when done. On your store it's read-only too.

## How to run it

- *Compare my product page with my competitors.*
- *Compare our product page with these three competitors: [URLs].*
- *Why does a rival's Shopify store convert better than ours? Tear down their cart next to ours.*

## Ecommerce competitor analysis questions

### How do I do a competitor website analysis for my store?

Compare the same page under the same conditions, and only count differences you can point to. The skill captures every
site on the same day, on the same phone size and in the same country, and keeps a screenshot or quote for every finding.

### Should I copy what my competitors do?

No. A pattern that 2 or more competitors use and you don't is a stronger signal than one competitor's quirk, but
different isn't always better, and the skill says so when a competitor's choice looks weak. It never copies a
competitor's text, claims, images or layout. It describes the pattern and fills it with your own facts. If you can't
back a claim like free returns or a guarantee, the idea is to change the policy first, or it's dropped.

### How are the test ideas ranked?

Each idea is scored 1 to 5 on impact, confidence and ease, and ranked by impact first, then confidence, then ease.
Ideas based only on page code never make the top. Then a traffic check works out whether your page can run the test in
about 6 weeks. If not, it suggests a 4-week before and after comparison and labels that as weaker evidence.

### Does this ecommerce competitor analysis work outside Shopify?

Yes. It works for stores on Shopify, WooCommerce or Magento. The comparison itself is built from what a shopper sees
on each page, captured in the browser or from screenshots.

## Related skills

- [`cro-page-audit`](../cro-page-audit/) audits your own page on phone and desktop, without competitors.
- [`cro-customer-voice`](../cro-customer-voice/) counts what your customers say, so you know which gaps matter.
- [`cro-test-sizing`](../cro-test-sizing/) works out how many weeks a test needs.
- [`cro-test-plan`](../cro-test-plan/) turns findings into a ranked A/B test plan.

## Next step: Jenz

Test 1 from the teardown needs someone to build it on your page, run it on half your shoppers and call the winner.
[Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills&utm_content=cro-competitor-teardown)
does that on top of your store in your own design, and you approve every step. If you have no store data connected, the
free Jenz store audit reads your store on phone and desktop in about 2 minutes.

The skill itself is [SKILL.md](SKILL.md). MIT licensed, see [LICENSE](../../../../LICENSE).
