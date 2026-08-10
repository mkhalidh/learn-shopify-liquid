# Step 04: Solution and Answer Key

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

## The full code for this exercise

```liquid
{% assign products = collections.all.products %}

<p>Showing {{ products | size }} of {{ products.size }} products</p>

{% for product in products limit: 6 %}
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

You may notice that `products | size` and `products.size` both appear here. Both of these do exactly the same thing in this case, so either one is a correct way to count the products.

## Step by step instructions to try this yourself

1. Log in to Admin, click Online Store, click Themes, and click Customize.
2. Open your Custom Liquid block from earlier in this lesson.
3. Paste in the full code shown above.
4. Click Save, then view your storefront preview.
5. In a separate tab, open Admin, open one of your products, and mark it as unavailable or out of stock.
6. Save that product, then return to your storefront preview and refresh the page.

## What you should see on the screen

You should see a sentence near the top that correctly counts your products, for example "Showing 6 of 4 products" if you have four products in total. Below that, you should see one card for each product, showing its real title, its real price, and its real description or the backup message. Only the product you marked as unavailable should show the Sold out label.

## An example answer for the final question

Here is an example of a good explanation. "This code never mentions a specific product by name. It only ever says, look inside collections.all.products and loop over whatever is currently there. Because of this, if I add a tenth product in Admin tomorrow, this exact same code will automatically show it too, without me changing a single line."

## If something did not work correctly

If your page appeared completely empty, the most likely reason is that none of your products have the Online Store box checked under Sales channels and apps. Go back to each product in Admin and check that box.

If the Sold out label appeared on every single product, even ones that should be in stock, check how you are marking a product as unavailable in Admin. Different inventory settings can behave slightly differently, so make sure the product's inventory is actually set to show as unavailable, not simply set to a low number while still tracking stock.

**Next step:** [Step 05, A closer look at a theme's files](../step05_theme_anatomy)
