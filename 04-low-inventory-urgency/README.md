# Low-inventory urgency message

## Use case

A merchant selling limited-stock handmade goods writes in:

> *"Customers don't realise some of our pieces are nearly sold out. Can we show 'Only 3 left' under products when stock is low?"*

A small urgency message under low-stock items lifts conversion on scarce products. Shopify exposes `variant.inventory_quantity` on each variant, so this is a clean Liquid-only fix.

## The snippet

```liquid
{%- assign low_stock_threshold = 5 -%}
{%- assign current = product.selected_or_first_available_variant -%}

{%- if current.inventory_management == 'shopify' and current.inventory_policy == 'deny' -%}
  {%- if current.inventory_quantity > 0 and current.inventory_quantity <= low_stock_threshold -%}
    <p class="product-low-stock">
      ⚡ Only <strong>{{ current.inventory_quantity }}</strong> left in stock — order soon.
    </p>
  {%- endif -%}
{%- endif -%}
```

Threshold is configurable — set `low_stock_threshold` to whatever number of units feels meaningfully scarce for the merchant's catalogue. 5 is a reasonable default for fashion/handmade; higher (20-50) makes more sense for fast-moving consumables.

## Where it goes

`sections/main-product.liquid` — drop it just below the price block, above the buy button. That puts it where the customer's eye is already moving.

## Watch for

- **Inventory tracking has to be on.** This only fires when `inventory_management == 'shopify'` (Shopify is tracking the stock) AND `inventory_policy == 'deny'` (overselling is disabled). Products with no inventory tracking, or with "continue selling when out of stock" turned on, won't show the message — which is actually correct, because the merchant has signalled they don't care about the running count.
- **Variant changes don't update the number.** `selected_or_first_available_variant` is set at page load. If the customer switches variants, the message won't update without JS. Most themes already have a variant change listener — wire it to re-render this section, or put the count in a `data-` attribute and update via JS.
- **Inventory across multiple locations.** `current.inventory_quantity` is the *total* across all locations. If the merchant only ships from one warehouse, the displayed number can be misleading. Use `current.inventory_at_location` if precise per-location stock matters.
- **"Only -2 left in stock"** — this can happen briefly during overselling between when an order is placed and when inventory updates. The `inventory_quantity > 0` check above prevents that.

## Common merchant follow-ups

> *"Can we hide the exact number and just say 'Low stock'?"*

Yes — replace the `<strong>{{ current.inventory_quantity }}</strong>` with a generic `Low stock`:

```liquid
<p class="product-low-stock">⚡ Low stock — order soon.</p>
```

Some merchants prefer this because they feel showing exact counts encourages competition between customers (or reveals more about their business than they want).

> *"Can the threshold be different for different product categories?"*

Use a metafield on the collection or product:

```liquid
{%- assign low_stock_threshold = product.metafields.custom.low_stock_threshold | default: 5 -%}
```

Set it per-collection or per-product in the Shopify admin and the snippet picks it up automatically.

> *"Customers complain we 'always have low stock' — they think it's fake urgency."*

Two reasons that happens: the threshold is too high (try lowering to 3), or the merchant is genuinely running tight inventory. If it's the latter, fix the warehouse, not the snippet.
