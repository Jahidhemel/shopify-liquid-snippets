# Free shipping progress bar

## Use case

A merchant offering free shipping on orders over $50 writes in:

> *"Customers don't realise they're $7 away from free shipping and abandon the cart. Can we show them how close they are?"*

A simple progress bar inside the cart drawer, updating live as items are added, tends to lift average order value noticeably.

## The snippet

Drop this into the cart drawer or cart page where the totals appear:

```liquid
{%- assign threshold = 5000 -%}
{%- assign remaining = threshold | minus: cart.total_price -%}

{%- if cart.total_price >= threshold -%}
  <div class="cart-shipping-bar cart-shipping-bar--complete">
    <p>🎉 You've unlocked <strong>free shipping</strong>.</p>
  </div>
{%- else -%}
  <div class="cart-shipping-bar">
    <p>
      You're <strong>{{ remaining | money }}</strong> away from free shipping.
    </p>
    <div class="cart-shipping-bar__track">
      <div
        class="cart-shipping-bar__fill"
        style="width: {{ cart.total_price | times: 100 | divided_by: threshold }}%;"
      ></div>
    </div>
  </div>
{%- endif -%}
```

`threshold` is in cents — `5000` is $50.00.

The bar fills proportionally because we calculate `(cart.total_price ÷ threshold) × 100`.

## Where it goes

- **Cart drawer:** `snippets/cart-drawer.liquid` (or `sections/cart-drawer.liquid` in newer themes), just above the checkout button.
- **Cart page:** `sections/main-cart-footer.liquid`, above the subtotal.

You'll also need a tiny bit of CSS in `assets/base.css` (or your theme's main stylesheet):

```css
.cart-shipping-bar { padding: 12px 0; }
.cart-shipping-bar__track {
  height: 6px;
  background: #eee;
  border-radius: 999px;
  overflow: hidden;
}
.cart-shipping-bar__fill {
  height: 100%;
  background: currentColor;
  transition: width 0.3s ease;
}
```

## Watch for

- **Multi-currency stores.** The threshold is hardcoded in the store's primary currency. If the merchant uses Shopify Markets with auto-conversion, customers in other currencies will see a confusing mismatch. For multi-currency, calculate the threshold per market with a metafield instead of a hardcoded value.
- **Discount codes.** `cart.total_price` reflects the cart total *before* shipping but already includes line-item discounts. If the merchant's free-shipping threshold is meant to apply to the *pre-discount* total, use `cart.original_total_price` instead.
- **Subscription products with shipping built in.** If subscription apps split shipping logic, this bar may show "you've unlocked free shipping" while the customer still gets charged. Test with a subscription-only cart.

## Common merchant follow-ups

> *"Can we show this on the product page too, not just the cart?"*

Yes — the same snippet works anywhere `cart` is accessible. On the product page, it'll show the current cart's progress, which encourages add-to-cart on items that push customers over the line.

> *"Can the threshold be different for different customer groups (B2B vs retail)?"*

Use a customer tag check:

```liquid
{%- if customer.tags contains 'wholesale' -%}
  {%- assign threshold = 20000 -%}
{%- else -%}
  {%- assign threshold = 5000 -%}
{%- endif -%}
```

> *"Customers see 'free shipping' but still get charged at checkout — why?"*

The bar is a UI hint, not a guarantee. Free shipping has to also be configured in **Settings → Shipping & delivery → Shipping rates** on the actual zone the customer is in. If the merchant set the bar threshold to $50 but the shipping rule still charges everyone, the customer hits the inconsistency at checkout. Always cross-check the shipping settings when this comes up.
