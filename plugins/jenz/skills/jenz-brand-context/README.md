<p align="center"><img src="../../../../assets/banners/jenz-brand-context.png" alt="Brand guidelines for AI: a sourced brand and product facts pack for Jenz, reviewed before it is sent" width="100%"></p>

# Brand guidelines for AI: teach Jenz your brand and product facts

`jenz-brand-context` · one of the [Jenz CRO skills](../../../../README.md) · MIT

This skill turns your store's site into brand guidelines for AI, so Jenz knows your store the way your team does. It
reads your pages, asks you only what it can't find, and shows you everything before anything is sent. It's for store
owners, ecommerce managers and agencies who don't want to write a brand book from scratch.

Nothing goes to Jenz without your yes. It works best with Jenz MCP connected, and without it you still get the review
pack to send later.

## Install

```bash
npx skills add jenz-ai/cro-skills --skill jenz-brand-context
```

In the Claude app or ChatGPT, see [Install](../../../../README.md#install).

## What it does

1. Asks one question: what should Jenz learn? Everything, brand and tone only, products and terms only, or recurring
   tasks only. It asks for your store URL in the same message if it doesn't have it.
2. Reads the site: the home page, the about page, your best seller's product page, the shipping, returns and FAQ
   pages, and the footer and terms. Every fact it notes gets the page URL as its source.
3. Fills the gaps with you, in one message of at most five short questions. Say "skip" and it carries on.
4. Shows the review pack, word for word, split into drafts and single lines, with a "Please double-check" list.
5. Sends it to Jenz after your clear yes to that exact pack. A yes to an earlier version doesn't count after changes.

## What goes in the pack

- What you sell and to whom: product types, price range in your currency and your main customer.
- Your promises (guarantees, delivery promises, quality or origin claims), copied exactly as written.
- Your tone: formal or casual, "you" or "we", sentence length, humour, emoji, with two or three short quotes from the
  site.
- Words to use, with product names spelled your way and the terms your store repeats.
- Words to avoid, but only what you tell it or what the site clearly never says. It doesn't guess rules.
- Shipping and returns, with every number and its page.
- Recurring tasks you want Jenz to do, and playbooks if you describe one.

## Brand voice for AI that stays true to your site

Every fact has a source, either a page URL or "from you". No source, no fact. Promises, numbers and claims are copied
word for word, never rounded or improved. If two pages disagree, say a 14-day return window on one page and 30 days on
another, the skill doesn't pick one. It puts the conflict under "Please double-check" and sends nothing on it until
you decide.

Quotes from the site stay in the site's language.

## What you get

The review pack, under 4 minutes to read, in two groups.

Drafts for Jenz are sent with `propose_jenz_context`: product terms, team instructions, playbooks and recurring task
prompts. Jenz doesn't use them until someone on your team reviews and activates them in the Jenz console.

Single lines are sent with `save_to_jenz`. These are short facts that stand alone, saved for you or for the team. They
are live at once, and you can undo any of them with `remove_from_jenz`.

After sending, you get a short confirmation: what went as drafts, what was saved and for whom, and anything still open
with the next step.

## What it needs

A store URL and a browser or page-reading tool. Without a browser tool, it asks you to paste in the about page,
shipping and returns, and one product page, and lists what it couldn't read. To send the pack, you need a Jenz account
with Jenz MCP connected. It also calls `jenz_whoami` to show which workspace the pack goes to.

It's read-only on your site. It never logs in, enters personal data, adds to cart or changes anything, and never asks
for passwords or keys. It never sends customers' personal data (names, emails, phone numbers, addresses, order numbers
or reviewer names), private discount codes, or anything you mark as internal.

## How to run it

- *"Teach Jenz our brand and products."*
- *"Add our tone of voice and product terms to Jenz."*
- *"Give Jenz context on our shipping and returns."*

## Questions about brand guidelines for AI

### Do I need a brand book first?

No. The skill builds the pack from your own site and a few short answers from you.

### How do I keep the AI from making up product facts?

Every fact in the pack carries its source, and promises and numbers are copied word for word. Anything that conflicts
or is a guess goes under "Please double-check" and stays out until you decide.

### Can I undo something I sent?

Single lines can be undone. The skill keeps a list in the chat of every line it saved, and saying "remove [line]" undoes
it. Drafts aren't used until someone on your team activates them in the Jenz console.

### Can Jenz run recurring tasks from this?

The skill can send recurring task prompts as drafts, one per task you ask for, each with what to do, how often and what
a good result looks like. A Monday summary of last week is one example.

## Related skills

- [`jenz-setup`](../jenz-setup/): connect Jenz MCP to Claude, ChatGPT or Cursor first.
- [`jenz-ask`](../jenz-ask/): ask Jenz your first question once the drafts are active.
- [`cro-product-page-copy`](../cro-product-page-copy/): rewrite a product page from your store's own facts and your
  customers' words.

## About Jenz

[Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills&utm_content=jenz-brand-context)
is the AI teammate for online stores. It reads your store's data, plans tests and runs them with your approval. This
skill gives it your brand and product facts to work from.

The skill itself is [SKILL.md](SKILL.md). MIT licensed, see [LICENSE](../../../../LICENSE).
