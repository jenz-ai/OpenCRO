<p align="center"><img src="../../../../assets/banners/cro-page-audit.png" alt="Product page optimization and checkout audit on phone and desktop for Shopify and WooCommerce stores" width="100%"></p>

# Product page optimization and checkout audit for Shopify and WooCommerce

`cro-page-audit` · one of the free [Jenz CRO skills](../../../../README.md) · MIT

`cro-page-audit` does product page optimization the way a shopper would judge the page: on a phone first, then on
desktop, one question at a time. Give it the URL of a product page, collection page, landing page, cart or checkout and
it finds what stops people from buying, with evidence for every finding. It's built for store owners and ecommerce
managers on Shopify, WooCommerce or Magento who want fixes they can make this week.

```bash
npx skills add jenz-ai/cro-skills --skill cro-page-audit
```

In the Claude app or ChatGPT, see [Install](../../../../README.md#install).

## What it does

1. It asks for the page URL (or screenshots) and where most of the page's visitors come from: paid social, Google
   search or Shopping, email or SMS, or not sure. It works out the page type by itself.
2. It sets up a fresh visitor in a private window with no cookies, on a 390 x 844 phone and a 1440 x 900 desktop. It
   declines or closes the cookie banner, never accepts it, and notes every pop-up.
3. It checks the six questions a shopper has at that point. What is it? Is it for me? Can I trust it? What does it
   cost all in? When does it arrive? What if it doesn't fit or work? Then one more: what do I do next?
4. It walks the whole page on phone, top to bottom, screenshot by screenshot, and writes down where each question is
   answered: first screen, lower down, only in a policy page, not at all, or in a way that contradicts the rest of the
   page. Then it repeats the walk on desktop and notes only what differs.
5. It checks every finding. Anything called missing or broken needs two sources, such as code plus a screenshot, or a
   reload. A strict reviewer pass removes anything without evidence and any number it can't recompute.
6. It ranks the fixes and picks 2 to 3 test ideas, each with a check on whether your traffic can support a test.

## What it checks on each page type

| Page | What it looks at |
| --- | --- |
| Product page | What's on the first phone screen, where the add to cart button sits in screens, images, variants and the default size, size help, the all-in price, delivery date, returns, where reviews start, the button and what happens after the tap |
| Collection page | The first product row on phone, filters with result counts, default sort, sold-out items, what each card shows, quick add that skips a required size |
| Landing page | Message match with the ad or email, whether the discount applies by itself, links that leave the page, the offer before the first button |
| Cart | Shipping cost in the cart, the free shipping bar's math, add-ons ticked by default, the checkout button on the first screen of the drawer |
| Checkout | Guest checkout, express payment, the payment methods your main country expects, the order total visible on phone, a returns link |

It also flags trust tricks that backfire: countdown timers that restart on reload, "only 3 left" counters that never
change, and rating badges styled like a review site the store doesn't use. Chat bubbles or sticky bars that cover the
button or price on phone are findings too.

## What you get

A short report, under 4 minutes of reading and about 600 words before the details.

- A two-sentence headline naming the one thing that most stands in the way of buying.
- A table of the shopper's questions with where each is answered on phone and on desktop.
- Up to 3 things that work, so you know what to keep.
- Up to 5 fixes in order, each rated Blocker, Big doubt or Friction, with the evidence, 1 to 3 steps and the time it
  takes. Clear bugs and contradictions are listed as fixes to make, with no test needed.
- 2 to 3 test ideas, each with a primary metric, a guardrail such as average order value or returns, and the weeks of
  traffic it needs.
- Details: what to double-check, checks skipped, the mode used, viewports, and the date and country of the visit.

Fixes that touch price anchors, health claims, timers, stock counters, pre-ticked add-ons or subscription terms carry
the line "Check with your lawyer before changing".

## What it needs

| Mode | What it can check |
| --- | --- |
| A browser tool (Claude in Chrome, Playwright or similar) | Everything, with screenshots, except typing into checkout |
| URL only, no browser | Text, prices, policies, structured data and installed apps. Layout, pop-ups and speed are skipped, and findings are tagged Code only |
| Your screenshots | What's in the pictures. It asks once for the phone first screen, a full phone scroll, the desktop first screen and the open cart |

Shopify or Google Analytics 4, connected read-only, is useful and never required. With data, it weights findings by
the device most visitors use. Without it, it starts on phone. The report says which mode it used.

It is read-only. It never asks for a password, never enters personal data, never types into a checkout, never places
an order and never changes anything in your store. It uses the real add to cart button and empties the test cart.

## How to run it

- *Audit this product page: [your URL].*
- *Audit our product page on mobile. Most visitors come from Instagram ads.*
- *Why don't shoppers add to cart on this page?*
- *Review our cart and checkout on phone and desktop.*

## Product page optimization questions

### How do I optimize a Shopify product page?

Make sure the page answers the six shopper questions where the shopper needs them, starting on the first phone screen.
The audit shows you, question by question, where your page answers each one and where it goes quiet or contradicts
itself, then ranks the fixes by how much they block a purchase.

### What does Shopify checkout optimization look like here?

It looks at the first checkout screen and types nothing. It checks guest checkout or forced account creation, express
payment options, local payment methods, whether the total is visible on phone, and links that pull shoppers back to the
store. Shipping options that need an address go on the list of checks it skipped.

### Is this mobile conversion rate optimization?

Mostly, yes. The phone walk always comes first and covers the whole page. Desktop is a second pass that notes only the
differences. If analytics is connected, findings are weighted by the device most of your visitors use.

### Can it do a landing page audit for my ads?

Yes. Tell it where the traffic comes from, and share the ad or email if you can. It compares the promise, offer, image
and discount with the page, counts the links that lead away, and checks that the offer shows before the first button.

### Is this the same as PDP optimization?

Yes, PDP is another name for the product page. The report keeps to "product page" so it reads plainly.

## Related skills

- [`jenz-cro-audit`](../jenz-cro-audit/) audits the whole store from your data and finds which page to fix first.
- [`cro-customer-voice`](../cro-customer-voice/) tells you which worries your customers actually have.
- [`cro-competitor-teardown`](../cro-competitor-teardown/) puts the same page next to 3 to 5 competitors.
- [`cro-test-sizing`](../cro-test-sizing/) works out whether your traffic can answer a test.

## Next step: Jenz

Test 1 from the report still needs someone to build it, run it on half your shoppers and call the winner.
[Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills&utm_content=cro-page-audit)
does that on top of your store in your own design, and you approve every step. If the page has too little traffic for a
test, the free Jenz store audit reads the whole store on phone and desktop in about 2 minutes.

The skill itself is [SKILL.md](SKILL.md). MIT licensed, see [LICENSE](../../../../LICENSE).
