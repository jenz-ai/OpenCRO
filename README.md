<p align="center">
  <a href="https://meetjenz.com/audit/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills">
    <img src="assets/opencro-banner-v3.png" alt="OpenCRO: free, open-source CRO skills for ecommerce stores, for Claude, ChatGPT, Claude Code, Cursor and Codex" width="100%">
  </a>
</p>

<p align="center">
  <a href="#skills"><img src="https://img.shields.io/badge/skills-14-2A53A5" alt="14 skills"></a>
  <a href="https://github.com/jenz-ai/OpenCRO/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-2A53A5" alt="MIT license"></a>
  <a href="#install"><img src="https://img.shields.io/badge/install-npx%20skills%20add%20jenz--ai%2Fcro--skills-0F1115" alt="Install with npx skills add jenz-ai/OpenCRO"></a>
  <a href="#works-with"><img src="https://img.shields.io/badge/works%20with-Claude%20%C2%B7%20ChatGPT%20%C2%B7%20Claude%20Code%20%C2%B7%20Cursor%20%C2%B7%20Codex-2A53A5" alt="Works with Claude, ChatGPT, Claude Code, Cursor and Codex"></a>
</p>

# OpenCRO: turn your AI into a CRO expert

### The open-source CRO toolkit for ecommerce stores

OpenCRO is a free, open-source set of skills for Shopify and ecommerce conversion rate optimization (CRO). Add them to
Claude, ChatGPT, Claude Code, Cursor or Codex, and your agent can work through a Shopify, WooCommerce or Magento store
the way a good CRO consultant would: from your orders, your pages and what your customers actually write to you.

```bash
npx skills add jenz-ai/OpenCRO
```

Most CRO advice is a checklist written for someone else's store. Add trust badges, shorten the checkout, put a timer
on the product page. Some of it works. A lot of it doesn't, and you can't tell which without your own numbers.

So these skills start from the numbers. They find the step where your store loses the most buyers, put a $ figure on
it, and check each finding twice before you see it. If your traffic is too small for an A/B test, they tell you, and
you don't sit on a test that will never finish.

We built them at [Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills) for our own work with stores, and we're giving them away under
the MIT license. Fork them, change them, run them on client stores.

[Quick start](#quick-start) · [The CRO loop](#the-cro-loop) · [What you get](#what-you-get) · [Skills](#skills) ·
[Starter prompts](#starter-prompts) · [Install](#install) · [Works with](#works-with) ·
[The rules](#the-rules-every-skill-follows) · [FAQ](#faq) · [Contributing](#contributing)

## Quick start

1. Install them: `npx skills add jenz-ai/OpenCRO`. Using the Claude app or ChatGPT? See [Install](#install).
2. Give your agent read access to your store data. Shopify, WooCommerce, Magento, Google Analytics 4 or a few CSV
   exports all work.
3. Ask: *"Run the Jenz CRO audit on my store."*

You get your biggest leak in one sentence, what it costs you each month and the fixes in the order to do them.

### Who it's for

If you run a store and want a straight answer to "why aren't people buying?", start with `jenz-cro-audit`. If you
own growth for a store, the test skills give you a ranked plan with the math behind every test. If you're an agency,
you get the same careful method on every client store. And if you build stores, your coding agent can run
`cro-page-audit` on a page before it goes live.

## The CRO loop

An audit tells you what's wrong today. Your store changes every week, so the work is a loop: find the leak, plan a
test, check that your traffic can answer it, run it, read the result. Then go find the next one.

The skills cover every step you can do from a chat. Running the test on a live store takes something that can
change the store and watch the numbers for weeks. That part is what [Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills) does.

<p align="center">
  <img src="assets/cro-loop-v2.png" alt="The CRO loop: find where the store loses sales, plan tests, size them, test with Jenz, learn from the result, then again" width="100%">
</p>

| Step | What happens | Skills |
|---|---|---|
| Find | Where your store loses sales, and why | jenz-cro-audit, cro-page-audit, cro-customer-voice, cro-competitor-teardown, cro-offer-check, ai-search-visibility |
| Plan | The tests worth running, in order, and new copy to test | cro-test-plan, cro-product-page-copy |
| Size | Whether your traffic can give a clear answer, and how many weeks that takes | cro-test-sizing |
| Test | The test set up and run on your store: by yourself with Shopify Rollouts or a testing app, or by Jenz with your approval | ab-test-on-shopify, Jenz |
| Learn | Ship it, run it longer or stop it | cro-test-readout |

## What you get

This is what the audit hands back, shown for a made-up coffee store:

<p align="center">
  <img src="assets/report-example-v2.png" alt="Example CRO audit report for a made-up store: the biggest leak and what fixing it is worth, the funnel next to healthy stores, and 5 fixes in order, with fix 1 shown on a phone" width="100%">
</p>

The top line is the biggest leak, said plainly. Under it you get what fixing it is worth in $, worked out from your
own orders, with the calculation in the report so you can check it. Then your funnel next to healthy ranges, so you
can see which step is the problem and which ones you can leave alone. Then five fixes, each with the steps, the time
it takes and the impact you can expect. Every finding points back to where it came from: a page, a number or
something a customer wrote.

## Skills

14 skills. Eleven of them work on any store with no account. The other three connect your chat to Jenz, so you can ask
about live data and keep the loop running. Install all of them, or one with `--skill <name>`. Each skill folder has
a short README.

### CRO skills: any store, no account

A Shopify store audit, product page and checkout optimization, customer feedback analysis, competitor analysis, your
free shipping threshold and average order value, generative engine optimization, product description writing, and
the A/B testing work from plan to sample size to statistical significance.

<table>
<tr>
<td width="50%" valign="top">
<a href="plugins/opencro/skills/jenz-cro-audit"><img src="assets/cards/jenz-cro-audit.png" alt="jenz-cro-audit: The full CRO audit from your own store data: your biggest leak and what fixing it is worth, your funnel next to benchmarks, and 5 fixes in the order to do them."></a>
<p><a href="plugins/opencro/skills/jenz-cro-audit"><b>jenz-cro-audit</b></a><br>The full CRO audit from your own store data: your biggest leak and what fixing it is worth, your funnel next to benchmarks, and 5 fixes in the order to do them.</p>
</td>
<td width="50%" valign="top">
<a href="plugins/opencro/skills/cro-page-audit"><img src="assets/cards/cro-page-audit.png" alt="cro-page-audit: One page on phone and desktop, checked against the questions a shopper has right there: product page, collection, landing page, cart or checkout."></a>
<p><a href="plugins/opencro/skills/cro-page-audit"><b>cro-page-audit</b></a><br>One page on phone and desktop, checked against the questions a shopper has right there: product page, collection, landing page, cart or checkout.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="plugins/opencro/skills/cro-customer-voice"><img src="assets/cards/cro-customer-voice.png" alt="cro-customer-voice: Reviews, support tickets and surveys turned into counted reasons to buy and counted worries, with real quotes, and what your site does not yet answer."></a>
<p><a href="plugins/opencro/skills/cro-customer-voice"><b>cro-customer-voice</b></a><br>Reviews, support tickets and surveys turned into counted reasons to buy and counted worries, with real quotes, and what your site does not yet answer.</p>
</td>
<td width="50%" valign="top">
<a href="plugins/opencro/skills/cro-competitor-teardown"><img src="assets/cards/cro-competitor-teardown.png" alt="cro-competitor-teardown: One page type next to 3 to 5 competitors, and the gaps turned into tests for your store."></a>
<p><a href="plugins/opencro/skills/cro-competitor-teardown"><b>cro-competitor-teardown</b></a><br>One page type next to 3 to 5 competitors, and the gaps turned into tests for your store.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="plugins/opencro/skills/cro-offer-check"><img src="assets/cards/cro-offer-check.png" alt="cro-offer-check: Free shipping threshold, bundles, quantity breaks, subscriptions and returns, checked against your real order values."></a>
<p><a href="plugins/opencro/skills/cro-offer-check"><b>cro-offer-check</b></a><br>Free shipping threshold, bundles, quantity breaks, subscriptions and returns, checked against your real order values.</p>
</td>
<td width="50%" valign="top">
<a href="plugins/opencro/skills/ai-search-visibility"><img src="assets/cards/ai-search-visibility.png" alt="ai-search-visibility: What ChatGPT, Google AI Overviews, Perplexity and Gemini can read about your store, next to what shoppers see."></a>
<p><a href="plugins/opencro/skills/ai-search-visibility"><b>ai-search-visibility</b></a><br>What ChatGPT, Google AI Overviews, Perplexity and Gemini can read about your store, next to what shoppers see.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="plugins/opencro/skills/cro-product-page-copy"><img src="assets/cards/cro-product-page-copy.png" alt="cro-product-page-copy: Product page copy rewritten from your own facts and your customers' words, every claim true, with a before and after."></a>
<p><a href="plugins/opencro/skills/cro-product-page-copy"><b>cro-product-page-copy</b></a><br>Product page copy rewritten from your own facts and your customers' words, every claim true, with a before and after.</p>
</td>
<td width="50%" valign="top">
<a href="plugins/opencro/skills/cro-test-plan"><img src="assets/cards/cro-test-plan.png" alt="cro-test-plan: Findings turned into a ranked A/B test plan: hypothesis, metric, guardrails and timing for each test."></a>
<p><a href="plugins/opencro/skills/cro-test-plan"><b>cro-test-plan</b></a><br>Findings turned into a ranked A/B test plan: hypothesis, metric, guardrails and timing for each test.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="plugins/opencro/skills/cro-test-sizing"><img src="assets/cards/cro-test-sizing.png" alt="cro-test-sizing: Whether your traffic can answer a test: the sample size, the smallest change it can detect and how many weeks it needs."></a>
<p><a href="plugins/opencro/skills/cro-test-sizing"><b>cro-test-sizing</b></a><br>Whether your traffic can answer a test: the sample size, the smallest change it can detect and how many weeks it needs.</p>
</td>
<td width="50%" valign="top">
<a href="plugins/opencro/skills/cro-test-readout"><img src="assets/cards/cro-test-readout.png" alt="cro-test-readout: A finished test read properly: the split checked, the result with its range, the guardrails, and ship it, run it longer or stop it."></a>
<p><a href="plugins/opencro/skills/cro-test-readout"><b>cro-test-readout</b></a><br>A finished test read properly: the split checked, the result with its range, the guardrails, and ship it, run it longer or stop it.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="plugins/opencro/skills/ab-test-on-shopify"><img src="assets/cards/ab-test-on-shopify.png" alt="ab-test-on-shopify: Shopify A/B testing start to finish: check the traffic, write the test, pick how to run it and read the result."></a>
<p><a href="plugins/opencro/skills/ab-test-on-shopify"><b>ab-test-on-shopify</b></a><br>Shopify A/B testing start to finish: check your traffic can answer it, write the test, pick how to run it (Shopify Rollouts, a testing app or Jenz) and read the result.</p>
</td>
<td width="50%" valign="top" align="center">
<p><br><br><b>Want the test run for you?</b><br>Jenz is an agentic CRO platform for ecommerce. It builds the test on your store, runs it and calls the winner, and you approve every step.<br><br><a href="https://jenz.ai/experiments/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills&utm_content=grid"><b>See how it works</b></a></p>
</td>
</tr>
</table>

### Jenz skills: for Jenz MCP

<table>
<tr>
<td width="50%" valign="top">
<a href="plugins/opencro/skills/jenz-setup"><img src="assets/cards/jenz-setup.png" alt="jenz-setup: Connects Jenz MCP to Claude, ChatGPT or Cursor, checks it works, and asks Jenz the first three questions about your store."></a>
<p><a href="plugins/opencro/skills/jenz-setup"><b>jenz-setup</b></a><br>Connects Jenz MCP to Claude, ChatGPT or Cursor, checks it works, and asks Jenz the first three questions about your store.</p>
</td>
<td width="50%" valign="top">
<a href="plugins/opencro/skills/jenz-ask"><img src="assets/cards/jenz-ask.png" alt="jenz-ask: Ask Jenz about your store's data from your own chat, follow up, and run a weekly check-in."></a>
<p><a href="plugins/opencro/skills/jenz-ask"><b>jenz-ask</b></a><br>Ask Jenz about your store's data from your own chat, follow up, and run a weekly check-in.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="plugins/opencro/skills/jenz-brand-context"><img src="assets/cards/jenz-brand-context.png" alt="jenz-brand-context: Gathers your brand and product facts and sends them to Jenz as drafts, for you to review before Jenz uses them."></a>
<p><a href="plugins/opencro/skills/jenz-brand-context"><b>jenz-brand-context</b></a><br>Gathers your brand and product facts and sends them to Jenz as drafts, for you to review before Jenz uses them.</p>
</td>
<td width="50%" valign="top" align="center">
<p><br><br><b>Next skill?</b><br>Tell us what you want your agent to do for your store.<br><br><a href="https://github.com/jenz-ai/OpenCRO/issues"><b>Open an issue</b></a></p>
</td>
</tr>
</table>

## Starter prompts

You don't need to remember skill names. Ask the way you'd ask a colleague, and the agent loads the skill that fits.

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
| *How do I run an A/B test on Shopify?* | ab-test-on-shopify |
| *Do we have enough traffic to test our cart page?* | cro-test-sizing |
| *Our test ended. Should we ship it?* | cro-test-readout |
| *Connect Jenz and tell me where we lost buyers this month.* | jenz-setup, jenz-ask |

## Install

Pick whatever matches where you already work. One command covers every coding agent on your machine. The Claude app
adds the whole marketplace from its Plugins page. ChatGPT takes a skill as a file upload. And if you just want to try one,
paste it into any chat.

<p align="center"><img src="assets/install-v3.png" alt="Install: one npx command in the terminal, Add marketplace in the Claude app, Upload in ChatGPT, or paste a skill into any chat" width="100%"></p>

### One command (Claude Code, Codex, Cursor and other agents)

```bash
npx skills add jenz-ai/OpenCRO
```

It finds the skills and asks which agents to add them to. One skill only:

```bash
npx skills add jenz-ai/OpenCRO --skill cro-page-audit
```

### Claude app (claude.ai and desktop)

1. Turn on code execution: **Settings > Capabilities > Code execution and file creation**.
2. Go to **Plugins**, click **Add**, then **Add marketplace**, and add `jenz-ai/OpenCRO`.

Or upload one skill: download it from [meetjenz.com/audit](https://meetjenz.com/audit/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills),
then **Plugins > Add > Upload plugin**. The page has a step-by-step guide with pictures.

### Claude Code

```
/plugin marketplace add jenz-ai/OpenCRO
/plugin install opencro@opencro
```

The skills then show up as `opencro:<skill-name>`.

### ChatGPT (Business, Enterprise, Edu)

Zip a skill's folder (or download the audit from [meetjenz.com/audit](https://meetjenz.com/audit/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills)),
then **Plugins > Skills > Add > Upload from your computer**.

### No install

Open a skill's `SKILL.md`, copy the text into a new chat in Claude or ChatGPT and press send. It works on any plan.

## Works with

The skills run inside the AI you already pay for and read from the store tools you already have. There's no server
to run and no new dashboard to log into.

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

## The rules every skill follows

We wrote them to work the way we'd want a consultant to work on our own store.

- Every finding comes from your data, your pages or your customers' own words, with the evidence right next to it.
- Anything called missing or broken needs two sources. When a skill can't confirm something, it says "Please
  double-check" instead of guessing.
- No invented numbers. No made-up uplift percentages, no fake reviews, no studies nobody can find. Benchmarks are
  looked up when the skill runs and cited, or your store is compared with its own best page.
- Read-only. No passwords, no orders placed, no changes to your store.
- If your traffic can't support an A/B test, the skill says so and tells you what to do instead.

## Where Jenz comes in

The skills are free and they stay free. They tell you what to fix and what to test. [Jenz](https://jenz.ai/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills)
is what we sell: an agentic CRO platform for ecommerce that does that work every week, on a store that keeps changing.
When a skill suggests an A/B test, it tells you how to run it yourself first, and then that Jenz can run it for you.

With [Jenz MCP](https://meetjenz.com/mcp/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills) you ask about your store in plain words from the chat you already use,
and Jenz digs through the data, finds the cause and plans the test. Jenz then builds the test on your store in your
own design and runs it, and you approve every step ([how it works](https://meetjenz.com/experiments/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills)). It also
watches your numbers, posts the next leak in Slack and sends a weekly report.

Don't want to install anything? [Scan your store](https://meetjenz.com/free-audit/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills). Jenz reads it on phone and
desktop and draws test ideas on your own pages in about 2 minutes.

The skills only bring up Jenz after real findings. That never changes which findings you get or how they're ranked.

## FAQ

### What is a CRO skill?

A skill is a set of instructions your AI agent loads when you ask for a certain task. A CRO skill teaches Claude,
ChatGPT or your coding agent to work like a conversion rate optimization consultant: read your store data, find where
shoppers drop off and turn that into fixes and tests.

### Is it free?

Yes, MIT licensed. Use the skills on as many stores as you like, your own or your clients'. Only the three Jenz
skills need a Jenz account.

### Does it work with Shopify, WooCommerce and Magento?

Yes. Any other platform works from CSV exports and your public pages.

### Do I have to give it my password?

No. It connects with read-only access and never asks for a password. When a skill walks through your checkout, it
never enters personal data and never places an order.

### Where does my store data go?

The skills run inside your own Claude, ChatGPT or agent. The CRO skills send nothing to Jenz. The Jenz skills talk to
your own Jenz workspace and show you what they send first.

### Can it change my store?

No. The skills read and report. With Jenz, every change to your store is shown to you to approve first.

### Do I need a lot of traffic for A/B tests?

Not to use the skills. `cro-test-sizing` tells you whether your traffic can answer a test. When it can't, the skills
tell you to ship the change and compare 4 weeks before and after instead.

### How is this different from a CRO checklist?

A checklist lists what stores in general get wrong. These skills look at your orders, your funnel, your pages and
your reviews, put a $ figure on what you lose, and check every finding before it reaches you.

## Contributing

Found a check that's wrong? Want a skill for subscriptions, B2B or the platform your store runs on? Open an
[issue](https://github.com/jenz-ai/OpenCRO/issues) or send a pull request. [CONTRIBUTING.md](CONTRIBUTING.md) has
the skill template and the rules above that every new skill has to follow.

## Repository layout

```
.claude-plugin/marketplace.json        the Claude marketplace (opencro)
plugins/opencro/                          the plugin (opencro)
├── .claude-plugin/plugin.json
└── skills/<skill-name>/SKILL.md       one folder per skill, with a short README.md
assets/                                the pictures in this README
```

## License

MIT, see [LICENSE](LICENSE). Made in Oslo by [Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills).

If a skill helped your store, star the repo. It's the main way other store owners find it.
