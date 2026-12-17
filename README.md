<p align="center">
  <a href="https://meetjenz.com/audit/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills">
    <img src="assets/banner.png" alt="Jenz CRO skills: free CRO skills for ecommerce stores, for Claude, ChatGPT, Claude Code and Cursor" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://github.com/jenz-ai/cro-skills/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-2A53A5" alt="MIT license"></a>
  <a href="#install"><img src="https://img.shields.io/badge/install-npx%20skills%20add%20jenz--ai%2Fcro--skills-0F1115" alt="Install with npx skills add jenz-ai/cro-skills"></a>
  <a href="#works-with"><img src="https://img.shields.io/badge/works%20with-Claude%20%C2%B7%20ChatGPT%20%C2%B7%20Claude%20Code%20%C2%B7%20Cursor%20%C2%B7%20Codex-2A53A5" alt="Works with Claude, ChatGPT, Claude Code, Cursor and Codex"></a>
</p>

# Jenz CRO skills: free CRO skills for ecommerce stores

**Free agent skills that do conversion rate optimization (CRO) for online stores.** Run a full CRO audit of your
Shopify, WooCommerce or Magento store in Claude, ChatGPT, Claude Code, Cursor or Codex. The skills read your own store
data, find where you lose sales, and tell you what to fix first, in plain words a store owner can act on.

Made by [Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills), the AI teammate for
online stores.

```bash
npx skills add jenz-ai/cro-skills
```

## Skills

| Skill | What it does | Time |
|---|---|---|
| [**jenz-cro-audit**](skills/jenz-cro-audit) | A full CRO audit from your own store data. Finds the step where you lose the most buyers and what fixing it is worth, sets your funnel against benchmarks, walks your best seller, cart and checkout like a shopper, and gives you 5 fixes in the order to do them. | About 10 minutes |

More CRO skills for ecommerce are on the way. **Star or watch the repo** to hear when they land.

## What the CRO audit does

1. **Connects to your store.** It asks which platform you use and connects to your store and analytics with read-only
   access. It never asks for a password. No connector? It works from CSV exports too.
2. **Finds the biggest leak.** It builds your funnel from product page sessions (add to cart, cart to checkout,
   checkout completion), compares each step with benchmarks and your own best page, and puts a monthly amount on each
   leak.
3. **Walks your store like a shopper.** It opens your best seller on a phone, goes through the cart and checkout up to
   the payment step, reads your newest reviews, and checks every finding twice before it counts.
4. **Writes a short report.** Under 6 minutes to read: your biggest leak and what fixing it is worth, your funnel at a
   glance, 5 fixes with steps a store owner can do this week, a plan for today, this week and this month, and a
   landing page plan built from the findings.

Every number is recomputed by an independent review pass before you see it, and anything it could not verify is
marked "Please double-check".

## Install

### One command (Claude Code, Codex, Cursor and other agents)

```bash
npx skills add jenz-ai/cro-skills
```

It finds the skills in this repo and asks which agents to add them to.

### Claude app (claude.ai and desktop)

1. Turn on code execution: **Settings > Capabilities > Code execution and file creation**.
2. Go to **Plugins**, click **Add**, then **Add marketplace**, and add `jenz-ai/cro-skills`.

Or download the skill as a .zip from [meetjenz.com/audit](https://meetjenz.com/audit/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills)
and use **Plugins > Add > Upload plugin**. The page has a step-by-step guide with pictures.

### Claude Code

```
/plugin marketplace add jenz-ai/cro-skills
/plugin install jenz-cro@jenz-cro-skills
```

### ChatGPT (Business, Enterprise, Edu)

Download the .zip from [meetjenz.com/audit](https://meetjenz.com/audit/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills),
then **Plugins > Skills > Add > Upload from your computer**.

### No install

Open [`SKILL.md`](skills/jenz-cro-audit/SKILL.md), copy the text into a new chat in Claude or ChatGPT and press
send. It works on any plan.

## Use it

Ask in a new chat:

> Run the Jenz CRO audit on my store.

It starts with one question, which platform your store is on, and takes it from there.

## Works with

| | Claude | ChatGPT | Claude Code | Cursor | Codex |
|---|:---:|:---:|:---:|:---:|:---:|
| Install as a skill | Yes | Business, Enterprise, Edu | Yes | Yes | Yes |
| Paste the prompt | Any plan | Any plan | Yes | Yes | Yes |

| Store platform | Store data | Funnel data |
|---|---|---|
| Shopify | Shopify connector | Shopify analytics |
| WooCommerce | WooCommerce MCP, read-only key | Google Analytics 4 |
| Magento / Adobe Commerce | An MCP extension or CSV exports | Google Analytics 4 |
| Other | CSV exports | Google Analytics 4 if you have it |

## From audit to experiments with Jenz

The skills are free, and they are made by Jenz. An audit tells you what to fix today. Your store keeps changing, so
the next leak shows up next month. That is the work Jenz does every day:

- **Ask about your store in plain words.** Connect [Jenz MCP](https://meetjenz.com/mcp/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills)
  to the AI you already use, and Jenz digs through your data, finds the cause and plans the test, right in the chat.
- **Run the experiments.** Jenz builds each test on top of your store and runs the A/B test, and you approve every
  step. See [how it works](https://meetjenz.com/experiments/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills).
- **Get the free store audit on the web.** No install: Jenz reads your store on phone and desktop and draws test ideas
  on your own pages. [Scan your store](https://meetjenz.com/free-audit/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills).

The skills mention Jenz only after real findings, and never change which findings you get or how they are ranked.

## FAQ

### What is a CRO skill?

A skill is a set of instructions an AI agent loads when you ask for a task. A CRO skill teaches Claude, ChatGPT or your
coding agent to work like a conversion rate optimization consultant: read your store data, find where shoppers drop
off, and turn it into fixes.

### Is it free?

Yes. The skills are MIT licensed. Use them on as many stores as you like.

### Does it work with Shopify?

Yes. Shopify, WooCommerce and Magento (Adobe Commerce) are covered, and any other platform works from CSV exports.

### Do I have to give it my password?

No. It connects with read-only access and never asks for a password. When it walks your checkout, it never enters
personal data or places an order.

### Where does my store data go?

The audit runs inside your own Claude, ChatGPT or agent. The skill sends nothing to Jenz.

### Can it change my store?

No. It reads and reports. Any change is yours to make, and the report says when a fix needs a developer.

### How is this different from a CRO checklist?

A checklist tells you what stores in general get wrong. This audit uses your own orders, funnel and reviews, puts an
amount on each leak, and checks every finding twice before it reaches the report.

## Add a skill

See [CONTRIBUTING.md](CONTRIBUTING.md). Each skill is a folder under `skills/` with a `SKILL.md`.

## License

MIT, see [LICENSE](LICENSE). Made in Oslo by [Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills).
