# Step 03: Liquid Basics, Objects and Filters

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

**Time needed:** 2 to 3 hours
**What you need before this step:** [Step 02, Liquid basics, variables and tags](../step02_liquid_basics_variables_and_tags)
**Next step:** [Step 04, Liquid practice lab](../step04_liquid_practice_lab)

---

In Step 02, every variable was something you made up yourself. In this lesson, we introduce objects, which are variables that Shopify fills in for you automatically, using your store's real information. This is the point where Liquid stops feeling like a small practice exercise, and starts feeling truly connected to your actual store.

## A quick reminder on how to try this code

You will keep using the same Custom Liquid block from Step 02 to try the examples in this lesson. If you need a full reminder of how to open it, please look back at the section called "How to try the code in this lesson for yourself" inside [Step 02](../step02_liquid_basics_variables_and_tags). In short, you go to Online Store, then Themes, then Customize, then click a section, click Add block, and choose Custom Liquid.

## What is an object, explained simply

Remember from Step 01 that Shopify collects real information, such as a product's title and price, before your code even starts running, and then hands that information to you. This information arrives inside something called an object. You can think of an object as a folder that has already been filled in for you, with different labeled sections inside it that you can open one at a time.

For example, on a product page, Shopify automatically gives you an object called `product`. This object is a folder that contains that product's title, price, pictures, description, and more, already filled in with real information.

## Reading information out of an object, using a dot

You open a labeled section of the folder by using a dot.

```liquid
{{ product.title }}
{{ product.price }}
```

Some sections are folders themselves, which is called a nested object. In that case, you simply keep adding more dots to go deeper.

```liquid
{{ product.featured_image.url }}
```

You can read this as, open the `product` folder, then open its `featured_image` section, then open its `url` label.

## The objects you will use the most

| Object | What real information it holds | Where it is available |
|---|---|---|
| `product` | The title, price, pictures, description, and options of one product | On product pages |
| `collection` | A group of products, along with the collection's own title and description | On collection pages |
| `cart` | Everything that is currently inside the shopper's cart | On every page |
| `shop` | Store wide information, such as the store's name, currency, and web address | On every page |
| `customer` | Information about the customer who is currently logged in, if any | On every page |

It is important to know that an object is only filled with real information on the pages where it makes sense to use it. The `product` object only exists on a product page, since there is no single product to fill it with anywhere else. You will see this happen for real, using your own store, in Step 06.

**Try this now.** For this one, you need to be looking at an actual product page inside the Theme Editor, not the homepage. Here is how to switch to one.

1. Open the Theme Editor, the same way you did in Step 02.
2. Near the top of the screen, click on the small dropdown that currently says Home page.
3. A list of page types will appear, such as Home page, Products, Collections, Cart, and more. Click on Products.
4. Pick any one product from the list, for example the default product your store came with. The Theme Editor will now show that product's page instead of your homepage.

![The page switcher dropdown in the Theme Editor, open and showing Home page, Products, Collections, and other page types to choose from](./images/switch-to-product-page.png)

5. Now click on a section on this product page, click Add block, and search for Custom Liquid, the same way you did in Step 02.

![The Add block search box while viewing a product page, showing Custom Liquid found by typing cust](./images/add-block-search-on-product-page.png)

6. In the Liquid code box, type the following line, then save.

```liquid
{{ product.title }}
{{ product.price }}
```

![The Custom Liquid code box on a product page with product.title and product.price typed in](./images/product-title-price-code-result.png)

**What you should see.** You should see the real title and the real price of that specific product printed on the page. The price will show as a plain number, such as `1000`, not as a nicely formatted price like $10.00. That is expected here too. We have not used the `money` filter yet, that comes up next, and it is exactly what fixes this.

If you place this same block on your homepage instead, it may print nothing at all, since there is no `product` object available there. This is expected, and it is exactly the point being explained above.

---

## What is a filter, explained simply

A filter takes a value and changes it in some way, similar to how a photo filter changes the look of a picture. You attach a filter to a value by using a straight line symbol, called a pipe, which looks like this, `|`, placed right after the value.

```liquid
{{ product.title | upcase }}
```

You can read this as, take the product's title, and then run it through the `upcase` filter, which turns it into all capital letters.

You can also chain more than one filter together. When you do this, they run in order, from left to right.

```liquid
{{ product.title | upcase | truncate: 10 }}
```

This means, first make it all capital letters, and then cut it down to 10 characters.

## The filters you should learn first

| Filter | Example | What it does, explained simply |
|---|---|---|
| `money` | `{{ product.price \| money }}` | Turns a plain number into a properly formatted price, such as $12.00. You should always use this filter when showing a price, and never show the raw number by itself. |
| `upcase`, `downcase`, `capitalize` | `{{ product.title \| upcase }}` | Changes how text is written using capital and lowercase letters. |
| `truncate` | `{{ product.title \| truncate: 20 }}` | Cuts text short if it is too long, so it does not break the look of your page. |
| `default` | `{{ product.description \| default: "No description yet" }}` | Shows a backup message if the real value is empty. |
| `size` | `{{ collection.products \| size }}` | Counts how many items are inside a list. |
| `split` | `{{ "a, b, c" \| split: ", " }}` | Turns one piece of text into a list, as you saw in Step 02. |

If you ever need a filter that is not listed here, you can find the full list on the official page, [shopify.dev filters list](https://shopify.dev/docs/api/liquid/filters).

**Try this now.** Type the following into your Custom Liquid block, then save.

```liquid
{% assign title = "the blue mug" %}
<p>{{ title | capitalize }}</p>
```

**What you should see.** You should see the sentence "The blue mug" on the page. Notice that only the very first letter of the whole sentence becomes a capital letter, not the first letter of every word.

---

## Putting objects and filters together

This next example is a combination you will end up writing very often as a real theme developer.

```liquid
<h2>{{ product.title }}</h2>
<p>{{ product.price | money }}</p>
<p>{{ product.description | default: "No description available." }}</p>

{% if product.available %}
  <p>In stock</p>
{% else %}
  <p>Sold out</p>
{% endif %}
```

Notice that this example uses the `if` and `else` tags from Step 02, together with the `product` object and the `money` and `default` filters from this step. This is exactly the kind of code you will be writing for real once you reach Step 07.

**Try this now.** While viewing an actual product page on your storefront, type the code above into your Custom Liquid block, then save.

**What you should see.** You should see the product's real title as a heading, its price formatted correctly with a dollar sign, its description or the backup message if it has no description, and either the words "In stock" or "Sold out" depending on whether that product has any stock available.

## A note about testing the money filter

The `money` filter formats a number the exact way your specific store is set up, such as its currency symbol. It reads this setting from the `shop` object behind the scenes. Because of this, it will only work correctly while you are viewing it through your real storefront preview, connected to your real store. It will not work if you try to test it somewhere disconnected from your store.

---

## The exercise for this step

You will still be using fake or made up information for this exercise, since we are only practicing the syntax for now. Real store information will be used starting in Step 06.

Follow these steps in order.

1. Open the Custom Liquid block on your homepage, in the same way as before.
2. Create a variable that represents a product's price as a plain number, for example the number 1999, which represents 19 dollars and 99 cents, since Shopify stores prices this way.
3. Print that price correctly formatted, using the `money` filter.
4. Create a second variable that holds an empty piece of text, written as `""`, to represent a missing product description. Print it using the `default` filter, along with a friendly backup message.
5. Create a third variable that holds a lowercase product title, and print it using the `capitalize` filter.
6. Create a fourth variable that holds a list of three made up product titles, using `split`, the same way you did in Step 02. Print how many items are in that list, using the `size` filter.
7. Save your work, and check the result on your storefront preview.

**When you are done, check your work here:** [solution.md](./solution.md)

---

**Next step:** [Step 04, Liquid practice lab](../step04_liquid_practice_lab)
