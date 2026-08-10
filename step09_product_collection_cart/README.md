# Step 09: Products, Collections, the Cart, and Forms

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

**Time needed:** 4 to 5 hours
**What you need before this step:** [Step 08, Adding your own custom data](../step08_metafields_and_metaobjects)
**Next step:** [Step 10, Working on your computer, and saving your work with Git](../step10_local_dev_and_git)

---

## Before you continue

This lesson also asks you to edit a file inside your dawn folder. Open a terminal, move into your dawn folder using `cd dawn`, and type `shopify theme dev`, then press Enter, if that is not already running. Keep this terminal window open for the rest of this lesson.

## Understanding product page logic

Here are three pieces of the `product` object that matter a great deal on a product page.

`product.variants` gives you every single combination of options, such as every size and color combination, as one simple list.

`product.options` gives you just the names of the options themselves, such as a list containing the words Size and Color.

`product.selected_or_first_available_variant` gives you whichever variant is currently selected. This might come from the web address, for example if it ends with something like `?variant=123`, or if nothing is selected yet, it gives you the first variant that is actually available to buy. This is how Shopify keeps track of exactly which combination a customer is currently looking at.

### Why choosing a variant needs some JavaScript, not just Liquid

Liquid builds the very first version of the page that is sent to the customer's browser, based on whichever variant is selected at that moment. However, when a customer clicks a different size or color afterward, the price, the picture, and the stock information need to update immediately, without reloading the entire page. This second part happens using JavaScript, running inside the browser, not using Liquid. This is the same idea of splitting work between the server and the browser that you may have already seen in other kinds of web projects. Liquid handles the very first version of the page, and JavaScript handles anything that changes after that, while the customer is still looking at the page.

In practice, your Liquid code usually places all of the variant information onto the page as a block of data, so that the JavaScript running in the browser can look up the correct variant without needing to ask the server again.

```liquid
<script type="application/json" id="product-variants">
  {{ product.variants | json }}
</script>
```

```js
const variants = JSON.parse(document.getElementById('product-variants').textContent);
// when the customer changes an option, find the matching variant here,
// and then update the price, the picture, and the stock message shown on the page
```

## Understanding collection pages

Shopify already provides built in filter information for modern themes, available as `collection.filters`. This lets you build filtering by price, size, color, or tag, without needing to write your own filtering system from scratch. You are simply displaying a set of choices that Shopify has already worked out for you.

The tag `{% paginate %}` is used to split a large collection across more than one page, so that a page with hundreds of products does not try to show all of them at once.

```liquid
{% paginate collection.products by 12 %}
  {% for product in collection.products %}
    {{ product.title }}
  {% endfor %}

  {{ paginate | default_pagination }}
{% endpaginate %}
```

## Understanding the shopping cart

Shopify keeps track of each customer's cart on its own servers, tied to that customer's current visit. There is no cart database table that you need to build or manage yourself. The cart already exists as a concept before your theme code does anything with it at all.

The tag `{% form 'product' %}` builds a properly working add to cart form for you, with all of the correct hidden information and the correct destination already set up.

```liquid
{% form 'product', product %}
  <select name="id">
    {% for variant in product.variants %}
      <option value="{{ variant.id }}">{{ variant.title }}</option>
    {% endfor %}
  </select>
  <button type="submit">Add to cart</button>
{% endform %}
```

Shopify also gives you a set of web addresses, known as the AJAX Cart API, including `/cart/add.js`, `/cart.js`, and `/cart/change.js`. These let you update a customer's cart using JavaScript, without reloading the whole page. This is how modern shopping cart drawers, the small panels that slide out from the side of the screen, are able to work.

```js
fetch('/cart/add.js', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ id: variantId, quantity: 1 })
})
  .then(res => res.json())
  .then(item => {
    // update a small cart count, or a cart drawer, without reloading the page
  });
```

This works in the same way as any shopping cart you might have built before that talks to a server using this kind of request. The one difference here is that you do not need to build the destination yourself. Shopify's own cart system already provides it for you.

---

## A short explanation of devtools, if you have not used it before

Your web browser includes a set of built in tools, usually called Developer Tools, or devtools for short, which let you look closely at what a webpage is doing. You can open them in most browsers by right clicking anywhere on a page and choosing Inspect, or by pressing the F12 key on your keyboard. Once they are open, look for a tab labeled Network. This tab shows you every single request that the page sends out while you are using it, which is exactly what you will use in the exercise below.

## The exercise for this step

Follow these steps in order.

1. Open the product section file you have been working in since Step 08, for example `main-product.liquid`.
2. Below the code you added for your metafields, add a small block that shows one of your testimonial entries, using the same `shop.metaobjects.testimonial.values` code you wrote in Step 08. Give it a small heading, such as "You might also like."
3. Save the file, and check a product page on your storefront preview to confirm this new block appears correctly.
4. Open your storefront preview, and open your browser's devtools, using the instructions above. Click on the Network tab.
5. Visit any product page, and click its Add to cart button.
6. Look through the list of requests that just appeared inside the Network tab, and look for one with the web address `cart/add.js`.

**What you should see.** You should be able to find a request to `cart/add.js` inside the list. The page itself should not have reloaded, meaning the browser's tab should not have flashed or refreshed. You should also see some part of the page, such as a cart count near the top, update on its own shortly after you clicked the button.

7. Write one short sentence, in your own words, explaining why the page did not need to reload when the item was added to the cart.

**When you are done, check your work here:** [solution.md](./solution.md)

---

**Next step:** [Step 10, Working on your computer, and saving your work with Git](../step10_local_dev_and_git)
