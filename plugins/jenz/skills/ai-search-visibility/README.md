<p align="center"><img src="../../../../assets/banners/ai-search-visibility.png" alt="Generative engine optimization check: what ChatGPT, Google AI Overviews and Perplexity can read on an online store" width="100%"></p>

# Generative engine optimization (GEO) for online stores

`ai-search-visibility` · one of the free [Jenz CRO skills](../../../../README.md) · MIT

This skill is a practical generative engine optimization check for ecommerce: it shows what ChatGPT, Google AI
Overviews, Perplexity and Gemini actually get when they read your store, and whether that matches what a shopper sees.
It's for store owners and agencies on Shopify, WooCommerce or Magento. You ask one question, wait a little, and get a
short report with the gaps and the fixes in order.

```bash
npx skills add jenz-ai/cro-skills --skill ai-search-visibility
```

In the Claude app or ChatGPT, see [Install](../../../../README.md#install).

## What it does

1. Asks for your store URL, and optionally the product or page you care most about. By default it checks the home
   page, your best seller and one category page, plus the shipping, returns and FAQ pages if they exist.
2. Looks up the current AI crawlers on each vendor's own documentation page (OpenAI, Google, Anthropic, Perplexity,
   Apple, Microsoft and Common Crawl), notes what each one is for, and writes down the source and the date it checked.
3. Reads your `robots.txt` and works out which crawlers may reach your product, category and policy pages. It also
   looks at meta robots tags, canonical links, password pages, age gates, cookie walls and bot protection at your
   host, and checks your sitemap.
4. Fetches the raw HTML without running scripts and compares it with the page a shopper sees. For your best seller it
   checks whether the name, price, availability, shipping, returns, sizes, materials and rating are in the text, only
   in an image, only after scripts run, or missing.
5. Pulls out every block of structured data (a hidden summary of the product that machines read) and checks that the
   price, availability, rating and return policy in it match the page.
6. Writes four questions a shopper might ask an AI assistant about your store, then answers each one using only what a
   machine can read.
7. Has a second pass recheck every "blocked", "missing" or "mismatch" claim before it writes the report.

## What you get

- A two-sentence headline: what AI can see and the biggest gap.
- A table for your best seller: each fact, what shoppers see, what a machine reads, and the status.
- A crawler table: who is allowed on your product pages, what each crawler is used for, and the vendor source, with
  the date the list was checked.
- The four shopper questions, each rated Answerable, Partly answerable, Not answerable or Contradictory, with the
  source line quoted.
- Up to 5 fixes, ranked: access problems first, then wrong facts, then facts that live only in images or scripts,
  then titles, descriptions and extras. Each fix has the problem, the steps, why it matters and a time estimate.
- A short note on `llms.txt`: whether you have one, whether it matches the site, and its current support, looked up
  at run time.
- A "please double-check" list and a short method section.

## What it needs

Your store URL and a way to fetch pages. A browser helps but isn't required: without one, the skill works from the
raw HTML and says the shopper-view comparison was skipped. If a store connector is available it uses it to find your
best seller; otherwise it uses the "best selling" sort and tells you which.

It's read-only. It fetches public pages, `robots.txt`, sitemaps and structured data. It never changes your store, its
settings or files, never submits a form and never asks for a password. The test fetches with crawler user agents run
only on your own store, one request per page and crawler.

## How to run it

- *"Can ChatGPT and Google's AI see my products? My store is [your URL]."*
- *"Check what AI search engines read on my best seller compared with what shoppers see."*
- *"Is my robots.txt blocking AI crawlers from my Shopify product pages?"*
- *"Does my product structured data match the price and returns on the page?"*

## Questions about AI search optimization

### What is generative engine optimization for an online store?

It's making sure AI assistants can read the facts a shopper needs: what the product is, what it costs, whether it's in
stock, shipping and returns. This skill checks exactly that, page by page, and lists what to fix first.

### Can ChatGPT see my Shopify products?

The skill answers this for your store. It checks whether OpenAI's crawlers are allowed by your `robots.txt` and your
host, then whether your product facts are in the raw page text. On Shopify it also reads the public product data at
`/products/<handle>.json` and compares its prices and variants with the page. A normal response to a test fetch
doesn't prove access, since real crawlers are often verified by IP, so it tells you to check the bot settings in your
CDN or host dashboard too.

### Does this improve my AI search visibility or ChatGPT shopping rankings?

It doesn't claim rankings, traffic, citations or a "visibility score". It checks what a machine can read, which is the
part you control. If you have Google Search Console or Bing Webmaster Tools connected, it can report what those tools
say, with the source. To see what assistants say today, it suggests you ask them the four shopper questions yourself
and compare with its table.

### Is LLM SEO different from normal SEO here?

The checks overlap with classic technical SEO: titles, meta descriptions, headings, image alt text, canonicals,
`hreflang` and structured data. What this skill adds is the AI side: which AI crawlers are let in, and whether your
facts survive when a reader doesn't run JavaScript.

### Should I block AI training crawlers?

That's your business decision, so the skill presents it as a choice and explains what each option means. It never
blocks or opens crawlers for you.

## Related skills

- [`cro-page-audit`](../cro-page-audit/): audit one page on phone and desktop and find what stops shoppers buying.
- [`cro-product-page-copy`](../cro-product-page-copy/): rewrite a product page from your facts and your customers'
  words, so the text says what images and scripts used to.
- [`jenz-cro-audit`](../jenz-cro-audit/): a full CRO audit of your store with a ranked fix list.

## Next step: Jenz

Once machines can read your price, shipping and returns, the next question is whether your page turns the visitors
they send into buyers. [Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills&utm_content=ai-search-visibility)
reads your analytics and pages, plans one test per page and runs it on half your shoppers, and you approve every step.

The skill itself is [SKILL.md](SKILL.md). MIT licensed, see [LICENSE](../../../../LICENSE).
