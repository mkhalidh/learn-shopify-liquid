# Step 12b: The Homepage

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

**Time needed:** 5 to 7 hours
**What you need before this step:** [Step 12a, A blank theme, and the shared layout](../step12a_setup_and_layout)
**Next sub-step:** [12c, The product page](../step12c_product_page)

---

## What we are building in this sub-step

The Homepage frame in the Figma file is made of six real sections, stacked on top of each other. Every single value below, the exact text, colors, sizes, and spacing, was confirmed directly from the real design file, using the Figma tools connected to this course, not guessed from a screenshot.

1. **Hero** — a big heading, a short paragraph, a button, and three stats, next to a photo.
2. **Brand strip** — a dark band showing partner brand logos.
3. **New Arrivals** — a grid of products.
4. **Top Selling** — a second grid of products, in the same card style.
5. **Browse by Dress Style** — four category tiles in an uneven, bento style grid.
6. **Our Happy Customers** — a row of testimonial cards.

## Part 1: Continue from your Step 12a theme

Copy your entire `figma-shop-theme` folder from Step 12a, so you keep the header, footer, and layout you already built, and keep working inside that same copy for this sub-step. If you want to compare against a known-working version at any point, this sub-step's own [`theme`](./theme) folder contains the complete, correct code, picking up exactly where 12a left off.

## Part 2: Telling Shopify which sections belong on the homepage

Open `templates/index.json`, and replace its contents with the following. This is the exact same idea from Step 05, a template is simply an ordered list of which sections appear on a page.

```json
{
  "sections": {
    "hero": { "type": "hero" },
    "brand_strip": { "type": "brand-strip" },
    "new_arrivals": {
      "type": "product-grid",
      "settings": { "heading": "NEW ARRIVALS" }
    },
    "top_selling": {
      "type": "product-grid",
      "settings": { "heading": "TOP SELLING" }
    },
    "category_grid": { "type": "category-grid" },
    "testimonials": { "type": "testimonials" }
  },
  "order": ["hero", "brand_strip", "new_arrivals", "top_selling", "category_grid", "testimonials"]
}
```

Notice that `new_arrivals` and `top_selling` both use the same section type, `product-grid`. We are going to build that one section so it can be reused twice, with a different heading each time, instead of writing two separate, nearly identical files. You can also delete your `sections/placeholder.liquid` file now, we no longer need it.

## Part 3: The hero section

Confirmed directly from the file: the heading reads "Find clothes that matches your style," the body text is "Browse through our diverse range of meticulously crafted garments, designed to bring out your individuality and cater to your sense of style," the button says "Shop Now," and there are exactly three stats: **200+ International Brands**, **2,000+ High-Quality Products**, and **30,000+ Happy Customers**. The button is a solid black pill, and the stat numbers are bold, 40px, with a thin vertical line separating each one.

1. Inside `sections`, create a new file named `hero.liquid`, and put the following inside it.

```liquid
<section class="hero">
  <div class="hero__text">
    <h1 class="hero__heading">{{ section.settings.heading }}</h1>
    <p class="hero__body">{{ section.settings.body }}</p>
    <a href="{{ section.settings.button_link }}" class="hero__button">{{ section.settings.button_label }}</a>

    <div class="hero__stats">
      {% for block in section.blocks %}
        <div class="hero__stat" {{ block.shopify_attributes }}>
          <span class="hero__stat-number">{{ block.settings.number }}</span>
          <span class="hero__stat-label">{{ block.settings.label }}</span>
        </div>
      {% endfor %}
    </div>
  </div>

  <div class="hero__image">
    {% if section.settings.image %}
      <img
        src="{{ section.settings.image | image_url: width: 800 }}"
        alt="{{ section.settings.image_alt | default: section.settings.heading }}"
        loading="eager"
      >
    {% endif %}
  </div>
</section>

{% schema %}
{
  "name": "Hero",
  "settings": [
    { "type": "text", "id": "heading", "label": "Heading", "default": "Find clothes that matches your style" },
    { "type": "textarea", "id": "body", "label": "Body text", "default": "Browse through our diverse range of meticulously crafted garments, designed to bring out your individuality and cater to your sense of style." },
    { "type": "text", "id": "button_label", "label": "Button label", "default": "Shop Now" },
    { "type": "url", "id": "button_link", "label": "Button link" },
    { "type": "image_picker", "id": "image", "label": "Hero image" },
    { "type": "text", "id": "image_alt", "label": "Image description, for accessibility and search engines" }
  ],
  "blocks": [
    {
      "type": "stat",
      "name": "Stat",
      "settings": [
        { "type": "text", "id": "number", "label": "Number", "default": "200+" },
        { "type": "text", "id": "label", "label": "Label", "default": "International Brands" }
      ]
    }
  ],
  "presets": [
    {
      "name": "Hero",
      "blocks": [
        { "type": "stat", "settings": { "number": "200+", "label": "International Brands" } },
        { "type": "stat", "settings": { "number": "2,000+", "label": "High-Quality Products" } },
        { "type": "stat", "settings": { "number": "30,000+", "label": "Happy Customers" } }
      ]
    }
  ]
}
{% endschema %}
```

We are still using `loading="eager"` on the hero image, and the image's alt text is still its own setting, exactly the reasoning from earlier steps. The three stats are blocks, exactly like Step 07, so a store owner can add, remove, or reword them without touching code.

2. In the Theme Editor, add the Hero section using its preset, upload the photo you exported from Figma, and fill in the button link.

**What you should see.** A hero matching the real design, heading, paragraph, button, and three stats with dividers between them.

## Part 4: The brand strip, and a real lesson about trademarks

The Figma file's brand strip shows real, recognizable logos, Versace, Zara, Gucci, Prada, and Calvin Klein. Here is an important, very real thing to understand before you build this. **Those are registered trademarks belonging to those companies.** A designer might drop them into a mockup to communicate a feeling, "premium, well known brands," but you cannot legally publish someone else's trademarked logo on a real, live store you do not have permission from them to use.

The professional move here is exactly the same idea as the font substitution in Step 12a: build the section so it works with **whatever logos a store owner actually has the rights to use**, such as their own real supplier or partner brands, instead of hardcoding these specific ones.

1. Inside `sections`, create a new file named `brand-strip.liquid`, and put the following inside it.

```liquid
<div class="brand-strip">
  {% for block in section.blocks %}
    {% if block.settings.logo %}
      <img
        src="{{ block.settings.logo | image_url: width: 200 }}"
        alt="{{ block.settings.name | default: 'Brand logo' }}"
        class="brand-strip__logo"
        loading="lazy"
        {{ block.shopify_attributes }}
      >
    {% endif %}
  {% endfor %}
</div>

{% schema %}
{
  "name": "Brand strip",
  "blocks": [
    {
      "type": "logo",
      "name": "Logo",
      "settings": [
        { "type": "image_picker", "id": "logo", "label": "Logo image" },
        { "type": "text", "id": "name", "label": "Brand name, for accessibility" }
      ]
    }
  ],
  "presets": [
    {
      "name": "Brand strip",
      "blocks": [
        { "type": "logo" }, { "type": "logo" }, { "type": "logo" }, { "type": "logo" }, { "type": "logo" }
      ]
    }
  ]
}
{% endschema %}
```

2. Add this section to your homepage, and for now, upload five placeholder logo images of your own, or your own practice brand's logo repeated, purely to see the layout working. On a real client project, you would upload whichever real, licensed logos the client gives you permission to use.

**What you should see.** A dark band across the page with your logos shown in white, evenly spaced.

## Part 5: The product grid, built the real, dynamic way

This is the most important section in this sub-step, and the one where the Figma file is the least useful, on purpose.

The Figma file shows four specific, made up products, "T-Shirt With Tape Details" for $120, and so on, with star ratings underneath each one. **We are not copying those exact fake products or fake ratings into our code.** Two real reasons why.

First, a real store's product grid needs to show whichever real products actually exist in that store's Admin, the same reasoning from Step 04 and Step 06, not four names typed directly into a Liquid file. Second, those star ratings in the Figma file are entirely made up, and displaying fake review numbers to real customers is both dishonest and, in many places, against consumer protection law. A real store either uses a genuine reviews app, connected to real customer reviews, or does not show a rating at all until it has real ones.

So instead, we build one **dynamic** product grid section, using a real Shopify collection, and use it twice, once for New Arrivals and once for Top Selling, each pointed at a different real collection.

1. Inside `sections`, create a new file named `product-grid.liquid`, and put the following inside it.

```liquid
<section class="product-grid">
  <h2 class="product-grid__heading">{{ section.settings.heading }}</h2>

  <div class="product-grid__items">
    {% assign products = section.settings.collection.products %}
    {% for product in products limit: section.settings.products_to_show %}
      <a href="{{ product.url }}" class="product-card">
        <div class="product-card__image">
          {% if product.featured_image %}
            <img
              src="{{ product.featured_image | image_url: width: 400 }}"
              alt="{{ product.featured_image.alt | default: product.title }}"
              loading="lazy"
            >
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
      <p>No products in this collection yet.</p>
    {% endfor %}
  </div>

  {% if section.settings.view_all_link != blank %}
    <a href="{{ section.settings.view_all_link }}" class="product-grid__view-all">View All</a>
  {% endif %}
</section>

{% schema %}
{
  "name": "Product grid",
  "settings": [
    { "type": "text", "id": "heading", "label": "Heading", "default": "NEW ARRIVALS" },
    { "type": "collection", "id": "collection", "label": "Collection" },
    { "type": "range", "id": "products_to_show", "label": "Products to show", "min": 2, "max": 12, "step": 1, "default": 4 },
    { "type": "url", "id": "view_all_link", "label": "View all link" }
  ],
  "presets": [
    { "name": "Product grid" }
  ]
}
{% endschema %}
```

Notice `{ "type": "collection", "id": "collection" }`. This is a setting type you have not used before, it shows the store owner a picker listing their real collections, and gives you back that whole collection object, exactly like the `collection` object from Step 03, just chosen through a setting instead of the URL.

2. In Admin, create two real collections, if you have not already, one that could act as your New Arrivals and one as your Top Selling, each containing a few real products.
3. In the Theme Editor, add this section twice, once configured with the New Arrivals heading and collection, and once with Top Selling.

**What you should see.** Two product grids, each showing your own real products, real prices formatted with the `money` filter, and a Sold out label on anything you mark unavailable, matching the card look from the Figma file, rounded corners and all, but with zero fake data anywhere.

## Part 6: The category grid, matching the exact bento layout

The "Browse by Dress Style" section is a light gray, rounded panel containing four tiles in an uneven grid, Casual and Gym are small squares, Formal and Party are wide rectangles, confirmed directly from the real file's layout.

1. Inside `sections`, create a new file named `category-grid.liquid`, and put the following inside it.

```liquid
<section class="category-grid">
  <h2 class="category-grid__heading">{{ section.settings.heading }}</h2>

  <div class="category-grid__tiles">
    {% for block in section.blocks %}
      <a href="{{ block.settings.link }}" class="category-tile category-tile--{{ block.settings.size }}" {{ block.shopify_attributes }}>
        {% if block.settings.image %}
          <img src="{{ block.settings.image | image_url: width: 700 }}" alt="{{ block.settings.label }}" loading="lazy">
        {% endif %}
        <span class="category-tile__label">{{ block.settings.label }}</span>
      </a>
    {% endfor %}
  </div>
</section>

{% schema %}
{
  "name": "Category grid",
  "settings": [
    { "type": "text", "id": "heading", "label": "Heading", "default": "BROWSE BY DRESS STYLE" }
  ],
  "blocks": [
    {
      "type": "tile",
      "name": "Category tile",
      "settings": [
        { "type": "text", "id": "label", "label": "Label", "default": "Casual" },
        { "type": "image_picker", "id": "image", "label": "Image" },
        { "type": "url", "id": "link", "label": "Link" },
        { "type": "select", "id": "size", "label": "Tile size", "options": [
          { "value": "small", "label": "Small" },
          { "value": "wide", "label": "Wide" }
        ], "default": "small" }
      ]
    }
  ],
  "presets": [
    {
      "name": "Category grid",
      "blocks": [
        { "type": "tile", "settings": { "label": "Casual", "size": "small" } },
        { "type": "tile", "settings": { "label": "Formal", "size": "wide" } },
        { "type": "tile", "settings": { "label": "Party", "size": "wide" } },
        { "type": "tile", "settings": { "label": "Gym", "size": "small" } }
      ]
    }
  ]
}
{% endschema %}
```

Each block has a `size` setting, either small or wide. In your CSS, a wide tile spans two grid columns instead of one, `grid-column: span 2`, which is how a three column grid produces this uneven, bento style layout without hardcoding four fixed positions.

2. Add this section, and upload one image per tile. You can export placeholder images from Figma the same way you exported the hero photo back in Step 12a's planning, or use your own.

**What you should see.** A rounded, light gray panel containing four image tiles, two small and two wide, each with a bold label in the top left corner.

## Part 7: The testimonials section

Confirmed from the file: each testimonial card has a row of star icons, a customer name with a small green verified checkmark, and a quote, inside a card with a thin, light border and rounded corners.

1. Inside `sections`, create a new file named `testimonials.liquid`, and put the following inside it.

```liquid
<section class="testimonials">
  <h2 class="testimonials__heading">{{ section.settings.heading }}</h2>

  <div class="testimonials__cards">
    {% for block in section.blocks %}
      <div class="testimonial-card" {{ block.shopify_attributes }}>
        <div class="testimonial-card__stars">
          {% for i in (1..5) %}
            {% if i <= block.settings.rating %}★{% else %}☆{% endif %}
          {% endfor %}
        </div>
        <p class="testimonial-card__name">
          {{ block.settings.name }}
          {% if block.settings.verified %}<span class="testimonial-card__verified" title="Verified buyer">✓</span>{% endif %}
        </p>
        <p class="testimonial-card__quote">&ldquo;{{ block.settings.quote }}&rdquo;</p>
      </div>
    {% endfor %}
  </div>
</section>

{% schema %}
{
  "name": "Testimonials",
  "settings": [
    { "type": "text", "id": "heading", "label": "Heading", "default": "OUR HAPPY CUSTOMERS" }
  ],
  "blocks": [
    {
      "type": "testimonial",
      "name": "Testimonial",
      "settings": [
        { "type": "text", "id": "name", "label": "Customer name", "default": "Sarah M." },
        { "type": "range", "id": "rating", "label": "Rating out of 5", "min": 1, "max": 5, "step": 1, "default": 5 },
        { "type": "checkbox", "id": "verified", "label": "Show verified badge", "default": true },
        { "type": "textarea", "id": "quote", "label": "Quote", "default": "I'm blown away by the quality and style of the clothes I received." }
      ]
    }
  ],
  "presets": [
    { "name": "Testimonials", "blocks": [{ "type": "testimonial" }, { "type": "testimonial" }, { "type": "testimonial" }] }
  ]
}
{% endschema %}
```

Unlike the fake product ratings from Part 5, real customer testimonials that a store owner has actually collected, and typed in themselves, are completely fine to publish, since they are genuine. The rule from Part 5 is about not inventing fake reviews yourself, not about testimonials in general.

2. Add this section, and fill in three real or placeholder testimonials to test it.

**What you should see.** A row of cards, each with stars, a name with a small verified badge, and a quote, matching the real design.

3. Add all of the CSS for this sub-step to the bottom of your `base.css` file. The full, exact styling for every section above is available in this sub-step's [`theme/assets/base.css`](./theme/assets/base.css) file, so you can copy it directly or use it to check your own.

## Part 8: Pushing your updated homepage to Shopify

You already did this once at the end of Step 12a, and the habit continues here. Now that the homepage is real, push this progress up to the same unpublished theme in Admin, so it reflects your finished work, not just the empty placeholder from before.

1. Make sure `shopify theme dev` is stopped, the same way as before, by pressing Ctrl and C in that terminal.
2. Run the same command again.

```bash
shopify theme push
```

3. This time, when asked which theme to push to, choose the existing unpublished theme you created in Step 12a, instead of creating a brand new one, so this stays one continuous project instead of scattering across several separate theme entries in Admin.

**What you should see.** Back in Admin, under Online Store, then Themes, previewing your unpublished theme now shows the full homepage, hero, brand strip, both product grids, the category bento grid, and testimonials, exactly as it appears in your local preview.

---

## The exercise for this sub-step

1. Compare your finished homepage, section by section, against the real Homepage frame in Figma, using the Inspect panel to confirm spacing and colors you are unsure about.
2. Add a fourth stat block to your Hero section through the Theme Editor, without touching any code, and confirm it appears correctly, proving the block is genuinely reusable.
3. Mark one product in your New Arrivals collection as unavailable, and confirm only that product shows the Sold out label.
4. Write one sentence explaining, in your own words, why the product grid section does not contain any hardcoded product names, and why that matters for a real store.
5. Run `shopify theme push` again, pushing to your same existing unpublished theme, and confirm the live preview in Admin now shows your complete homepage.

**When you are done, check your work here:** [solution.md](./solution.md)

A complete, working copy of the theme exactly as it should look at the end of this sub-step is included in the [`theme`](./theme) folder inside this same sub-step folder.

---

**Next sub-step:** [12c, The product page](../step12c_product_page)
