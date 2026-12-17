# CRO offer check

Checks your offer and basket against your own orders: is the free shipping threshold in the right place, do 2 units of
your best seller reach it, are your bundles a real deal, and do your shipping, returns and guarantee say the same
everywhere. Works with Shopify, WooCommerce or an order CSV.

**What you get:** your offer in numbers (average order value, the orders that land just under free shipping and by how
much, the best seller against the threshold, subscription first and recurring price), up to 5 offer changes worth
testing first with what each is worth in your own numbers, and a list of promises that don't match.

**Install:** `npx skills add jenz-ai/cro-skills --skill cro-offer-check`

**Run it:** ask *"Check my offer and free shipping threshold."*

Read-only, never a password. It never invents a price, and flags anything about discounts or price anchors for a legal check. The skill itself is [SKILL.md](SKILL.md). See [all skills](../../../../README.md).
