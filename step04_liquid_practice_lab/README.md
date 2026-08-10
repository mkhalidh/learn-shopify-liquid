# Step 04: Liquid Practice Lab

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

**Time needed:** 2 to 3 hours
**What you need before this step:** [Step 03, Liquid basics, objects and filters](../step03_liquid_objects_and_filters)
**Next step:** [Step 05, A closer look at a theme's files](../step05_theme_anatomy)

---

## Why this lesson exists

Steps 02 and 03 taught you the building blocks of Liquid, such as variables, tags, objects, and filters, using small examples that were not connected to real data. Before you move on to building real parts of a theme, this lesson asks you to put everything together, using your own real store and real product information. There is nothing new to learn in this lesson. If Steps 02 and 03 made sense to you, this lesson should feel like practice, not like learning something brand new.

## Before you begin, make sure you have real products to work with

For this lesson to work, you need at least a few real products saved in your store. If you have not added any yet, please do the following first.

1. Log in to Admin.
2. Click on Products, then click Add product.
3. Give the product a title and a price, and click Save.
4. Repeat this two or three more times, so that you have at least three products in total.
5. For each product, make sure the box next to Online Store, under the heading Sales channels and apps, is checked. If it is not checked, the product will not appear on your storefront.

## How to try the code in this lesson

You will use the exact same method as before. Go to Admin, then Online Store, then Themes, then click Customize. Click on a section, click Add block, and choose Custom Liquid. If you need a full reminder of these steps, please look back at [Step 02](../step02_liquid_basics_variables_and_tags).

---

## The practice task

Please try the following task before moving on to the graded exercise below it.

1. Open the Custom Liquid block on your homepage, using the steps above.
2. Type the following code exactly as shown.

```liquid
{% for product in collections.all.products limit: 6 %}
  <div class="product-card">
    <h3>{{ product.title }}</h3>
    <p>{{ product.price | money }}</p>
    <p>{{ product.description | default: "No description yet." }}</p>

    {% unless product.available %}
      <span class="badge">Sold out</span>
    {% endunless %}
  </div>
{% else %}
  <p>No products yet, add some in Admin.</p>
{% endfor %}
```

3. Click Save.
4. Look at your storefront preview.

**What you should see.** You should see a small card for each of your real products, showing its real title, its real price formatted correctly with a dollar sign, and either its real description or the backup message. Any product that is marked as out of stock in Admin should also show a small label that says Sold out.

This code is deliberately the same shape as the practice tasks from Steps 02 and 03. The only difference is that every piece of information shown here is real information coming from your actual store, instead of something you typed in yourself.

---

## The exercise for this step

Follow these steps in order.

1. Keep the same code from the practice task above inside your Custom Liquid block.
2. Above the loop, add a line that shows how many products were found, using the `size` filter, for example a sentence like "Showing 6 of 12 products."
3. Save your work, and check your storefront preview. Confirm that the number shown matches the real number of products in your store.
4. In Admin, mark one of your products as out of stock. You can do this by opening that product, scrolling to the Inventory section, and setting its available quantity to 0, or by tracking inventory and setting it to not track stock while marking it unavailable, depending on how your store is set up. Save the product.
5. Go back to your storefront preview and refresh the page. Confirm that only this one product now shows the Sold out label, and that your other products do not show it.
6. Write one short sentence, in your own words, explaining why this code works correctly no matter how many products your store has, without you ever needing to change the code itself. This is the main idea of the entire course, so take a moment to make sure you can explain it clearly.

**When you are done, check your work here:** [solution.md](./solution.md)

---

**Next step:** [Step 05, A closer look at a theme's files](../step05_theme_anatomy)
