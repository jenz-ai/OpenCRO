<p align="center"><img src="../../../../assets/banners/cro-test-sizing.png" alt="A/B test sample size and minimum detectable effect for an online store, worked out for 2, 4 and 6 weeks of traffic" width="100%"></p>

# A/B test sample size and minimum detectable effect for your store

`cro-test-sizing` · one of the free [Jenz CRO skills](../../../../README.md) · MIT

This skill works out the A/B test sample size and minimum detectable effect for a test on your store, from your real
traffic, before anyone builds anything. It tells you whether the test can reach a clear answer, how long to run it, and
what to do if it can't. It's for store owners and ecommerce managers on Shopify, WooCommerce or Magento who aren't
statisticians, and the verdict reads in under 3 minutes.

```bash
npx skills add jenz-ai/cro-skills --skill cro-test-sizing
```

In the Claude app or ChatGPT, see [Install](../../../../README.md#install).

## What it does

1. Gets the inputs: the page and the change, weekly visitors in the audience that will see it, the current rate of
   the primary metric, and how many new versions you want to test. It reads them from connected tools first and asks
   only for what's missing, in one message.
2. Checks the base. Testing tools split by visitor, so it uses visitors where it can and warns you if it only has
   sessions. The rate and the visitor count must come from the same 4 weeks, and a week with a sale or launch is left
   out.
3. Does the math in a scratch calculation: the sample size per version and the smallest lift the test can see after
   2, 4 and 6 weeks.
4. Counts how many new versions your traffic supports, from 1 to 3.
5. Gives a verdict and what to do next, with the three ways tests go wrong.

## What you get

- A one-line verdict: Run it, Run it bolder, or Do not A/B test this, ship and compare, with the reason in your
  store's numbers.
- A table for 2, 4 and 6 weeks: visitors per version and the smallest lift it can see, written like
  "2.5% to 3.1% (+24%)".
- How many versions your traffic supports.
- 3 to 6 steps: the test length with start and end dates, the levers or the ship-and-compare steps, and the warnings.
- Details: every input tagged with its source, the formula, the calculation written out step by step, and anything
  to double-check.

## What it needs

The last 4 full weeks of visitors, add to carts and orders for the page you want to test. It reads them from the
Shopify connector or Google Analytics 4. Without a connector, it asks you to paste the numbers or share a screenshot of
your analytics.

It's read-only. It never changes anything in your store or your testing tool, and never asks for a password.

## How to run it

- *"Do I have enough traffic to A/B test my product page, and how long should it run?"*
- *"I get about 6,000 visitors a week and 2.5% order. What's the smallest lift a test can see?"*
- *"Can I test two new versions of my cart page at once, or is that too many?"*

## A/B test sample size questions

### How big a sample does an A/B test need?

It depends on your current rate and the size of change you want to see. The skill uses the standard two-proportion
formula at 95% confidence (two-sided) and 80% power:

```
n = [ z_a x sqrt(2 x pbar x (1 - pbar)) + z_b x sqrt(p1 x (1 - p1) + p2 x (1 - p2)) ]^2 / (p2 - p1)^2
where pbar = (p1 + p2) / 2
```

Here n is visitors per version, p1 is today's rate, p2 is the rate you want to detect, z_a is 1.9600 and z_b is
0.8416. With more than one new version, it splits the 5% across the comparisons: z_a is 2.2414 for 2 new versions and
2.3940 for 3.

### What is the minimum detectable effect?

It's the smallest lift a test can see with the visitors it gets. The skill calls it "the smallest lift it can see". It
starts with a first guess, then refines it until it stops changing, since the first guess alone is too optimistic. Its
self-check: a 9% rate with 12,000 visitors per version gives 1.06 points, or 11.8% relative. If the numbers don't
match that, it fixes the arithmetic before answering.

### How long should an A/B test run?

The skill gives you an A/B test duration in whole weeks: at least 2, and it never plans past 6, because shoppers clear
cookies and switch devices and the season moves under the test. Run it means the smallest lift
is 10% or less within 6 weeks. Run it bolder means it's over 10% but 20% or less at 6 weeks. Over 20%, it tells you not
to A/B test and to ship and compare instead: 4 full weeks after against the 4 weeks before. These cut-offs are a
planning rule. They say how big a change has to be for the test to see it, and never what the change will do.

### Can I use this as an A/B test calculator?

Yes, and it shows its work. The scratch calculation, the inputs and the formula all go in Details so anyone can redo
it. With a code tool it runs a short Python function from [SKILL.md](SKILL.md).

### What if the test is too small to reach statistical significance?

For Run it bolder, it offers levers in order and recomputes with each one: measure add to cart instead of orders,
test the whole template to pool traffic, make the change bigger, or test one new version for the full 6 weeks.

## Related skills

- [`cro-test-plan`](../cro-test-plan/): size and rank a whole list of tests into a 12-week plan.
- [`cro-test-readout`](../cro-test-readout/): read the result once the test has run.
- [`cro-page-audit`](../cro-page-audit/): find what to test on a page in the first place.

## Next step: Jenz

If the verdict is Run it, the test needs someone to build it, run it for its full length and call the winner.
[Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills&utm_content=cro-test-sizing)
does that on top of your store, and you approve every step. If it's ship and compare, Jenz watches the metric every
day, flags a drop in Slack and sends a weekly report.

The skill itself is [SKILL.md](SKILL.md). MIT licensed, see [LICENSE](../../../../LICENSE).
