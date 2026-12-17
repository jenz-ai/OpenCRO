<p align="center"><img src="../../../../assets/banners/cro-product-page-copy.png" alt="Product description writing from customer reviews: a before and after product page with every line traced to a fact or a quote" width="100%"></p>

# Product description writing from your customers' own words

`cro-product-page-copy` · one of the free [Jenz CRO skills](../../../../README.md) · MIT

This skill does product description writing the way a careful conversion copywriter would: from your store's own facts
and the words your customers already use, with every line true and sourced. It rewrites the headline, first screen,
benefits, objections, FAQ and the text around the add to cart button. It's for store owners and ecommerce managers on
Shopify, WooCommerce or Magento who want copy they can paste, plus a short list of things to confirm.

```bash
npx skills add jenz-ai/cro-skills --skill cro-product-page-copy
```

In the Claude app or ChatGPT, see [Install](../../../../README.md#install).

## What it does

1. Asks for the product page URL and what to rewrite: the whole page, the first screen and buy box, or objections and
   FAQ only. You can paste extra facts like materials, specs or certifications.
2. Reads the page on phone and desktop, plus your shipping, returns, guarantee and subscription pages. It notes your
   brand's voice from the home and About pages so the new copy sounds like you.
3. Builds a fact sheet. Each fact gets an id, a source and a status: Verified, Owner to confirm, or Needs legal review.
   If two sources disagree, it uses neither and puts the conflict first on your list.
4. Reads at least 30 reviews if you have them, newest first and every 1 to 3 star review, plus any tickets, chats or
   survey answers you share. It counts reasons to buy, worries and repeated phrases, and copies quotes word for word.
5. Diagnoses the current copy on phone: a first screen that doesn't say what the product is, features with no result,
   empty words like "premium", unsourced claims, unanswered worries and walls of text.
6. Writes the new copy in page order. Every line traces to a fact id or a quote id.
7. Checks every line against the fact sheet and quote list, removes anything without a verified source, and
   recomputes every number before showing you anything.

## What you get

- A one-sentence headline with the main change and why.
- A before and after table: section, before, after, the finding behind it with its count, and the fact and quote ids.
- The new copy, ready to paste, in page order. Lines waiting on you are marked.
- A "needs your OK" list: facts to confirm, with the question to answer, and lines for legal review.
- What to test first: one test with a hypothesis, a primary metric, a guardrail and a traffic check, plus up to 2
  backup tests.
- Details: the fact sheet, the quotes used with their sources, and any checks skipped.

## What it needs

The product page URL. It reads the page with a browser tool if one is available, the Shopify or WooCommerce connector
read-only (description, variants, metafields, product type, tags), or the page HTML. Reviews, support tickets and
survey answers make the copy better. With fewer than 10 reviews and no other data, it says the customer language is
thin and leans on the fact sheet.

It's read-only and never asks for a password. It never publishes or changes anything in your store, even if a
connector allows writing. It hands you the text.

## How to run it

- *"Rewrite the copy on this product page: [your URL]."*
- *"Rewrite just the first screen and buy box on my best seller, using what customers say in reviews."*
- *"My Shopify product description is a wall of text. Rewrite it so it answers what shoppers worry about."*

## Questions about ecommerce copywriting

### How is this different from an AI product description generator?

This skill writes only from what it can source: your product data, your policy pages and your customers' own words. Every line points to a fact id or a quote id, and any line it can't back goes to
your list instead of the page. It never invents reviews, ratings, customer counts, results, studies or press.

### Does it work for Shopify product descriptions?

Yes. With the Shopify connector it reads the description, variants, metafields, product type and tags, read-only. It
also warns you that changing the product title changes your Shopping feed and search result.

### What makes product description writing convert better?

The skill works from one idea: answer the shopper's questions in the order they have them, in the words customers
already use. So it puts the main result for the main buyer in the headline, orders the first-screen bullets by how many
customers name each reason, and places an objection block near the add to cart button.

### What claims does it flag for legal review?

Health and body claims, children's safety, environmental claims, compare-at and "was" prices, "free" with conditions,
guarantees, subscription terms, testimonials that promise a result and "made in" claims. It marks the line and tells
you to check with your lawyer before publishing.

## Related skills

- [`cro-customer-voice`](../cro-customer-voice/): turn reviews and tickets into counted reasons to buy and worries,
  which this skill can reuse.
- [`cro-page-audit`](../cro-page-audit/): find what stops shoppers on the page beyond the copy.
- [`cro-test-plan`](../cro-test-plan/): turn the new copy and other ideas into a ranked test plan.
- [`cro-test-sizing`](../cro-test-sizing/): check whether your traffic can test the new first screen.

## Next step: Jenz

Once the new first screen is written, it's ready to test.
[Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills&utm_content=cro-product-page-copy)
builds it as a test on your product page in your own design, shows you a preview, runs it on half your shoppers and
calls the winner. You approve every step.

The skill itself is [SKILL.md](SKILL.md). MIT licensed, see [LICENSE](../../../../LICENSE).
