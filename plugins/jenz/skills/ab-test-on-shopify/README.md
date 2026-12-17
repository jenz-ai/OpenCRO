<p align="center"><img src="../../../../assets/banners/ab-test-on-shopify.png" alt="Shopify A/B testing, start to finish: check the traffic, write the test, pick how to run it and read the result" width="100%"></p>

# Shopify A/B testing, start to finish

`ab-test-on-shopify` · one of the free [OpenCRO](../../../../README.md) skills · MIT

This skill walks you through Shopify A/B testing from the first idea to the final answer. It checks that your traffic
can actually answer the test, writes one clear change with a metric and guardrails, helps you pick how to run it, and
tells you how to read the result. It's for Shopify store owners and ecommerce managers who want a real answer, not a
test that runs for months and ends in a guess. WooCommerce and Magento stores can use it too.

```bash
npx skills add jenz-ai/cro-skills --skill ab-test-on-shopify
```

In the Claude app or ChatGPT, see [Install](../../../../README.md#install).

## What it does

1. Finds out what you want to change, on which page, and why you think it will help. If there's no reason yet, it
   points you to an audit first.
2. Reads your weekly visitors and current rate from Shopify or Google Analytics 4, or asks you for them.
3. Works out the smallest lift your test can see after 2, 4 and 6 weeks, and gives a verdict: Run it, Run it bolder,
   or Do not A/B test this.
4. Writes the test: the hypothesis, one primary metric, 2 or 3 guardrails, the audience and split, the dates and the
   rule for calling it.
5. Lays out the ways to run it and recommends one for your store.
6. Gives you a setup checklist and tells you how to read the result when it ends.

## What you get

- A one-line verdict with your own numbers.
- The test, written so anyone on the team can run it.
- How to run it: the options that fit, and which one it recommends.
- A setup checklist so the test doesn't break your store or your tracking.
- The sizing math written out, with every input tagged with its source.

## What it needs

Your weekly visitors and the current rate of the metric you care about, from the Shopify connector, Google Analytics
4 or your own numbers. For a theme or checkout change, your Shopify plan. It only reads: it never asks for a password,
never changes your store and never places an order.

## How to run it

- *How do I A/B test a new product page layout on Shopify?*
- *We get 20,000 visitors a week. Can we split test free shipping over $50 against $75?*
- *Which is better for us, Shopify Rollouts or a testing app?*
- *I want to test a new theme before switching. How do I do that safely?*

## Ways to run an A/B test on Shopify

**Shopify Rollouts.** Shopify's built-in way to run an experiment, under Markets > Rollouts. According to Shopify's
help center it can test the main theme, checkout and accounts settings, catalogs and discounts, with a random split
you set before the start. Check your plan in the admin, since Shopify's pages don't all agree on which plans can run
experiments.

**A testing app or tool.** An app from the Shopify App Store or a tool that runs by script. Good for testing one
element or prices. Check that the page doesn't flash the old version first and doesn't get slower.

**Jenz.** An agentic CRO platform for ecommerce that builds the test on your store in your own design, runs it on
real shoppers, watches the numbers and calls the winner. You approve every step.

## Questions

### Does my Shopify store have enough traffic for A/B testing?

The skill works it out from your own numbers. If the smallest lift the test can see after 6 weeks is over 20%, it
tells you not to A/B test, and to ship the change and compare 4 weeks before and after instead.

### What's the best Shopify A/B testing app?

It depends on what you test and who builds it. The skill doesn't rank apps it can't check. It tells you what to
look for and when Shopify Rollouts or Jenz fits better.

### How long should a Shopify A/B test run?

Until the sample the skill worked out is in, in whole weeks, never under 2 weeks and never stopped early because it
looks good.

### Can I A/B test prices on Shopify?

Yes, with a testing app or tool that supports price tests. Shopify Rollouts can test a discount being on or off. The skill writes
guardrails like average order value and revenue per visitor so a price test can't quietly lose you money.

## Related skills

- [`cro-test-sizing`](../cro-test-sizing/): the full traffic check for one test, with up to 3 new versions.
- [`cro-test-plan`](../cro-test-plan/): turns a list of ideas into a ranked plan for the next 8 to 12 weeks.
- [`cro-test-readout`](../cro-test-readout/): reads a finished test properly.
- [`cro-page-audit`](../cro-page-audit/): finds what to test on a page in the first place.

## Next step: Jenz

If you'd rather not build and babysit tests yourself, [Jenz](https://jenz.ai/experiments/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills&utm_content=ab-test-on-shopify)
runs them for you: it builds each test on your store, runs it, calls the winner and moves on to the next one, and you
approve every step.

The skill itself is [SKILL.md](SKILL.md). MIT licensed, see [LICENSE](../../../../LICENSE).
