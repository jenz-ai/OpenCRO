<p align="center"><img src="../../../../assets/banners/cro-test-plan.png" alt="Shopify A/B testing plan: a ranked 12-week test calendar with a hypothesis, metric and length for each test" width="100%"></p>

# A/B testing plan for Shopify and ecommerce stores

`cro-test-plan` · one of the free [Jenz CRO skills](../../../../README.md) · MIT

This skill turns your findings into a Shopify A/B testing plan for the next 8 to 12 weeks: which tests, in what order,
on which page, for how long, and what counts as a win. It works the same for WooCommerce and Magento stores. It's built
for store owners, ecommerce managers and agencies who aren't experimentation experts, and the plan reads in under 8
minutes.

```bash
npx skills add jenz-ai/cro-skills --skill cro-test-plan
```

In the Claude app or ChatGPT, see [Install](../../../../README.md#install).

## What it does

1. Asks what to build the plan from: an audit report, a list of test ideas, or a page on your store.
2. Reads the last 4 full weeks of traffic for each page involved from the Shopify connector or Google Analytics 4:
   visitors, add to carts, orders, revenue and the device split. Nothing connected? It asks you to paste or export
   those numbers.
3. Finds the sale weeks in the next 12 weeks from last year's orders, if connected, and lists the dates it assumed.
4. Turns each problem into one test candidate, merging ideas that fix the same problem. Each gets a hypothesis, the
   change, the page and audience, one primary metric and its guardrails.
5. Sizes every test against your real traffic: the smallest lift it can see in 2, 4 and 6 weeks, and a verdict of
   Run it, Run it bolder, or Ship and compare.
6. Scores each test 1 to 3 on money, evidence, testability and effort, with a reason for each score, and ranks them.
7. Puts the tests on a calendar: one test per page at a time, store-wide changes run alone, every test starts on a
   Monday and never crosses a sale week. It stops at 12 weeks.

## What you get

- A headline: how many tests your traffic supports and which one goes first.
- The plan table: test, page, audience, primary metric, verdict, weeks, start date and score.
- A calendar showing which test runs on which page in weeks 1 to 4, 5 to 8 and 9 to 12.
- One block per test with the hypothesis, the change, the size, the length and the decision rule, written before the
  test starts.
- Three rules for running the plan, a "next up" list of what didn't fit, and details with the sizing math and
  anything to double-check.

## What it needs

Findings to work from and traffic numbers. It reads them from the Shopify connector or Google Analytics 4, or from an
export you paste. To plan from a single page, it walks the page like a first-time shopper on a phone with a browser
tool; without a browser, it asks you to paste the page text or screenshots. A missing tool isn't an error: it skips
what needs it and lists the skipped checks.

It's read-only. It never enters personal data, places an order, changes your store or sets up a test, and never asks
for a password.

## How to run it

- *"Turn my audit findings into an A/B test plan for the next 12 weeks."*
- *"Here are 10 test ideas for my Shopify store. Which should I run first, and for how long?"*
- *"Build a testing roadmap for this product page: [your URL]."*

## Questions about A/B testing ecommerce stores

### How do you write an A/B test hypothesis?

Every test in the plan uses one form: "Because we saw [evidence], we believe [change] for [shoppers] will [effect],
measured by [metric]." The evidence has to be a real number, a screenshot finding or a customer quote from your store.
An idea with no evidence yet says so in the hypothesis and scores lowest on evidence.

### Is there an A/B testing plan template I can reuse?

Each test block follows the same shape: hypothesis, change, page and audience, primary metric and guardrails, size,
score, and a rule decided in advance. The rule is to ship if the primary metric's 95% range is above zero at the
planned end and no guardrail is clearly worse. Otherwise you keep today's page and record the lesson.

### What should I A/B test first on Shopify?

The skill ranks tests by a score out of 12. Pages with more weekly revenue score higher on money, tests backed by two
agreeing sources score higher on evidence, and quick changes score higher on effort. Ties go to money, then evidence.

### What if my store doesn't have enough traffic to A/B test?

Then the plan says so. A change the traffic can't test gets a ship-and-compare slot instead: 4 full weeks after the
change against the 4 weeks before, with no other change on that page, checked against a page you didn't change so the
season doesn't pass for a result.

## Related skills

- [`jenz-cro-audit`](../jenz-cro-audit/): a full CRO audit that gives this plan its findings.
- [`cro-test-sizing`](../cro-test-sizing/): the sample size and length math for one test, in more depth.
- [`cro-test-readout`](../cro-test-readout/): read a finished test and decide to ship it, run it longer or stop it.
- [`cro-competitor-teardown`](../cro-competitor-teardown/): turn gaps against 3 to 5 competitors into test ideas.

## Next step: Jenz

Test 1 needs someone to build it, run it for its full length and call the winner, and the next test waits on it.
[Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills&utm_content=cro-test-plan)
runs the plan on top of your store, one test per page, and you approve every step.

The skill itself is [SKILL.md](SKILL.md). MIT licensed, see [LICENSE](../../../../LICENSE).
