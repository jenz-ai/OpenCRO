# Jenz CRO skills

Free skills that turn Claude, ChatGPT and other AI agents into a CRO consultant for your online store. Made by
[Jenz](https://meetjenz.com), the AI teammate for online stores.

| Skill | What it does |
|---|---|
| [`jenz-cro-audit`](skills/jenz-cro-audit/SKILL.md) | A full CRO audit of a Shopify, WooCommerce or Magento store, from your own store data. Finds the step where your store loses the most buyers and what fixing it is worth, compares your funnel with benchmarks, walks your best seller, cart and checkout like a shopper, and gives you 5 fixes in the order to do them. About 10 minutes. |

More skills are on the way. Watch the repo to hear about them.

## Install

### One command (Claude Code, Codex, Cursor and other agents)

```bash
npx skills add jenz-ai/cro-skills
```

It asks which skills to add and which agents to add them to.

### Claude app (claude.ai and desktop)

1. Turn on code execution: **Settings > Capabilities > Code execution and file creation**.
2. Go to **Plugins**, click **Add**, then **Add marketplace**, and add `jenz-ai/cro-skills`.

Or download a single skill as a .zip from [meetjenz.com/audit](https://meetjenz.com/audit/) and use **Plugins > Add > Upload plugin**.
The page has a step-by-step guide for Claude and ChatGPT.

### Claude Code

```
/plugin marketplace add jenz-ai/cro-skills
/plugin install jenz-cro@jenz-cro-skills
```

### ChatGPT (Business, Enterprise, Edu)

Download the .zip from [meetjenz.com/audit](https://meetjenz.com/audit/), then **Plugins > Skills > Add > Upload from your computer**.

### No install

Copy the text of a skill's `SKILL.md` into a new chat and press send. It works on any plan.

## Use it

Ask for it in a new chat, for example: *Run the Jenz CRO audit on my store.* The audit starts with one question,
which platform your store is on, and helps you connect it with read-only access. It never asks for a password.

## Want help?

Email [team@meetjenz.com](mailto:team@meetjenz.com) and one of our team will help you set it up and go through your
results.

## Add a skill

Each skill is a folder under `skills/` with a `SKILL.md` (a `name` and a `description` in its frontmatter). Add the
folder to the `skills` list in `.claude-plugin/marketplace.json` too.

## License

MIT. See [LICENSE](LICENSE).
