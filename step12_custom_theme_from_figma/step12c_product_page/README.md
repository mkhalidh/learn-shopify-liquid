# Step 12c: The Product Page

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

**Time needed:** 5 to 7 hours
**What you need before this step:** [Step 12b, The homepage](../step12b_homepage), and a solid grip on [Step 09, Products, collections, the cart, and forms](../../step09_product_collection_cart)
**Next sub-step:** [12d, The category page](../step12d_category_page)

---

## What we are building, confirmed directly from the Figma file

The Product Detail Page frame contains a breadcrumb trail, a product gallery, a title, a star rating, a price, a description, color swatches, a size picker, a quantity selector, an Add to Cart button, three tabs, Product Details, Rating & Reviews, and FAQs, a full reviews section with six written reviews, and a "You might also like" product row.

Two things in that list are not going to be built the way the Figma file shows them, and it is worth explaining why before we start.

**The star rating and the six review cards are entirely fake.** The names, the dates, the quotes, all made up, the same issue you already learned about with the homepage's product ratings in Step 12b. A real product page either connects a genuine reviews app, so only real customer reviews show up, or shows nothing until it has real ones. We will build the Reviews tab honestly, with a note explaining this, instead of copying fake names and quotes into real code.

**The four hardcoded "You might also like" products** are replaced with the real, dynamic `product-grid` section you already built in Step 12b, reused here, exactly the same file, pointed at a related collection a store owner picks.

Everything else, the gallery, the variant picker, the price, the description, the quantity selector, and the Add to Cart button, we build for real, using your store's actual product data.

## Part 1: Continue from your Step 12b theme

Copy your `figma-shop-theme` folder forward from Step 12b, the same way you did between 12a and 12b. This sub-step's [`theme`](./theme) folder has the complete, correct code if you want to compare at any point.

## Part 2: Make sure you have a real product with variants to test against

For this sub-step to make sense, you need one real product in Admin with at least two options, for example Color and Size, each with a few real values. If you do not have one, create one now, the same way you practiced in Step 06 and Step 09.

## Part 3: The product template

Unlike the homepage, which uses `templates/index.json`, a product page uses a file named `templates/product.json`. This is the same idea from Step 05 again, just a different, required file name for a different type of page.

Inside `templates`, create a new file named `product.json`, and put the following inside it.

```json
{
  "sections": {
    "main": { "type": "main-product" },
    "related": {
      "type": "product-grid",
      "settings": { "heading": "YOU MIGHT ALSO LIKE" }
    }
  },
  "order": ["main", "related"]
}
```

Notice the second section reuses `product-grid`, the exact same file from Step 12b. We are not writing a new file to show related products, we are reusing the one we already have, since its job, loop over a collection and show real products, is identical here.

## Part 4: The gallery, title, price, and description

Confirmed from the file: a large main image, 444px by 530px, next to three smaller thumbnails stacked vertically, 152px by 167px each, all rounded. The title sits to the right, with the price shown large and bold underneath.

Inside `sections`, create a new file named `main-product.liquid`. We are going to build this file in a few pieces, starting with the breadcrumb, gallery, title, price, and description.

```liquid
<nav class="breadcrumb">
  <a href="/">Home</a>
  {% if product.type != blank %}
    <span>/</span>
    <a href="{{ routes.all_products_collection_url }}?q=product_type:{{ product.type | url_encode }}">{{ product.type }}</a>
  {% endif %}
  <span>/</span>
  <span>{{ product.title }}</span>
</nav>

<section class="product">
  <div class="product__gallery">
    <div class="product__main-image">
      {% if product.featured_image %}
        <img
          id="ProductMainImage"
          src="{{ product.featured_image | image_url: width: 700 }}"
          alt="{{ product.featured_image.alt | default: product.title }}"
        >
      {% endif %}
    </div>
    {% if product.images.size > 1 %}
      <div class="product__thumbnails">
        {% for image in product.images limit: 3 %}
          <button type="button" class="product__thumbnail" data-full-image="{{ image | image_url: width: 700 }}">
            <img src="{{ image | image_url: width: 200 }}" alt="{{ image.alt | default: product.title }}">
          </button>
        {% endfor %}
      </div>
    {% endif %}
  </div>

  <div class="product__info">
    <h1 class="product__title">{{ product.title }}</h1>

    <p class="product__price">
      {{ product.selected_or_first_available_variant.price | money }}
      {% if product.selected_or_first_available_variant.compare_at_price > product.selected_or_first_available_variant.price %}
        <span class="product__compare-price">{{ product.selected_or_first_available_variant.compare_at_price | money }}</span>
      {% endif %}
    </p>

    <p class="product__description">{{ product.description }}</p>
```

Notice the breadcrumb does not hardcode the words "Shop" or "Men" the way the Figma file shows. It uses the product's real `type` field from Admin instead, so it stays accurate for every product, automatically, the same reasoning behind every dynamic section you have built so far in this module.

## Part 5: A real variant picker, matching the pill and swatch style

Confirmed from the file: unselected size options are light gray pills with faded text, the selected one is solid black with white text, and color options are plain circles instead of pills.

Continue the same file, directly after the description, still inside the `<div class="product__info">`.

```liquid
    {% form 'product', product, id: 'ProductForm' %}
      {% for option in product.options_with_values %}
        <div class="product__option">
          <p class="product__option-label">{{ option.name }}</p>
          <div class="product__option-values" data-option-position="{{ option.position }}">
            {% for value in option.values %}
              <button
                type="button"
                class="option-value {% if value == option.selected_value %}option-value--selected{% endif %} {% if option.name == 'Color' %}option-value--swatch{% endif %}"
                data-option-position="{{ option.position }}"
                data-value="{{ value | escape }}"
                {% if option.name == 'Color' %}style="background: {{ value | downcase }};"{% endif %}
              >
                {% unless option.name == 'Color' %}{{ value }}{% endunless %}
              </button>
            {% endfor %}
          </div>
        </div>
      {% endfor %}

      <input type="hidden" name="id" id="ProductVariantId" value="{{ product.selected_or_first_available_variant.id }}">

      <script type="application/json" id="ProductVariants">
        {{ product.variants | json }}
      </script>
```

A quick, honest limitation worth knowing. Using `{{ value | downcase }}` directly as a CSS color only works for simple, single word color names, like Black or Navy. A value like "Forest Green" will not work as a real color this way. A real store would use Shopify's built in color swatch feature, configured in Admin, to handle this properly, which is beyond what we are covering in this lesson.

This uses `product.options_with_values`, giving you each real option, such as Color and Size, along with its real values, exactly as set up in Admin. `product.variants | json` embeds every real variant's data onto the page, the same technique you learned in Step 09, so the JavaScript we write next can find the correct variant without asking the server again.

## Part 6: Quantity, Add to Cart, and the tabs

Confirmed from the file: a quantity stepper with minus and plus buttons around a number, next to a solid black Add to Cart button, both pill shaped. Below that, three tab buttons switch between panels.

Continue the same file.

```liquid
      <div class="product__quantity-and-cart">
        <div class="quantity-selector">
          <button type="button" id="QuantityMinus" aria-label="Decrease quantity">&minus;</button>
          <input type="number" name="quantity" id="QuantityInput" value="1" min="1">
          <button type="button" id="QuantityPlus" aria-label="Increase quantity">&plus;</button>
        </div>

        <button type="submit" id="AddToCartButton" class="add-to-cart-button" {% unless product.selected_or_first_available_variant.available %}disabled{% endunless %}>
          {% if product.selected_or_first_available_variant.available %}Add to Cart{% else %}Sold out{% endif %}
        </button>
      </div>
    {% endform %}

    <div class="product__tabs">
      <div class="product__tab-buttons">
        <button type="button" class="product__tab-button product__tab-button--active" data-tab="details">Product Details</button>
        <button type="button" class="product__tab-button" data-tab="reviews">Rating &amp; Reviews</button>
        <button type="button" class="product__tab-button" data-tab="faqs">FAQs</button>
      </div>

      <div class="product__tab-panel" data-tab-panel="details">
        {% if product.metafields.custom.material != blank %}
          <p><strong>Material:</strong> {{ product.metafields.custom.material }}</p>
        {% endif %}
        {% if product.metafields.custom.care_instructions != blank %}
          <p><strong>Care instructions:</strong> {{ product.metafields.custom.care_instructions }}</p>
        {% endif %}
        <p>{{ product.description }}</p>
      </div>

      <div class="product__tab-panel" data-tab-panel="reviews" hidden>
        <p>This store does not have real customer reviews connected yet. A real store would connect a genuine reviews app here, showing only real reviews left by real customers, never made up ones.</p>
      </div>

      <div class="product__tab-panel" data-tab-panel="faqs" hidden>
        {% if product.metafields.custom.faqs != blank %}
          {{ product.metafields.custom.faqs }}
        {% else %}
          <p>No FAQs added for this product yet.</p>
        {% endif %}
      </div>
    </div>
  </div>
</section>
```

Notice the Product Details tab pulls in the same `custom.material` and `custom.care_instructions` metafields you built back in Step 08, reused here for a real, useful purpose, instead of inventing new fake content.

## Part 7: The JavaScript that ties it all together

This is the same variant picking pattern from Step 09, extended to also handle the quantity stepper, the thumbnail gallery, the tab switching, and an AJAX add to cart call that updates your header's cart count without reloading the page.

Add this to the very bottom of `main-product.liquid`, after the closing `</section>` tag.

```liquid
<script>
  (function () {
    var variants = JSON.parse(document.getElementById('ProductVariants').textContent);
    var variantIdInput = document.getElementById('ProductVariantId');
    var addToCartButton = document.getElementById('AddToCartButton');
    var mainImage = document.getElementById('ProductMainImage');

    function getSelectedOptions() {
      var selected = [];
      document.querySelectorAll('.product__option-values').forEach(function (group) {
        var active = group.querySelector('.option-value--selected');
        selected[Number(group.dataset.optionPosition) - 1] = active ? active.dataset.value : null;
      });
      return selected;
    }

    function findMatchingVariant() {
      var selected = getSelectedOptions();
      return variants.find(function (variant) {
        return selected.every(function (value, index) {
          return variant['option' + (index + 1)] === value;
        });
      });
    }

    function updateForSelectedVariant() {
      var match = findMatchingVariant();
      if (!match) return;
      variantIdInput.value = match.id;
      addToCartButton.disabled = !match.available;
      addToCartButton.textContent = match.available ? 'Add to Cart' : 'Sold out';
    }

    document.querySelectorAll('.option-value').forEach(function (button) {
      button.addEventListener('click', function () {
        var group = button.closest('.product__option-values');
        group.querySelectorAll('.option-value').forEach(function (btn) {
          btn.classList.remove('option-value--selected');
        });
        button.classList.add('option-value--selected');
        updateForSelectedVariant();
      });
    });

    document.querySelectorAll('.product__thumbnail').forEach(function (thumb) {
      thumb.addEventListener('click', function () {
        mainImage.src = thumb.dataset.fullImage;
      });
    });

    var quantityInput = document.getElementById('QuantityInput');
    document.getElementById('QuantityMinus').addEventListener('click', function () {
      quantityInput.value = Math.max(1, Number(quantityInput.value) - 1);
    });
    document.getElementById('QuantityPlus').addEventListener('click', function () {
      quantityInput.value = Number(quantityInput.value) + 1;
    });

    document.querySelectorAll('.product__tab-button').forEach(function (tabButton) {
      tabButton.addEventListener('click', function () {
        document.querySelectorAll('.product__tab-button').forEach(function (btn) {
          btn.classList.remove('product__tab-button--active');
        });
        tabButton.classList.add('product__tab-button--active');

        document.querySelectorAll('.product__tab-panel').forEach(function (panel) {
          panel.hidden = panel.dataset.tabPanel !== tabButton.dataset.tab;
        });
      });
    });

    document.getElementById('ProductForm').addEventListener('submit', function (event) {
      event.preventDefault();
      fetch('/cart/add.js', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ id: variantIdInput.value, quantity: Number(quantityInput.value) })
      })
        .then(function (response) { return response.json(); })
        .then(function () { return fetch('/cart.js'); })
        .then(function (response) { return response.json(); })
        .then(function (cart) {
          var cartCount = document.querySelector('.site-header__cart-count');
          if (cartCount) {
            cartCount.textContent = cart.item_count;
          }
        });
    });
  })();
</script>

{% schema %}
{
  "name": "Main product",
  "settings": []
}
{% endschema %}
```

Notice the last part of this script. After adding the item to the cart with `/cart/add.js`, it immediately calls `/cart.js` to get the cart's current, real item count, and updates the small number badge on your header's cart icon directly, without reloading the page at all. This is the exact AJAX cart pattern you first saw in Step 09, now actually wired up and working.

3. Add all of the CSS for this sub-step, found in this sub-step's [`theme/assets/base.css`](./theme/assets/base.css) file, to the bottom of your own `base.css`.

**What you should see.** A real product page, with a working image gallery, a color and size picker that actually updates the price and availability when you click a different option, a quantity stepper, an Add to Cart button that updates your header's cart count without a page reload, working tabs, and a related products row showing real products from a collection you choose.

## Part 8: Pushing this to your Shopify store

Same habit as the last two sub-steps.

```bash
shopify theme push
```

Choose your existing unpublished theme again. In Admin, preview it, click through to a real product, and confirm everything works exactly the same as it did locally.

---

## Practice before the exercise

Open your browser's devtools, the same way you did back in Step 09, click on a different size or color, and watch the Network tab. You should see nothing happen yet, since changing an option alone does not talk to the server, it only updates which variant is currently selected on the page. Then click Add to Cart, and confirm you now see the `cart/add.js` request, the same one from Step 09, firing for real.

## The exercise for this sub-step

1. Add a real product with at least two options and several variants in Admin, including at least one variant that is out of stock.
2. Visit that product's page, select the out of stock combination, and confirm the Add to Cart button correctly changes to say "Sold out" and becomes disabled.
3. Add the two metafields from Step 08, `custom.material` and `custom.care_instructions`, to a product, and confirm they appear correctly inside the Product Details tab.
4. Set up a real collection for the "You might also like" section, and confirm it shows real, different products, not the product currently being viewed.
5. Run `shopify theme push`, and confirm the product page works correctly on your real, unpublished theme in Admin.

**When you are done, check your work here:** [solution.md](./solution.md)

A complete, working copy of the theme exactly as it should look at the end of this sub-step is included in the [`theme`](./theme) folder inside this same sub-step folder.

---

**Next sub-step:** [12d, The category page](../step12d_category_page)
