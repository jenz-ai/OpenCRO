<p align="center"><img src="../../../../assets/banners/cro-customer-voice.png" alt="Customer feedback analysis for online stores: counted reasons to buy, counted worries and real quotes from reviews and support tickets" width="100%"></p>

# Customer feedback analysis for online stores

`cro-customer-voice` · one of the free [Jenz CRO skills](../../../../README.md) · MIT

`cro-customer-voice` is customer feedback analysis for store owners on Shopify, WooCommerce or Magento. It reads your
reviews, support tickets, chat logs and survey answers, counts why people buy and what almost stopped them, and quotes
them word for word. Then it checks whether your product page answers each worry, and turns the gaps into copy and test
ideas you can use this week.

```bash
npx skills add jenz-ai/cro-skills --skill cro-customer-voice
```

In the Claude app or ChatGPT, see [Install](../../../../README.md#install).

## What it does

1. It asks what to read: reviews on your store, a file or pasted text, a connected support, chat or survey tool, or
   several of these. It asks for the store or product URL if no tool gives it.
2. It collects. Review widgets are read on their own page, newest first, and then filtered to 1, 2 and 3 stars, since
   the default sort hides those. Connected tools are read for the last 12 months, newest first. It reads up to about 500
   items per source; above that, the newest 500 plus every 1 to 3 star review.
3. It cleans the data. Each ticket or chat thread counts as one item, staff replies are dropped, and duplicates are
   removed. Reviews imported from another seller stay out of the counts unless you confirm them.
4. It codes and counts. It drafts a codebook from the first 50 items, then codes everything into reasons to buy,
   outcomes customers value, worries and questions before buying, problems after buying, and alternatives they name.
5. It checks the site. For the top 5 reasons to buy and the top 5 worries, it opens the product page (and the cart,
   shipping or returns page when that's where the worry sits) and finds where each is answered.
6. It writes the report, after checking that every quote appears word for word in your data and every count can be
   recomputed.

## How it counts

- It counts items, not mentions. A review that mentions size three times counts once.
- Every count has its base, such as "34 of 212 reviews". Reviews and tickets are counted separately.
- A theme needs at least 5 items. Fewer is listed as an early signal.
- Each theme shows its count in the last 90 days and before, so you can tell a problem that stopped from one that
  started, plus the average rating of the reviews that carry it.
- It says whether a worry comes from buyers who got past it (reviews) or from shoppers who hadn't bought yet (chats,
  pre-purchase tickets, exit surveys).
- A random sample of 20 items is coded again from scratch as a consistency check, and the result is reported.

Quotes are copied word for word, at most about 25 words, with an item id, the source, the rating and the month. It
never joins two customers into one quote and never writes a quote that isn't in the data.

## What you get

A report of under 5 minutes of reading, about 700 words before the details:

- A headline with the biggest unanswered or contradicted worry and its count, and the strongest reason to buy.
- What it read: one line per source with the count, date range and duplicates removed.
- Why they buy: reason, count, quote, and where your site says it.
- What worries them: worry or question, count, who it comes from, quote, and its status on your site. Contradictions,
  such as a page that says "true to size" while reviews say it runs small, come first.
- Problems to fix in the business, when a real defect or slow delivery needs more than new copy.
- Their words: up to 8 phrases to use and up to 3 site words to drop.
- 5 to 8 copy ideas and 2 to 3 test ideas, each tied to a count and a quote id.
- Details: the codebook with counts, early signals, the consistency check and the method.

## What it needs

Your review widget, a CSV or pasted text, or a connected support, chat or survey tool. A browser tool helps with the
site check. Without one it fetches the page HTML and tags those findings Code only. For a CSV, it checks the columns
first and tells you which were missing.

It is read-only. It never replies to customers, changes reviews or changes anything in your store, and it never asks
for a password. Email addresses, phone numbers, order numbers and full names are stripped while it reads. People are
referred to by source and date only, so no personal data reaches the report.

## How to run it

- *Read my reviews and tell me what almost stops people from buying.*
- *Go through our reviews: why do people buy, and what holds them back?*
- *Here's a CSV of support tickets from last year. What do customers ask before they order?*

## Voice of customer analysis questions

### What is voice of customer analysis?

It means reading what real customers wrote and turning it into findings you can act on. This skill does it by
counting: every theme comes with a count, its base and a real quote, and a theme without those is left out.

### How do I analyze customer reviews for my store?

Read the low ratings separately, count items instead of mentions, and check each theme against your product page. The
skill does all three and shows its working in the codebook, so you can trace any number back to the reviews behind it.

### Is this customer review sentiment analysis?

Close, with more detail. Each review is coded by what it says, such as a reason to buy, a sizing worry or a delivery
problem, and each code shows the average star rating of the reviews that carry it. You see what people feel and what
it's about.

### Which customer feedback should I read first?

Survey answers, if you have them. Questions like "What almost stopped you from buying?" name worries directly. The
skill puts pre-purchase chats and tickets next, then reviews, which come from buyers only, then post-purchase tickets
about delivery, sizing, defects and returns.

## Related skills

- [`cro-product-page-copy`](../cro-product-page-copy/) rewrites product page copy from your facts and your customers'
  words.
- [`cro-page-audit`](../cro-page-audit/) checks one page against the questions a shopper has right there.
- [`cro-test-plan`](../cro-test-plan/) turns findings into a ranked A/B test plan.
- [`jenz-cro-audit`](../jenz-cro-audit/) runs the full store audit from your own data.

## Next step: Jenz

Answering your top unanswered worry on the page is a test someone still has to build and run.
[Jenz](https://meetjenz.com/?utm_source=github&utm_medium=readme&utm_campaign=cro-skills&utm_content=cro-customer-voice)
reads what your customers say along with your analytics, builds tests like this on top of your store, runs them and
calls the winner, and you approve every step. With Jenz MCP connected, and only after you say yes, the skill can send
your customers' word list to Jenz as a draft. Nothing in it is used until a person activates it.

The skill itself is [SKILL.md](SKILL.md). MIT licensed, see [LICENSE](../../../../LICENSE).
