# Sale badge on product cards

## Use case

A merchant running a seasonal promotion writes in:

> *"We've got 200 products on sale right now. Can we show a 'Sale' or '-20%' badge on the collection page so customers can spot them?"*

Shopify already exposes `compare_at_price` on each variant — if it's higher than `price`, the product is on sale. We can use that to show a badge automatically with no extra tagging.

## The snippet

```liquid
{%- if product.compare_at_price > product.price -%}
  {%- assign discount = product.compare_at_price | minus: product.price -%}
  {%- assign discount_percent = discount | times: 100 | divided_by: product.compare_at_price -%}

  <span class="product-card__badge product-card__badge--sale">
    -{{ discount_percent }}%
  </span>
{%- endif -%}
```

Drop this inside whatever wraps the product card image — it'll position relative to the card.

## Where it goes

`snippets/card-product.liquid` (Online Store 2.0 themes) or `snippets/product-card.liquid` (older themes).

Place it inside the product card's image wrapper, usually right after `<a href="{{ product.url }}">` or inside `.card__media`.

CSS to position the badge in the top-left corner of the card:

```css
.product-card__badge {
  position: absolute;
  top: 12px;
  left: 12px;
  padding: 4px 10px;
  background: #d6422a;
  color: #fff;
  font-size: 0.75rem;
  font-weight: 700;
  border-radius: 999px;
  z-index: 2;
}
```

The parent card container needs `position: relative` for this to anchor correctly.

## Watch for

- **Variants with different compare prices.** `product.compare_at_price` returns the value from the *first* variant. If different variants have different sale states, this will show or hide the badge based on variant 1 only. To handle per-variant, use `product.compare_at_price_min` / `product.compare_at_price_max` for the price range, or check `product.compare_at_price_varies`.
- **Compare-at-price set without an actual discount.** Sometimes merchants set `compare_at_price` equal to or *lower* than `price` by mistake. The `>` check above handles equal, but a lower compare price would show a negative discount. Worth adding a sanity check: `{%- if discount_percent > 0 -%}`.
- **Rounding.** A $19.99 → $14.99 discount is 25.01% but Liquid integer math will round to 25%. Usually fine, but if you need decimals, multiply by 1000 first and format the output.

## Common merchant follow-ups

> *"Can we show 'Sale' as text instead of a percentage?"*

Yes — replace the `-{{ discount_percent }}%` with a plain string:

```liquid
<span class="product-card__badge product-card__badge--sale">Sale</span>
```

> *"What about products where the discount is only a few cents — can we hide the badge unless it's a real discount?"*

Add a minimum-discount threshold:

```liquid
{%- if discount_percent >= 10 -%}
  <span class="product-card__badge ...">-{{ discount_percent }}%</span>
{%- endif -%}
```

That hides the badge for anything under 10% off, which keeps it meaningful.

> *"We want a 'New' badge too for products added in the last 30 days."*

Different snippet, similar pattern — use `product.created_at` and compare to `'now' | date: '%s'`. Worth its own folder; happy to add it if there's interest.
