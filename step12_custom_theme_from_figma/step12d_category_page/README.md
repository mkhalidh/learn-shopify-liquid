# Step 12d: The Category Page

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

**Time needed:** 4 to 6 hours
**What you need before this step:** [Step 12c, The product page](../step12c_product_page), and [Step 09, Products, collections, the cart, and forms](../../step09_product_collection_cart)
**Next sub-step:** [12e, The cart page](../step12e_cart_page)

---

## What we are building, confirmed directly from the Figma file

The Category Page frame shows a breadcrumb, a page title such as "Casual," a filter sidebar with sections for Type, Price, Colors, Size, and Dress Style, a toolbar reading "Showing 1-10 of 100 Products" with a "Sort by" dropdown, a grid of nine products with the same card style you already built in Step 12b, and pagination buttons at the bottom.

Just like the last two sub-steps, the nine specific products, and their fake star ratings, shown in the design are not something we copy directly. This entire page is exactly what Step 09 was preparing you for. Remember the built in filter objects and the `{% paginate %}` tag mentioned there. This sub-step is where you actually build both, for real, for the first time.

## Part 1: Continue from your Step 12c theme

Copy your `figma-shop-theme` folder forward from Step 12c. This sub-step's [`theme`](./theme) folder has the complete, correct code.

## Part 2: A real collection to test against

You need a real collection in Admin with more than nine products in it, so you can actually see pagination working, and ideally a collection where your products have different prices and, if you want to test color filtering, a shared option named exactly "Color". Add more test products now if you need to.

## Part 3: The collection template

Just like `product.json` from Step 12c, a collection page needs a file with a specific, required name.

Inside `templates`, create a new file named `collection.json`, and put the following inside it.

```json
{
  "sections": {
    "main": { "type": "main-collection" }
  },
  "order": ["main"]
}
```

## Part 4: The breadcrumb, sidebar, and real filters

Confirmed from the file: a light sidebar with a "Filters" heading, then collapsible groups for Type, Price, Colors, Size, and Dress Style, followed by a solid black "Apply Filter" button.

Inside `sections`, create a new file named `main-collection.liquid`.

```liquid
<nav class="breadcrumb">
  <a href="/">Home</a>
  <span>/</span>
  <span>{{ collection.title }}</span>
</nav>

<div class="collection">
  <aside class="collection__sidebar">
    <p class="collection__sidebar-heading">Filters</p>

    <form id="FiltersForm">
      {% for filter in collection.filters %}
        <div class="filter-group">
          <p class="filter-group__heading">{{ filter.label }}</p>

          {% if filter.type == 'price_range' %}
            <div class="filter-price">
              <label>
                Min
                <input type="number" name="{{ filter.min_value.param_name }}" value="{{ filter.min_value.value }}" placeholder="{{ filter.range_min | money }}">
              </label>
              <label>
                Max
                <input type="number" name="{{ filter.max_value.param_name }}" value="{{ filter.max_value.value }}" placeholder="{{ filter.range_max | money }}">
              </label>
            </div>
          {% else %}
            <div class="filter-values {% if filter.label == 'Color' %}filter-values--swatches{% endif %}">
              {% for value in filter.values %}
                <label class="filter-value {% if filter.label == 'Color' %}filter-value--swatch{% endif %}" {% if filter.label == 'Color' %}style="background: {{ value.label | downcase }};"{% endif %}>
                  <input type="checkbox" name="{{ value.param_name }}" value="{{ value.value }}" {% if value.active %}checked{% endif %}>
                  {% unless filter.label == 'Color' %}{{ value.label }} ({{ value.count }}){% endunless %}
                </label>
              {% endfor %}
            </div>
          {% endif %}
        </div>
      {% endfor %}

      <button type="submit" class="filter-apply-button">Apply Filter</button>
    </form>
  </aside>
```

Notice this never once mentions "T-shirts" or "Shorts," the specific values shown in the Figma file. It loops over `collection.filters`, the exact built in object mentioned back in Step 09, which Shopify fills in automatically, based on the real options and tags your real products actually have. Every store's filter sidebar will look slightly different, automatically, without you ever touching this code again. Checking or unchecking a box, and clicking Apply Filter, submits this form, and Shopify itself handles narrowing down the results, using the web address's query string, no custom filtering logic required from you at all.

## Part 5: The toolbar, product grid, and real pagination

Confirmed from the file: a small line of text showing the current product count, a sort dropdown, then a grid of product cards, in the same card style from Step 12b, followed by numbered pagination buttons.

Continue the same file, directly after closing the `</aside>` tag.

```liquid
  <div class="collection__main">
    {% paginate collection.products by 9 %}
      <div class="collection__toolbar">
        <p>Showing {{ paginate.current_offset | plus: 1 }}-{{ paginate.current_offset | plus: paginate.page_size | at_most: paginate.items }} of {{ paginate.items }} Products</p>

        <form id="SortForm">
          <select name="sort_by" onchange="this.form.submit()">
            <option value="best-selling" {% if collection.sort_by == 'best-selling' %}selected{% endif %}>Sort by: Most Popular</option>
            <option value="price-ascending" {% if collection.sort_by == 'price-ascending' %}selected{% endif %}>Sort by: Price, low to high</option>
            <option value="price-descending" {% if collection.sort_by == 'price-descending' %}selected{% endif %}>Sort by: Price, high to low</option>
            <option value="created-descending" {% if collection.sort_by == 'created-descending' %}selected{% endif %}>Sort by: Newest</option>
          </select>
        </form>
      </div>

      <div class="collection__grid">
        {% for product in collection.products %}
          <a href="{{ product.url }}" class="product-card">
            <div class="product-card__image">
              {% if product.featured_image %}
                <img src="{{ product.featured_image | image_url: width: 400 }}" alt="{{ product.featured_image.alt | default: product.title }}" loading="lazy">
              {% endif %}
              {% unless product.available %}
                <span class="product-card__badge">Sold out</span>
              {% endunless %}
            </div>
            <p class="product-card__title">{{ product.title }}</p>
            <p class="product-card__price">
              {{ product.price | money }}
              {% if product.compare_at_price > product.price %}
                <span class="product-card__compare-price">{{ product.compare_at_price | money }}</span>
              {% endif %}
            </p>
          </a>
        {% else %}
          <p>No products match these filters yet.</p>
        {% endfor %}
      </div>

      {% if paginate.pages > 1 %}
        <nav class="pagination">
          {% if paginate.previous %}
            <a href="{{ paginate.previous.url }}" class="pagination__button">Previous</a>
          {% endif %}

          {% for part in paginate.parts %}
            {% if part.is_link %}
              <a href="{{ part.url }}" class="pagination__number">{{ part.title }}</a>
            {% else %}
              <span class="pagination__number pagination__number--active">{{ part.title }}</span>
            {% endif %}
          {% endfor %}

          {% if paginate.next %}
            <a href="{{ paginate.next.url }}" class="pagination__button">Next</a>
          {% endif %}
        </nav>
      {% endif %}
    {% endpaginate %}
  </div>
</div>

{% schema %}
{
  "name": "Main collection",
  "settings": []
}
{% endschema %}
```

Notice the product card markup here is intentionally identical to the one inside your `product-grid.liquid` section from Step 12b. We did not reuse that exact file this time, since this page's card sits inside a `{% paginate %}` block with its own filtering and sorting logic around it, which does not fit neatly into a section built to be dropped onto any page. Repeating a small, simple piece of markup like this is a completely reasonable trade off, real developers do this constantly, rather than forcing two genuinely different jobs to share one file just for the sake of it.

The `{% paginate collection.products by 9 %}` tag automatically splits your collection into pages of nine products each, matching the nine product grid from the Figma file, and gives you the `paginate` object, with real, accurate numbers for how many products exist and which page you are on, exactly as introduced back in Step 09.

3. Add all of the CSS for this sub-step, found in this sub-step's [`theme/assets/base.css`](./theme/assets/base.css) file, to the bottom of your own `base.css`.

**What you should see.** A real collection page, with a filter sidebar built entirely from your store's own real data, a working sort dropdown, a grid of real products, and working pagination once you have more than nine products in a collection.

## Part 6: Pushing this to your Shopify store

```bash
shopify theme push
```

Choose your existing unpublished theme again, and confirm a real collection page works correctly in Admin.

---

## Practice before the exercise

Visit a real collection page on your storefront preview, check one of the color or type filter checkboxes, and click Apply Filter. Look at your browser's address bar afterward. You should see the filter you chose added directly to the web address, as a query parameter, which is how Shopify remembers which filters are active without you writing any extra code to track that yourself.

## The exercise for this sub-step

1. Add enough products to one collection that it has more than nine items, and confirm the pagination controls appear and correctly move between pages.
2. Check a filter, click Apply Filter, and confirm the product grid correctly narrows down to only matching products.
3. Change the sort dropdown, and confirm the product order actually changes.
4. Write one sentence explaining, in your own words, why the filter sidebar never needed you to type out specific filter values like "T-shirts" or "Shorts" anywhere in your code.
5. Run `shopify theme push`, and confirm the category page works correctly on your real, unpublished theme in Admin.

**When you are done, check your work here:** [solution.md](./solution.md)

A complete, working copy of the theme exactly as it should look at the end of this sub-step is included in the [`theme`](./theme) folder inside this same sub-step folder.

---

**Next sub-step:** [12e, The cart page](../step12e_cart_page)
