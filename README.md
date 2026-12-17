<p align="center">
  <a href="https://meetjenz.com/audit/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills">
    <img src="assets/hero.png" alt="Jenz CRO skills: free CRO skills for ecommerce stores, for Claude, ChatGPT, Claude Code, Cursor and Codex" width="100%">
  </a>
</p>

<p align="center">
  <a href="#skills"><img src="https://img.shields.io/badge/skills-13-2A53A5" alt="13 skills"></a>
  <a href="https://github.com/jenz-ai/cro-skills/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-2A53A5" alt="MIT license"></a>
  <a href="#install"><img src="https://img.shields.io/badge/install-npx%20skills%20add%20jenz--ai%2Fcro--skills-0F1115" alt="Install with npx skills add jenz-ai/cro-skills"></a>
  <a href="#works-with"><img src="https://img.shields.io/badge/works%20with-Claude%20%C2%B7%20ChatGPT%20%C2%B7%20Claude%20Code%20%C2%B7%20Cursor%20%C2%B7%20Codex-2A53A5" alt="Works with Claude, ChatGPT, Claude Code, Cursor and Codex"></a>
</p>

# Jenz CRO skills: free CRO skills for ecommerce stores

**Free agent skills that do conversion rate optimization (CRO) for online stores.** They turn Claude, ChatGPT, Claude
Code, Cursor or Codex into a CRO consultant for your Shopify, WooCommerce or Magento store: audit the store or one
page, read what your customers say, check your offer and how AI search sees you, then plan, size and read A/B tests.
Every finding comes from your own store, and every fix is something a store owner can act on this week.

Made by [Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills), the AI teammate for
online stores.

```bash
npx skills add jenz-ai/cro-skills
```

**Contents:** [Quick start](#quick-start) · [The CRO loop](#the-cro-loop) · [What you get](#what-you-get) ·
[Skills](#skills) · [Starter prompts](#starter-prompts) · [Install](#install) · [Works with](#works-with) ·
[How the skills work](#how-the-skills-work) · [FAQ](#faq)

## Quick start

1. **Install the skills.** Run `npx skills add jenz-ai/cro-skills`, or add them in the Claude app or ChatGPT
   ([all the ways](#install)).
2. **Connect your store data.** Shopify, WooCommerce, Magento, Google Analytics 4 or a few CSV exports. The skills
   only read.
3. **Ask in plain words.** *"Run the Jenz CRO audit on my store."* The right skill loads on its own and asks only for
   what it cannot find.
4. **Act on the result.** You get the biggest leak, what it costs you and the fixes in order. Fix it, or turn it
   into an A/B test.

### Who it is for

- **Store owners** who want to know why visitors do not buy, without hiring an agency first.
- **Ecommerce and growth managers** who need a ranked list of what to fix and test next, with the numbers behind it.
- **Agencies and freelancers** who audit client stores and want the same careful method every time.
- **Developers** who build stores and want their coding agent to check a page before it ships.

## The CRO loop

Conversion rate optimization is not a one-off audit. It is a loop: find where shoppers drop off, decide what to
test, check that your traffic can answer the test, run it, and learn from the result. Then the next leak.

The skills cover every step you can do from a chat. Step 4, running the test on your live store, is where
[Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills) comes in.

<p align="center">
  <img src="assets/cro-loop.png" alt="The CRO loop: find where the store loses sales, plan tests, size them, test with Jenz, learn from the result, then again" width="100%">
</p>

| Step | What happens | Skills |
|---|---|---|
| **Find** | Where your store loses sales, and why | jenz-cro-audit, cro-page-audit, cro-customer-voice, cro-competitor-teardown, cro-offer-check, ai-search-visibility |
| **Plan** | The tests worth running, in order, and better copy to test | cro-test-plan, cro-product-page-copy |
| **Size** | Whether your traffic can give a clear answer, and how many weeks it takes | cro-test-sizing |
| **Test** | The change built on your store and run as an A/B test, with your approval | Jenz |
| **Learn** | Ship it, run it longer or stop it | cro-test-readout |

## What you get

Not a list of best practices. A report about your own store, written so the person who runs it can act on it this
week:

- **One line on top** that says where you lose the most buyers.
- **What fixing it is worth**, estimated in $ from your own orders, and how it was calculated.
- **Your funnel next to healthy stores**, step by step, so you see which step is the problem and which ones are fine.
- **Fixes in the order to do them**, each with the problem, the steps, the time it takes and the expected impact.
- **Proof for every finding**: the page, the number or the customer quote it comes from.

<p align="center">
  <img src="assets/report-example-v2.png" alt="Example CRO audit report for a made-up store: the biggest leak and what fixing it is worth, the funnel next to healthy stores, and 5 fixes in order, with fix 1 shown on a phone" width="100%">
</p>

<p align="center"><sub>An example for a made-up store. Your report uses your own numbers.</sub></p>

## Skills

13 skills in two groups. Install all of them, or one with `--skill <name>`. Each skill has its own README: what it does,
what you get and how to run it.

The **CRO skills** work on any store with no account: they find the problems, plan the tests and read the results.
The **Jenz skills** connect your chat to Jenz, so you can ask about your store's live data and keep the loop going
every week.

### CRO skills: free, for any store, no account

<table>
<tr>
<td width="50%" valign="top">
<a href="plugins/jenz/skills/jenz-cro-audit"><img src="assets/cards/jenz-cro-audit.png" alt="jenz-cro-audit: The full CRO audit from your own store data: your biggest leak and what fixing it is worth, your funnel next to benchmarks, and 5 fixes in the order to do them."></a>
<p><a href="plugins/jenz/skills/jenz-cro-audit"><b>jenz-cro-audit</b></a><br>The full CRO audit from your own store data: your biggest leak and what fixing it is worth, your funnel next to benchmarks, and 5 fixes in the order to do them.</p>
</td>
<td width="50%" valign="top">
<a href="plugins/jenz/skills/cro-page-audit"><img src="assets/cards/cro-page-audit.png" alt="cro-page-audit: One page on phone and desktop, checked against the questions a shopper has right there: product page, collection, landing page, cart or checkout."></a>
<p><a href="plugins/jenz/skills/cro-page-audit"><b>cro-page-audit</b></a><br>One page on phone and desktop, checked against the questions a shopper has right there: product page, collection, landing page, cart or checkout.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="plugins/jenz/skills/cro-customer-voice"><img src="assets/cards/cro-customer-voice.png" alt="cro-customer-voice: Reviews, support tickets and surveys turned into counted reasons to buy and counted worries, with real quotes, and what your site does not yet answer."></a>
<p><a href="plugins/jenz/skills/cro-customer-voice"><b>cro-customer-voice</b></a><br>Reviews, support tickets and surveys turned into counted reasons to buy and counted worries, with real quotes, and what your site does not yet answer.</p>
</td>
<td width="50%" valign="top">
<a href="plugins/jenz/skills/cro-competitor-teardown"><img src="assets/cards/cro-competitor-teardown.png" alt="cro-competitor-teardown: One page type next to 3 to 5 competitors, and the gaps turned into tests for your store."></a>
<p><a href="plugins/jenz/skills/cro-competitor-teardown"><b>cro-competitor-teardown</b></a><br>One page type next to 3 to 5 competitors, and the gaps turned into tests for your store.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="plugins/jenz/skills/cro-offer-check"><img src="assets/cards/cro-offer-check.png" alt="cro-offer-check: Free shipping threshold, bundles, quantity breaks, subscriptions and returns, checked against your real order values."></a>
<p><a href="plugins/jenz/skills/cro-offer-check"><b>cro-offer-check</b></a><br>Free shipping threshold, bundles, quantity breaks, subscriptions and returns, checked against your real order values.</p>
</td>
<td width="50%" valign="top">
<a href="plugins/jenz/skills/ai-search-visibility"><img src="assets/cards/ai-search-visibility.png" alt="ai-search-visibility: What ChatGPT, Google AI Overviews, Perplexity and Gemini can read about your store, next to what shoppers see."></a>
<p><a href="plugins/jenz/skills/ai-search-visibility"><b>ai-search-visibility</b></a><br>What ChatGPT, Google AI Overviews, Perplexity and Gemini can read about your store, next to what shoppers see.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="plugins/jenz/skills/cro-product-page-copy"><img src="assets/cards/cro-product-page-copy.png" alt="cro-product-page-copy: Product page copy rewritten from your own facts and your customers' words, every claim true, with a before and after."></a>
<p><a href="plugins/jenz/skills/cro-product-page-copy"><b>cro-product-page-copy</b></a><br>Product page copy rewritten from your own facts and your customers' words, every claim true, with a before and after.</p>
</td>
<td width="50%" valign="top">
<a href="plugins/jenz/skills/cro-test-plan"><img src="assets/cards/cro-test-plan.png" alt="cro-test-plan: Findings turned into a ranked A/B test plan: hypothesis, metric, guardrails and timing for each test."></a>
<p><a href="plugins/jenz/skills/cro-test-plan"><b>cro-test-plan</b></a><br>Findings turned into a ranked A/B test plan: hypothesis, metric, guardrails and timing for each test.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="plugins/jenz/skills/cro-test-sizing"><img src="assets/cards/cro-test-sizing.png" alt="cro-test-sizing: Whether your traffic can answer a test: the sample size, the smallest change it can detect and how many weeks it needs."></a>
<p><a href="plugins/jenz/skills/cro-test-sizing"><b>cro-test-sizing</b></a><br>Whether your traffic can answer a test: the sample size, the smallest change it can detect and how many weeks it needs.</p>
</td>
<td width="50%" valign="top">
<a href="plugins/jenz/skills/cro-test-readout"><img src="assets/cards/cro-test-readout.png" alt="cro-test-readout: A finished test read properly: the split checked, the result with its range, the guardrails, and ship it, run it longer or stop it."></a>
<p><a href="plugins/jenz/skills/cro-test-readout"><b>cro-test-readout</b></a><br>A finished test read properly: the split checked, the result with its range, the guardrails, and ship it, run it longer or stop it.</p>
</td>
</tr>
</table>

### Jenz skills: for Jenz MCP

<table>
<tr>
<td width="50%" valign="top">
<a href="plugins/jenz/skills/jenz-setup"><img src="assets/cards/jenz-setup.png" alt="jenz-setup: Connects Jenz MCP to Claude, ChatGPT or Cursor, checks it works, and asks Jenz the first three questions about your store."></a>
<p><a href="plugins/jenz/skills/jenz-setup"><b>jenz-setup</b></a><br>Connects Jenz MCP to Claude, ChatGPT or Cursor, checks it works, and asks Jenz the first three questions about your store.</p>
</td>
<td width="50%" valign="top">
<a href="plugins/jenz/skills/jenz-ask"><img src="assets/cards/jenz-ask.png" alt="jenz-ask: Ask Jenz about your store's data from your own chat, follow up, and run a weekly check-in."></a>
<p><a href="plugins/jenz/skills/jenz-ask"><b>jenz-ask</b></a><br>Ask Jenz about your store's data from your own chat, follow up, and run a weekly check-in.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="plugins/jenz/skills/jenz-brand-context"><img src="assets/cards/jenz-brand-context.png" alt="jenz-brand-context: Gathers your brand and product facts and sends them to Jenz as drafts, for you to review before Jenz uses them."></a>
<p><a href="plugins/jenz/skills/jenz-brand-context"><b>jenz-brand-context</b></a><br>Gathers your brand and product facts and sends them to Jenz as drafts, for you to review before Jenz uses them.</p>
</td>
<td width="50%" valign="top" align="center">
<p><br><br><b>Next skill?</b><br>Tell us what you want your agent to do for your store.<br><br><a href="https://github.com/jenz-ai/cro-skills/issues"><b>Open an issue</b></a></p>
</td>
</tr>
</table>

## Starter prompts

You do not need to name a skill. Ask the way you would ask a colleague, and the agent picks the skill that fits.

| Ask | Skill |
|---|---|
| *Run the Jenz CRO audit on my store.* | jenz-cro-audit |
| *Audit our product page on mobile.* | cro-page-audit |
| *Go through our reviews: why do people buy, and what holds them back?* | cro-customer-voice |
| *Compare our product page with these three competitors.* | cro-competitor-teardown |
| *Is our free shipping threshold set right?* | cro-offer-check |
| *What does ChatGPT see when it reads our store?* | ai-search-visibility |
| *Rewrite our best seller's product page from what customers say.* | cro-product-page-copy |
| *Turn these findings into a test plan for the next quarter.* | cro-test-plan |
| *Do we have enough traffic to test our cart page?* | cro-test-sizing |
| *Our test ended. Should we ship it?* | cro-test-readout |
| *Connect Jenz and tell me where we lost buyers this month.* | jenz-setup, jenz-ask |

## Install

Pick the way that fits how you work. In a terminal, one command adds all 13 skills to every agent you use. In the
Claude app you add the marketplace once. In ChatGPT you upload a skill as a file. And if you only
want to try one, you can paste it into any chat.

<p align="center"><img src="assets/install.png" alt="Install: one npx command in the terminal, Add marketplace in the Claude app, Upload in ChatGPT, or paste a skill into any chat" width="100%"></p>

### One command (Claude Code, Codex, Cursor and other agents)

```bash
npx skills add jenz-ai/cro-skills
```

It finds the skills and asks which agents to add them to. One skill only:

```bash
npx skills add jenz-ai/cro-skills --skill cro-page-audit
```

### Claude app (claude.ai and desktop)

1. Turn on code execution: **Settings > Capabilities > Code execution and file creation**.
2. Go to **Plugins**, click **Add**, then **Add marketplace**, and add `jenz-ai/cro-skills`.

Or upload one skill: download it from [meetjenz.com/audit](https://meetjenz.com/audit/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills),
then **Plugins > Add > Upload plugin**. The page has a step-by-step guide with pictures.

### Claude Code

```
/plugin marketplace add jenz-ai/cro-skills
/plugin install jenz@jenz-cro-skills
```

The skills then show up as `jenz:<skill-name>`.

### ChatGPT (Business, Enterprise, Edu)

Zip a skill's folder (or download the audit from [meetjenz.com/audit](https://meetjenz.com/audit/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills)),
then **Plugins > Skills > Add > Upload from your computer**.

### No install

Open a skill's `SKILL.md`, copy the text into a new chat in Claude or ChatGPT and press send. It works on any plan.

## Works with

The skills sit between your store and the AI you already use. On one side they read your orders, funnel and pages
from your store platform and analytics. On the other they run inside Claude, ChatGPT or your coding agent. Nothing to
host and no new dashboard to learn.

<p align="center"><img src="assets/works-with.png" alt="Works with Shopify, WooCommerce, Magento and Google Analytics 4 on the store side, and Claude, ChatGPT, Claude Code and Cursor on the AI side" width="100%"></p>

| | Claude | ChatGPT | Claude Code | Cursor | Codex |
|---|:---:|:---:|:---:|:---:|:---:|
| Install as skills | Yes | Business, Enterprise, Edu | Yes | Yes | Yes |
| Paste a skill as a prompt | Any plan | Any plan | Yes | Yes | Yes |

| Store platform | Store data | Funnel data |
|---|---|---|
| Shopify | Shopify connector | Shopify analytics |
| WooCommerce | WooCommerce MCP, read-only key | Google Analytics 4 |
| Magento / Adobe Commerce | An MCP extension or CSV exports | Google Analytics 4 |
| Other | CSV exports | Google Analytics 4 if you have it |

Skills that look at a live page work best with a browser tool, such as Claude in Chrome or Playwright. Without one,
they ask for screenshots or a URL and say which checks they skipped.

## How the skills work

- **Your store, not a checklist.** Every finding comes from your own data, your own pages or your own customers'
  words, with the evidence next to it.
- **Checked twice.** Anything called missing or broken needs two sources. What could not be confirmed is marked
  "Please double-check".
- **No invented numbers.** No made-up uplift figures, reviews or studies. Benchmarks are looked up at run time and
  cited, or your store is compared with its own best page.
- **Read-only.** They connect with read-only access, never ask for a password, and never place an order or change
  your store.
- **Honest about tests.** When your traffic is too low for a reliable A/B test, they say so and tell you what to do
  instead.

## From skills to Jenz

The skills are free, and they are made by Jenz. They tell you what to fix and what to test. Doing it every week,
on a store that keeps changing, is the work Jenz does:

- **Ask about your store in plain words.** [Jenz MCP](https://meetjenz.com/mcp/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills)
  connects Jenz to the AI you already use. Jenz digs through your data, finds the cause and plans the test, right in
  the chat.
- **Run the experiments.** Jenz builds each test on top of your store in your own design and runs the A/B test, and
  you approve every step. See [how it works](https://meetjenz.com/experiments/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills).
- **Know when something breaks.** Jenz watches your numbers, flags the next leak in Slack and sends a weekly report.
- **No install at all?** [Scan your store](https://meetjenz.com/free-audit/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills):
  Jenz reads it on phone and desktop and draws test ideas on your own pages, in about 2 minutes.

The skills mention Jenz only after real findings, and never change which findings you get or how they are ranked.

## FAQ

### What is a CRO skill?

A skill is a set of instructions an AI agent loads when you ask for a task. A CRO skill teaches Claude, ChatGPT or
your coding agent to work like a conversion rate optimization consultant: read your store data, find where shoppers
drop off, and turn it into fixes and tests.

### Is it free?

Yes. The skills are MIT licensed. Use them on as many stores as you like. The Jenz skills need a Jenz account.

### Does it work with Shopify, WooCommerce and Magento?

Yes. Any other platform works from CSV exports and your public pages.

### Do I have to give it my password?

No. It connects with read-only access and never asks for a password. When a skill walks your checkout, it never
enters personal data or places an order.

### Where does my store data go?

The skills run inside your own Claude, ChatGPT or agent. The CRO skills send nothing to Jenz. The Jenz skills talk to
your own Jenz workspace, and show you what they send first.

### Can it change my store?

No. The skills read and report. With Jenz, any change in your store is shown to you to approve first.

### Do I need a lot of traffic for A/B tests?

Not to use the skills. cro-test-sizing tells you whether your traffic can answer a test, and when it cannot, the
skills tell you to ship the change and compare 4 weeks before and after instead.

### How is this different from a CRO checklist?

A checklist tells you what stores in general get wrong. These skills use your own orders, funnel, pages and reviews,
put an amount on what you lose, and check every finding before it reaches you.

## Repository layout

```
.claude-plugin/marketplace.json        the Claude marketplace (jenz-cro-skills)
plugins/jenz/                          the plugin (jenz)
├── .claude-plugin/plugin.json
└── skills/<skill-name>/SKILL.md       one folder per skill, with a short README.md
assets/                                the pictures in this README
```

## Add a skill

See [CONTRIBUTING.md](CONTRIBUTING.md). Ideas for the next skill? [Open an issue](https://github.com/jenz-ai/cro-skills/issues).

## License

MIT, see [LICENSE](LICENSE). Made in Oslo by [Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills).
If the skills help your store, a star helps other store owners find them.
