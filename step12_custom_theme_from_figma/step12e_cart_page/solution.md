# Step 12e: Solution and Answer Key

The full, working code for this sub-step is saved inside the [`theme`](./theme) folder, right next to this file.

## A checklist for success

- `templates/cart.json` exists and lists a single `main-cart` section.
- Visiting `/cart` with items in it shows every real line item, its real options, and its real price.
- The quantity stepper and remove button both work, using `/cart/change.js`, and the page reflects the change after reloading.
- The Order Summary shows a real Subtotal and Total, a Discount line only when a discount is actually applied, and "Calculated at checkout" for delivery, not a fixed number.
- Visiting `/cart` with nothing in it shows the empty state message, with a link back to shopping, not a broken layout.

## An example answer for the exercise's final question

Here is an example of a good explanation. "Shopify does not know how much shipping will cost until it knows the customer's real address, which is only collected during checkout, a step after the cart. Showing a fixed delivery number on the cart page would either be wrong for most customers, or just made up, so a real store says 'Calculated at checkout' instead, which is both accurate and standard."

## Common mistakes and how to fix them

**Clicking plus or minus does nothing.** Open your browser's console for errors. This usually means the `data-line` number on a button does not match a real line in the cart, most often because the cart's items were re-ordered or changed since the page last loaded. A full page reload after every change, which this lesson uses, avoids this problem.

**The Discount row always shows, even with no discount applied.** Confirm your `{% if cart.total_discount > 0 %}` check is present and spelled correctly, so it only appears when a real discount actually reduced the price.

**My empty cart page looks broken.** Make sure your entire cart markup, including the Order Summary, sits inside the `{% if cart.item_count > 0 %}` block, with the empty state written in the matching `{% else %}`.

**Next sub-step:** [12f, Publishing the finished theme](../step12f_publishing)
