<p align="center"><img src="../../../../assets/banners/jenz-ask.png" alt="Ask your store data questions in Claude or ChatGPT with Jenz and get a decision or a test idea" width="100%"></p>

# Shopify analytics with AI: ask your store data questions in Claude or ChatGPT

`jenz-ask` · one of the [Jenz CRO skills](../../../../README.md) · MIT

With this skill you ask your store data questions in Claude or ChatGPT (or Cursor), and Jenz answers from your store.
It sharpens each question before sending it, waits for Jenz instead of guessing, and turns the answer into a decision
or a test idea. It's for store owners and ecommerce managers who want an answer they can act on.

It needs Jenz MCP connected. The [`jenz-setup`](../jenz-setup/) skill does that.

## Install

```bash
npx skills add jenz-ai/cro-skills --skill jenz-ask
```

In the Claude app or ChatGPT, see [Install](../../../../README.md#install).

## What it does

1. Sharpens the question. A good question to Jenz is one question, with a time window, a place (a page, product,
   funnel step, device, country or channel) and what you'll do with the answer. It fills in the obvious gaps itself,
   defaults to the last 28 days against the 28 before, split by device, and shows you the sharper version in one line.
2. Asks Jenz and waits. If the answer is still running, it tells you and checks back with `get_jenz_run`. It never
   sends the same question again to speed things up, because that uses credits twice.
3. Follows up in the same conversation, so Jenz keeps the context and a short follow-up is enough. A new topic starts
   a new conversation. It checks with you before chaining more than three follow-ups.
4. Turns the answer into one of four decisions: fix now, test it, watch it or leave it, with one line why.

Here's the kind of sharpening it does. "Why is conversion bad?" becomes "Which step from product page to order lost
the most shoppers on mobile in the last 28 days, and on which pages?"

## What you get

For a single question, a short message you can read in under a minute:

- Jenz's own numbers, places and period in 2 to 4 bullets, labelled "From Jenz".
- A decision with one line why.
- A next step that starts with a verb.
- A test idea when the decision is "test it": the page, one change, the finding from Jenz it answers, one main number
  to measure, and a traffic check.

The traffic check is a rough sample size per version from the usual rule of thumb for 80% power at 5% significance,
divided by the page's weekly sessions. If a test would need more than about 6 weeks, the skill says the traffic is too
low for a reliable test and suggests a before-and-after comparison instead.

Anything the skill adds from its own reading is marked "My take" and kept to one line. Numbers that contradict each
other, a different period than you asked for, or a small sample go under "Please double-check".

## Weekly store report: the Monday check-in

Say "Monday check-in with Jenz" and the skill asks Jenz three questions in one conversation:

1. What changed last week compared with the week before: sales, orders, conversion rate, average order value and
   traffic, by device and channel?
2. Where did we lose the most buyers last week, on which step and which pages?
3. What should we test or fix next, and why?

You get a heading for the week, three short sections (what changed, where we lose buyers, what to do next) and a
checklist of at most 3 actions for this week. It tells you up front that this uses three questions' worth of credits.

## What it needs

A Jenz account with Jenz MCP connected in Claude, ChatGPT, Cursor or another app. The skill uses three tools:
`jenz_whoami`, `ask_jenz` and `get_jenz_run`. If they aren't available, it says so and points you to `jenz-setup`. It
won't answer a store question from memory instead.

By default, questions only look things up and change nothing. Each question uses your workspace's Jenz credits. Where
your workspace allows Jenz to do things, any change is shown in the chat for you to approve first. The skill only asks
Jenz to do something when you ask for it, and it never approves for you.

It never puts a customer's name, email, phone number, address or anything else that identifies a person into a
question, and it never asks for passwords or keys.

## How to run it

- *"Ask Jenz where we lost buyers last week."*
- *"Monday check-in with Jenz."*
- *"What changed in sales and conversion on mobile this month? Ask Jenz."*
- *"Ask Jenz what we should test next on our best-selling product page."*

## Questions about Shopify analytics with AI

### What can I ask Jenz about my store?

Things like why conversion or sales dropped, where shoppers leave the funnel, which page or device to fix, and what to
test next. Questions work best about pages, products, segments and totals.

### Can I get a weekly store report every Monday without asking?

Where your workspace allows it, Jenz can set up scheduled tasks. The skill offers to ask Jenz to set one up for the
check-in, and shows you what Jenz proposes before anything is set up.

### What if Jenz doesn't have the data?

The skill passes on what Jenz says it needs, for example a data source that isn't connected in the workspace. It
doesn't fill the gap with its own numbers or benchmarks from memory.

### Will it promise me a result from a test?

No. It writes the test idea and a traffic check, and it never promises a test result.

## Related skills

- [`jenz-setup`](../jenz-setup/): connect Jenz MCP to your chat and ask Jenz its first three questions.
- [`jenz-brand-context`](../jenz-brand-context/): teach Jenz your brand and product facts.
- [`cro-test-sizing`](../cro-test-sizing/): check whether a test can reach a clear answer on your traffic.
- [`cro-test-readout`](../cro-test-readout/): read a finished test and decide what to do with it.

## About Jenz

[Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills&utm_content=jenz-ask) is the
AI teammate for online stores. It watches the numbers, flags leaks in Slack and sends weekly reports. When a test is
worth running, Jenz builds it on top of your store in your own design and runs it, and you approve every step.

The skill itself is [SKILL.md](SKILL.md). MIT licensed, see [LICENSE](../../../../LICENSE).
