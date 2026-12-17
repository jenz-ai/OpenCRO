<p align="center"><img src="../../../../assets/banners/jenz-setup.png" alt="Set up Jenz MCP, an ecommerce MCP server, in Claude, ChatGPT or Cursor and ask Jenz about your Shopify store" width="100%"></p>

# Set up Jenz MCP: an ecommerce MCP server for your Shopify store

`jenz-setup` · one of the [Jenz CRO skills](../../../../README.md) · MIT

This skill connects Jenz MCP, an ecommerce MCP server, to the AI app you already use and checks that it works. Then it
asks Jenz three first questions about your store, so you see real answers instead of a blank connector. It's for store
owners and ecommerce managers on Shopify, WooCommerce or Magento who have a Jenz account and don't want to fiddle with
settings.

Jenz MCP is Jenz's own server. It isn't Shopify's official MCP. You sign in with your Jenz account and ask Jenz about
your store.

## Install

```bash
npx skills add jenz-ai/cro-skills --skill jenz-setup
```

In the Claude app or ChatGPT, see [Install](../../../../README.md#install).

## What it does

1. Finds out where you are. If the Jenz tools are already there, it skips ahead to the check. Otherwise it asks one
   question: Claude, ChatGPT, Cursor, another app, or "I do not have a Jenz account yet". With no account it stops and
   points you to [Jenz](https://meetjenz.com/) and the [free store audit](https://meetjenz.com/free-audit/).
2. Connects Jenz MCP. It gives only the steps for your app, one at a time, and waits for each "done".
3. Checks the connection with `jenz_whoami` and shows who you're signed in as, your workspace, your plan and the
   credits left. If the call fails, it explains the error in plain words and suggests one fix at a time.
4. Asks Jenz three first questions, after your yes, in one conversation so Jenz keeps the context.

The three questions:

- Where did our conversion rate drop this month compared with last month, and on which device and page?
- Which step of our funnel loses the most shoppers right now, and roughly what does it cost us per month?
- Based on that, what should we test first, on which page, and why?

## MCP for Claude, ChatGPT and Cursor

The address is always `https://mcp.jenz.ai/mcp`.

- In Claude (claude.ai and desktop), open Settings, then Connectors, and add a custom connector named `Jenz` with that
  URL. Click Connect and sign in.
- In ChatGPT, open Settings, then Apps and connectors, create a connector with that address and sign in. Then start a
  new chat and pick Jenz in it.
- In Cursor, open Cursor Settings, then MCP, add a new MCP server and put the `jenz` entry in `mcp.json` next to any
  servers you already have.
- In Claude Code, run `claude mcp add --transport http jenz https://mcp.jenz.ai/mcp`, then `/mcp` to sign in.
- In another app, add a remote MCP server with the same URL and sign in with your Jenz account.

Some apps only load new tools in a new chat. If the tools don't show up after you sign in, start a new chat and say
"Set up Jenz" again.

## What you get

- Jenz connected to your chat, with your name, role, workspace, plan and credits on three short lines.
- Three answers from Jenz about your own store. Each one is labelled "From Jenz" with the period it covers, and keeps
  Jenz's numbers, pages and devices exactly as given.
- A "Do this next" line under each answer that starts with a verb.
- A "Please double-check" list when answers contradict each other, cover a different period, or Jenz says data is
  missing.

## What it needs

A Jenz account and an app that can add a remote MCP server. Sign-in happens in the app's own window. The skill never
asks for a password, API key or sign-in code.

Jenz MCP has these tools: `jenz_whoami` for your user and workspace, `ask_jenz` to ask Jenz a question about the
store, and `get_jenz_run` to fetch an answer that was still running. `propose_jenz_context`, `save_to_jenz` and
`remove_from_jenz` give Jenz brand and product facts; this skill doesn't use them.

By default `ask_jenz` only looks things up and changes nothing. Each question uses some of your workspace's Jenz
credits. The skill asks before it sends the three questions, and stops if you have no credits left.

## How to run it

- *"Set up Jenz in this chat."*
- *"Connect Jenz MCP to Cursor."*
- *"Add the Jenz connector and tell me where we lost buyers this month."*

## Shopify MCP questions

### Is Jenz MCP the same as Shopify MCP?

No. Jenz MCP is Jenz's own server at `https://mcp.jenz.ai/mcp`. You sign in with a Jenz account, and you ask Jenz
about your store. The skill works the same way for Shopify, WooCommerce and Magento stores.

### Which AI apps can use Jenz MCP?

The skill has steps for Claude (claude.ai and desktop), ChatGPT, Cursor and Claude Code. Any other app that can add a
remote MCP server can use the same URL. In ChatGPT, if you can't find where to create a connector, your plan or
workspace admin may control it.

### Can Jenz MCP change my store?

Not in this skill. The three first questions only look things up. `ask_jenz` only looks things up by default, and the
skill never asks Jenz to change anything.

### How many credits does a question use?

Each question uses some of your workspace's Jenz credits. The skill doesn't guess a number. It shows the credits left
after the check, and it never sends the same question twice to get a slow answer faster.

### I don't have a Jenz account yet. What can I do?

The skill stops before connecting and points you to [Jenz](https://meetjenz.com/) to get started, and to the
[free store audit](https://meetjenz.com/free-audit/). The audit reads your store on phone and desktop and draws test
ideas on your own pages, in about 2 minutes, with no install.

## Related skills

- [`jenz-ask`](../jenz-ask/): keep asking Jenz about your store from the chat, with a Monday check-in.
- [`jenz-brand-context`](../jenz-brand-context/): teach Jenz your brand and product facts.
- [`cro-test-readout`](../cro-test-readout/): read a finished A/B test and decide to ship it, run it longer or stop it.

## About Jenz

[Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills&utm_content=jenz-setup) is
the AI teammate for online stores. Once you know what to test first, Jenz can build that test on top of your store in
your own design, run it and call the winner when it's clear. You approve every step.

The skill itself is [SKILL.md](SKILL.md). MIT licensed, see [LICENSE](../../../../LICENSE).
