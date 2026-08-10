# Step 09: Solution and Answer Key

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

## Part one, a related content block using a testimonial

Add the following code inside your product section file, below the metafield code you added in Step 08.

```liquid
{% assign testimonials = shop.metaobjects.testimonial.values %}
{% if testimonials.size > 0 %}
  <div class="you-might-also-like">
    <h3>You might also like</h3>
    {% assign featured = testimonials.first %}
    <blockquote>
      <p>"{{ featured.quote.value }}"</p>
      <cite>{{ featured.name.value }}</cite>
    </blockquote>
  </div>
{% endif %}
```

This uses the exact same `shop.metaobjects.testimonial.values` code you already wrote in Step 08. Nothing here is new. It has simply been placed on a different page.

## Part two, confirming that adding to cart does not reload the page

You do not need to write any new code for this part, as long as you are using the add to cart button that already exists inside Dawn.

1. Open your storefront preview, and open your browser's devtools, using the instructions from the lesson above.
2. Click on the Network tab.
3. Visit any product page, and click its Add to cart button.
4. Look through the Network tab for a request with the web address `cart/add.js`, and confirm its method is listed as POST.
5. Confirm that the page did not reload. You can tell this because the browser's tab or address bar would normally flash briefly during a full reload, and it should not do so here.
6. Confirm that something on the page updated afterward, such as a small cart count near the top of the page, or a cart drawer sliding into view.

## An example answer for the final question

Here is an example of a good explanation. "The page did not need to reload because the Add to cart button uses JavaScript to send the new item directly to Shopify's cart system, using the cart/add.js address, and then reads back the response to update small parts of the page, such as the cart count, without needing to rebuild the entire page from scratch."

## What "done" looks like

The related content block should appear on the product page, and it should be showing a real testimonial that came from your metaobject entries, not text that was typed directly into the file. You should be able to point to the exact `cart/add.js` request inside your Network tab, and explain, in your own words, why the page did not fully reload. You should also understand where the line is drawn between the two technologies used here. Liquid builds the page once, using whichever variant is selected at that moment, and anything that changes after that, such as adding an item to the cart or switching to a different variant, happens using JavaScript, which talks directly to Shopify's cart system.

## Common mistakes and how to fix them

If the `testimonials` list appears to be empty here, even though it worked correctly back in Step 08, this usually means the metaobject type's spelling does not match exactly. This is the same problem explained in the Step 08 solution, so it is worth checking there again.

If you do not see any `cart/add.js` request inside the Network tab, and instead the whole page reloads, this usually means the add to cart button on this particular section is using a plain form submission, rather than JavaScript. In some parts of Dawn, this is the expected, normal behavior. You do not need to fix this yourself for this exercise. The goal here is simply to correctly notice and explain what is actually happening.

**Next step:** [Step 10, Working on your computer, and saving your work with Git](../step10_local_dev_and_git)
