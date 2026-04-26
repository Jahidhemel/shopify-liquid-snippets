# Shopify Liquid Snippets

A small collection of Liquid snippets I've written or wished for while supporting Shopify merchants — short fixes that solve real merchant questions, with notes on where they go and what to watch for.

Each snippet has its own folder with a clear use case, drop-in code, the theme file path it belongs in, and a few notes from the support side: edge cases, common merchant follow-ups, and what to test before pushing live.

## Snippets

| # | Snippet | What it does | Theme area |
|---|---|---|---|
| 01 | [Hide Buy button when out of stock](./01-hide-buy-button-out-of-stock) | Replace the "Add to cart" button with a back-in-stock notice when inventory hits zero | Product |
| 02 | [Free shipping progress bar](./02-free-shipping-progress-bar) | Show "Add $X more for free shipping" inside the cart drawer | Cart |
| 03 | [Sale badge on product cards](./03-sale-badge-on-products) | Add a percentage-off badge to products on collection pages | Collection |
| 04 | [Low-inventory urgency message](./04-low-inventory-urgency) | "Only X left in stock" message when inventory drops below a threshold | Product |

More snippets land here as I run into them in support tickets. If you've got a Liquid snippet you wish existed, open an issue — happy to look at it.

## Why this exists

I work in customer support for a Shopify-based SaaS, which means I'm on the receiving end of a lot of merchant questions like *"why is the buy button still showing when we're sold out?"* and *"can we tell customers how close they are to free shipping?"* — small, well-scoped problems that have well-scoped Liquid answers.

Most snippets you find online are written by developers shipping a one-off fix. These are written from the support angle: I know which questions come up next, what merchants get confused about, and where things tend to break. Each snippet includes the *"what to test before pushing live"* and *"common merchant follow-ups"* sections that I wish existed when I was learning.

## How to use a snippet

Each folder has:

- **Use case** — the merchant problem in their own words
- **The snippet** — drop-in Liquid code, copy-pasteable
- **Where it goes** — the exact theme file (and the line you're usually replacing)
- **Watch for** — edge cases that bite if you're not careful
- **Common merchant follow-ups** — the next question after the fix lands

Snippets are written against Shopify's Online Store 2.0 theme structure (Dawn-style). They'll work in older vintage themes too with minor selector tweaks.

## License

MIT — fork it, copy it, change it, ship it. Credit appreciated but not required.

---

— Md. Jahidul Islam Hemel · [jahidhemel.github.io](https://jahidhemel.github.io)
