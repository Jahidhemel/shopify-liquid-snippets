# Hide Buy button when product is out of stock

## Use case

A merchant on a Dawn-based theme writes in:

> *"My 'Add to cart' button is still showing on products that are sold out — customers click it, get a generic error, and leave. Can we hide it entirely and show a message instead?"*

The default Shopify behaviour is to render a disabled "Sold out" state. For some merchants that's still too prominent — they want the button gone and replaced by a clear back-in-stock notice.

## The snippet

```liquid
{% if product.available %}
  <button
    type="submit"
    name="add"
    class="product-form__submit button button--full-width button--primary"
  >
    {{ 'products.product.add_to_cart' | t }}
  </button>
{% else %}
  <div class="product-form__sold-out-notice">
    <p>
      <strong>Currently sold out.</strong>
      <a href="#notify-form">Get notified when it's back in stock.</a>
    </p>
  </div>
{% endif %}
```

If the merchant wants the button gone with no replacement, just remove the `{% else %}` block.

## Where it goes

`sections/main-product.liquid` — find the existing `<button name="add">` and wrap it in the `{% if product.available %}` conditional.

In some themes the buy button lives in `snippets/buy-buttons.liquid` instead. Search the theme for `name="add"` to find it.

## Watch for

- **Variants matter.** If the product has multiple variants and only some are sold out, this hides the button across all variants because `product.available` is true if *any* variant is in stock. To handle per-variant, you need a small JS that swaps based on the selected variant's `available` property. The pure-Liquid version above hides the button only when *every* variant is sold out.
- **Subscription / pre-order apps.** If the merchant uses a third-party subscription app, its button may bypass this conditional and render anyway. Test with a sold-out subscription product before going live.
- **Translation strings.** Don't hardcode "Currently sold out" if the store is multi-language — move that copy into the locale file (`locales/en.default.json`) and reference it with `{{ 'products.product.sold_out_notice' | t }}`.

## Common merchant follow-ups

> *"Can we still let people email us about restocks?"*

Yes — replace the `<a href="#notify-form">` with a link to a Klaviyo back-in-stock signup form, a `mailto:` link to your support inbox, or anchor to a `<form>` further down the page that captures the customer's email.

> *"What about products we're permanently discontinuing?"*

Tag those products with `discontinued` and check for it before the availability check:

```liquid
{% if product.tags contains 'discontinued' %}
  <p>This product has been discontinued.</p>
{% elsif product.available %}
  ...buy button...
{% else %}
  ...back in stock notice...
{% endif %}
```

> *"The button is hidden but the price still says $0.00 — what's that about?"*

That's a separate issue — when all variants are sold out and the merchant didn't set a fallback price. Add a similar conditional around `{{ product.price | money }}` to hide it when `product.available` is false.
