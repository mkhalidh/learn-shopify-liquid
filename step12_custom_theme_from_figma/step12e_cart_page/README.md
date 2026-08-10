# Step 12e: The Cart Page

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

**Time needed:** 3 to 5 hours
**What you need before this step:** [Step 12d, The category page](../step12d_category_page), and [Step 09, Products, collections, the cart, and forms](../../step09_product_collection_cart)
**Next sub-step:** [12f, Publishing the finished theme](../step12f_publishing)

---

## What we are building, confirmed directly from the Figma file

The Cart frame shows a breadcrumb, a "Your cart" heading, a list of line items, each with an image, a title, its size and color, a price, a remove button, and a quantity stepper, next to an Order Summary card showing Subtotal, a Discount line, a Delivery Fee, a Total, a promo code field, and a "Go to Checkout" button.

Unlike the last three sub-steps, there is no fake data problem to solve here. The cart is always genuinely personal to whoever is shopping, so `cart.items` is real by definition, there was never a hardcoded version to avoid copying.

One honest correction to the Figma file is worth making, though. The design shows a fixed "Delivery Fee" of $15. **Shopify carts do not actually know the delivery fee at this stage.** Shipping cost depends on the customer's address, which is only collected during checkout, one step after the cart. So instead of showing a specific, made up delivery number, we show the words "Calculated at checkout," which is what real Shopify stores actually do, and it is both accurate and standard practice.

## Part 1: Continue from your Step 12e theme

Copy your `figma-shop-theme` folder forward from Step 12d. This sub-step's [`theme`](./theme) folder has the complete, correct code.

## Part 2: The cart template

Inside `templates`, create a new file named `cart.json`, and put the following inside it.

```json
{
  "sections": {
    "main": { "type": "main-cart" }
  },
  "order": ["main"]
}
```

## Part 3: The cart line items

Confirmed from the file: each line item shows a rounded product image, the product title, its size and color underneath, the price, a small remove icon, and a rounded quantity stepper matching the same style used on the product page.

Inside `sections`, create a new file named `main-cart.liquid`.

```liquid
<nav class="breadcrumb">
  <a href="/">Home</a>
  <span>/</span>
  <span>Cart</span>
</nav>

<h1 class="cart__heading">Your cart</h1>

{% if cart.item_count > 0 %}
  <div class="cart">
    <div class="cart__items">
      {% for item in cart.items %}
        <div class="cart-item" data-line="{{ forloop.index }}">
          <div class="cart-item__image">
            {% if item.image %}
              <img src="{{ item.image | image_url: width: 250 }}" alt="{{ item.image.alt | default: item.product.title }}">
            {% endif %}
          </div>

          <div class="cart-item__details">
            <p class="cart-item__title">{{ item.product.title }}</p>
            <div class="cart-item__options">
              {% for option in item.options_with_values %}
                <p>{{ option.name }}: {{ option.value }}</p>
              {% endfor %}
            </div>
            <p class="cart-item__price">{{ item.final_line_price | money }}</p>
          </div>

          <div class="cart-item__actions">
            <button type="button" class="cart-item__remove" data-line="{{ forloop.index }}" aria-label="Remove {{ item.product.title }}">&times;</button>
            <div class="quantity-selector">
              <button type="button" class="cart-item__quantity-minus" data-line="{{ forloop.index }}" aria-label="Decrease quantity">&minus;</button>
              <span>{{ item.quantity }}</span>
              <button type="button" class="cart-item__quantity-plus" data-line="{{ forloop.index }}" aria-label="Increase quantity">&plus;</button>
            </div>
          </div>
        </div>
      {% endfor %}
    </div>
```

Notice `item.options_with_values`, giving you the real Size and Color of the exact variant that was added to the cart, and `forloop.index`, which the cart's own AJAX API uses as a "line number" to identify which item you want to change, since a cart can hold the same product more than once with different options.

## Part 4: The order summary

Confirmed from the file: a bordered, rounded card with Subtotal, Discount, and a total, a promo code field, and a solid black "Go to Checkout" button.

Continue the same file.

```liquid
    <div class="order-summary">
      <p class="order-summary__heading">Order Summary</p>

      <div class="order-summary__rows">
        <div class="order-summary__row">
          <span>Subtotal</span>
          <span>{{ cart.original_total_price | money }}</span>
        </div>
        {% if cart.total_discount > 0 %}
          <div class="order-summary__row">
            <span>Discount</span>
            <span>&minus;{{ cart.total_discount | money }}</span>
          </div>
        {% endif %}
        <div class="order-summary__row order-summary__row--note">
          <span>Delivery Fee</span>
          <span>Calculated at checkout</span>
        </div>
        <div class="order-summary__row order-summary__row--total">
          <span>Total</span>
          <span>{{ cart.total_price | money }}</span>
        </div>
      </div>

      <form action="/discount" method="get" class="promo-code-form">
        <input type="text" name="code" placeholder="Add promo code">
        <button type="submit">Apply</button>
      </form>

      <a href="/checkout" class="checkout-button">Go to Checkout</a>
    </div>
  </div>
{% else %}
  <div class="cart--empty">
    <p>Your cart is empty.</p>
    <a href="{{ routes.all_products_collection_url }}">Continue shopping</a>
  </div>
{% endif %}
```

The promo code form submits to `/discount`, a real, built in Shopify address that applies a discount code and redirects back. The "Go to Checkout" button links to `/checkout`, Shopify's own real, secure checkout, which you never need to build yourself, exactly the reasoning from Step 01 about what Shopify already handles for you.

Notice the `{% if cart.item_count > 0 %}` check around the entire cart, with a genuinely empty state underneath. A store should never show a blank Order Summary card to someone with nothing in their cart.

## Part 5: Making quantity changes and removal actually work

Add this to the very bottom of the file.

```liquid
<script>
  (function () {
    function changeQuantity(line, quantity) {
      fetch('/cart/change.js', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ line: line, quantity: quantity })
      }).then(function () {
        window.location.reload();
      });
    }

    document.querySelectorAll('.cart-item__quantity-plus').forEach(function (button) {
      button.addEventListener('click', function () {
        var row = button.closest('.cart-item');
        var currentQuantity = Number(row.querySelector('.quantity-selector span').textContent);
        changeQuantity(button.dataset.line, currentQuantity + 1);
      });
    });

    document.querySelectorAll('.cart-item__quantity-minus').forEach(function (button) {
      button.addEventListener('click', function () {
        var row = button.closest('.cart-item');
        var currentQuantity = Number(row.querySelector('.quantity-selector span').textContent);
        changeQuantity(button.dataset.line, Math.max(0, currentQuantity - 1));
      });
    });

    document.querySelectorAll('.cart-item__remove').forEach(function (button) {
      button.addEventListener('click', function () {
        changeQuantity(button.dataset.line, 0);
      });
    });
  })();
</script>

{% schema %}
{
  "name": "Main cart",
  "settings": []
}
{% endschema %}
```

This uses `/cart/change.js`, a real Shopify cart endpoint, closely related to `/cart/add.js` from Step 09, except it updates an existing line's quantity instead of adding a new one. Setting the quantity to 0 is how you remove an item entirely, which is exactly what the remove button does here. After a successful change, this version simply reloads the page, so you see the real, updated cart. A more advanced version could update the numbers on the page instantly, without a reload, the same AJAX pattern from Step 09's Add to Cart button, but a reload is a perfectly reasonable, honest choice to keep this lesson focused.

3. Add all of the CSS for this sub-step, found in this sub-step's [`theme/assets/base.css`](./theme/assets/base.css) file, to the bottom of your own `base.css`.

**What you should see.** A real cart page, showing whatever is genuinely in your own cart, with working quantity and remove controls, an accurate order summary, and an empty state when your cart has nothing in it.

## Part 6: Pushing this to your Shopify store

```bash
shopify theme push
```

Choose your existing unpublished theme again, and confirm the cart page works correctly in Admin.

---

## The exercise for this sub-step

1. Add two or three different products to your cart from your storefront, then visit `/cart`, and confirm every real item, its options, and its price appear correctly.
2. Use the quantity stepper to increase and decrease an item's quantity, and confirm the Subtotal and Total update correctly after the page reloads.
3. Remove an item entirely, and confirm it disappears from the list.
4. Empty your cart completely, and confirm you see the empty cart message, not a broken or blank Order Summary.
5. Write one sentence explaining, in your own words, why the Delivery Fee shown here says "Calculated at checkout" instead of a fixed dollar number.
6. Run `shopify theme push`, and confirm the cart page works correctly on your real, unpublished theme in Admin.

**When you are done, check your work here:** [solution.md](./solution.md)

A complete, working copy of the theme exactly as it should look at the end of this sub-step is included in the [`theme`](./theme) folder inside this same sub-step folder.

---

**Next sub-step:** [12f, Publishing the finished theme](../step12f_publishing)
