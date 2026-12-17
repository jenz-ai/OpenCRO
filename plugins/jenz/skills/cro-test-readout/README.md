<p align="center"><img src="../../../../assets/banners/cro-test-readout.png" alt="A/B test statistical significance readout for an online store: split check, 95% range and a ship, run longer or stop decision" width="100%"></p>

# A/B test statistical significance and results, read properly

`cro-test-readout` · one of the [Jenz CRO skills](../../../../README.md) · MIT

This skill checks A/B test statistical significance the way a careful reviewer would: first whether the numbers can be
trusted, then what they say, then what to do. Paste your numbers or upload your testing tool's export, and you get a
plain decision to ship it, run it longer or stop it. It's built for store owners and ecommerce managers on Shopify,
WooCommerce or Magento who want a readout they can act on in under 4 minutes of reading.

It never calls a winner on a peek, and it never turns "no clear difference" into a win or a loss.

## Install

```bash
npx skills add jenz-ai/cro-skills --skill cro-test-readout
```

In the Claude app or ChatGPT, see [Install](../../../../README.md#install).

## What it does

1. Gets the numbers. If you haven't shared them, it asks once for visitors, orders and revenue per version plus the
   start date. The planned length and split, order values, and device and new vs returning numbers help too. It
   recomputes everything from the raw counts and won't base a decision on a "chance to be best" figure.
2. Checks the split. A chi-square test compares the visitors each version got with the planned split. It also
   compares the tool's orders with your store's orders for the same days.
3. Checks the length and the sample. Under 7 days, it doesn't read the result at all. It flags tests that don't
   cover whole weeks, compares visitors with the planned sample, spots a peek, and works out the smallest lift the
   test could have seen.
4. Reads the primary metric. For each new version against the current page: the difference with a 95% range, the
   p-value, and the relative lift with its own range. With more than one new version, it splits the 5% across the
   comparisons.
5. Reads the guardrails. Revenue per visitor every time. Average order value when the change touches price, offer,
   bundles, shipping or the cart. Return rate when the change touches what shoppers expect, and only once the return
   window has closed.
6. Looks at the splits by device and by new vs returning visitors, labelled exploratory.
7. Decides from a fixed table, taking the first row that fits.

Before it trusts its own math, it runs a worked self-check and recomputes every number twice.

## What you get

- A decision in one bold line (Ship it, Run it longer or Stop it) and one sentence why, with the real number.
- A table for the primary metric and each guardrail: current page, new version, the difference with its 95% range,
  and a verdict such as Clear win, No clear difference, Not decided yet or Clearly worse.
- "Can we trust it?" with Pass or Fail on four checks: even split, whole weeks and planned length, planned sample, and
  tracking that matches your orders. Then the smallest lift this test could see.
- A small table by device and new vs returning, marked "Exploratory: not a basis for a decision."
- The lesson to keep: one or two lines you can reuse in your next test, whatever the result.
- A build brief when the answer is Ship it, so whoever builds the winner knows what to build, how to check it and
  what to watch for 4 full weeks after launch.
- Details with every input tagged by source, the math written out step by step, and a "Please double-check" list.

## What it needs

Per version: visitors, conversions on the primary metric, orders and revenue, plus the start date. Order values (an
order-level export, or the average order value and its standard deviation) give revenue per visitor a range. Without
them, you get the two averages marked "no range". Your store's own order count for the same days lets it check the
tracking.

It's read-only. It never stops, changes or starts a test, never changes the store, and never asks for passwords. It
doesn't use benchmarks from memory. If it needs one, it looks it up with a web search and cites the page.

## How to run it

- *"Here is my A/B test export. Did the new version win?"*
- *"Version A had 600 orders from 24,000 visitors, version B had 680 from 24,310. Is that significant?"*
- *"Our test has run for 9 days and looks like a winner. Can we stop it now?"*

## Questions about A/B test significance

### How does it decide if A/B test results are significant?

It builds a 95% range for the difference between the new version and the current page. If that range doesn't include
zero, the result is clear. With two or three new versions, it uses a stricter cut-off for each comparison. If your
tool's p-value differs a little from its own, it mentions that only when it would change the call.

### What is a sample ratio mismatch, and why does it matter?

It's when the versions get a different share of visitors than you planned. The skill calls it an uneven split and
tests it at p below 0.001. If the split is uneven, no result can be trusted in either direction, so the decision is to
stop, fix the cause and restart. It names the usual suspects: a redirect test, a slower new version that loses
shoppers before they're counted, bots, a cookie banner that drops declined visitors from one version, or tracking
missing on one version.

### Can I stop a test early when it looks like a winner?

No. A test that's still running, or was stopped the moment it looked significant, is a peek. A peek is never a winner,
however good it looks, so the decision is Run it longer, to the planned end date. The only reason to stop early is
harm: the primary metric or a guardrail is clearly worse and the loss matters to you, or the new version is broken.

### What does "no clear difference" mean?

The skill tells you which kind it is. Either the whole range sits below the smallest lift worth having, so the change
is too small to matter, or the range is wide and the test couldn't tell, so a bolder version is worth trying. You can
still keep the change for other reasons if no guardrail is clearly worse. The readout calls that "kept without proof".

### What if my test never had a planned sample?

It sets one before it looks at any difference, from the current page's rate and weekly visitors, using the
`cro-test-sizing` method: the shortest of 2, 4 or 6 weeks where the smallest visible lift is 10% or less, else 6 weeks.
The readout says the plan was set afterwards.

## Related skills

- [`cro-test-sizing`](../cro-test-sizing/): check whether a test can reach a clear answer on your traffic before you start it.
- [`cro-test-plan`](../cro-test-plan/): turn audit findings or test ideas into a ranked plan for the next 8 to 12 weeks.
- [`jenz-ask`](../jenz-ask/): ask Jenz about your store's numbers from the chat and turn each answer into a decision.

## Next step: Jenz

Every readout ends with a lesson that points to the next test. [Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills&utm_content=cro-test-readout)
plans that test, builds it on top of your store, runs it and calls the winner when it's clear, with your approval at
every step. If you work in Claude, ChatGPT or Cursor, you can connect Jenz MCP and keep asking about your store's
numbers in the chat.

The skill itself is [SKILL.md](SKILL.md). MIT licensed, see [LICENSE](../../../../LICENSE).
