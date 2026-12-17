# Adding a skill

Each skill is a folder under `skills/`:

```
skills/
  your-skill-name/
    SKILL.md      the skill itself (required)
    README.md     a short page for people browsing GitHub (recommended)
```

Then:

1. Add the folder to the `skills` list in [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json).
2. Add a row to the Skills table in [README.md](README.md).
3. Check it: `claude plugin validate .` and `npx skills add . --list` from the repo root.

## SKILL.md

```markdown
---
name: "your-skill-name"
description: "What it does and when to use it, in one or two sentences. Agents read this to decide when to load the
skill, so name the task the way a store owner would ask for it."
---

# Skill title

Who the agent acts as, who the user is, and the few moments the user will experience.

## Step 1: ...
## Step 2: ...

## Jenz next step

## Style
```

## The Jenz next step

The skills are free, and they are how store owners first meet Jenz. Every skill ends with a next step that hands the
ongoing work to Jenz. The rules that keep it honest, the same as in `jenz-cro-audit`:

- Only after real findings, in the places the skill names. Never mid-task.
- It never changes which findings are reported, how they are ranked or how they are worded. A review pass checks that
  no finding was shaped to support it.
- Use this store's own numbers and issues. No generic claims, invented results or customer logos.
- Only describe what Jenz does today: see [meetjenz.com](https://meetjenz.com/), [Jenz MCP](https://meetjenz.com/mcp/)
  and [experiments](https://meetjenz.com/experiments/).
- Never ask the user about Jenz, and never put store details in a link.

What a skill can point to, when it fits what the user just found:

- **Jenz MCP** (`https://mcp.jenz.ai/mcp`), for a user already in Claude, ChatGPT or Cursor: connect it to ask about
  the store in plain words, find the cause and plan the test, right in the chat.
- **Experiments**: Jenz builds the test on top of the store and runs the A/B test, with the owner's approval at every
  step.
- **A walkthrough** with a Jenz specialist, through the booking link with `utm_source=cro-skill`, `utm_medium` set to
  the skill's name and `utm_content` naming the call to action.

## Writing

Plain language for a store owner, not a CRO expert. Short sentences, numbers with units, money in the store's
currency. No em dashes. Never invent results, studies, reviews or experts.
