# Step 06: The Admin Panel and How Data Reaches Your Code

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

**Time needed:** 3 hours
**What you need before this step:** [Step 05, A closer look at a theme's files](../step05_theme_anatomy)
**Next step:** [Step 07, Sections, blocks, and the Theme Editor](../step07_sections_and_blocks)

---

## The main idea

The Admin panel is where you create your store's data. Liquid is where that data automatically shows up, with no changes to your code needed at all, as long as you are using Shopify's standard objects, the ones you learned about in Step 03. This is the entire point of a content management system. Adding a new product should never require you to write or upload new code.

This is the lesson where the big idea from Step 01, that Shopify is the backend and you only build what is shown to the customer, stops being something you simply read about, and becomes something you watch happen with your own eyes, using your own store.

## Walking through Admin the way a real store owner would

### Adding a product, and what each field actually means

Log in to Admin, click Products, then click Add product. Here is what each field actually means, and why it matters to you as someone who writes the code that displays it.

| Field | What it means | Why it matters to you as a theme developer |
|---|---|---|
| **Title** | The product's name | This is available in your code as `product.title` |
| **Description** | Details and marketing text about the product | This is available as `product.description`. It is stored as HTML, not as plain text |
| **Media, meaning images** | Photos of the product | These are available as `product.images` and `product.featured_image` |
| **Pricing** | The price a customer pays | This is available as `product.price`. You should always show it using the `money` filter you learned in Step 03 |
| **Options and variants** | Choices such as size or color, and the exact combinations they create | These are available as `product.options` and `product.variants`. This is what powers a dropdown menu where a customer chooses a size. The full detail is covered in Step 09 |
| **Inventory** | How many are currently in stock | This feeds into `product.available`, which is the value your `if` and `else` logic checks |
| **Sales channels** | Where this product is allowed to be sold, such as your Online Store, or an in person point of sale system | If the Online Store box is not checked, the product will not appear on your storefront, no matter what your code does. This is a mistake that almost every beginner makes at least once |

### Collections, and the two different ways to group products

A manual collection is one where you personally choose each product, one at a time. This works well for something like a hand picked "New Arrivals" page.

An automated collection, sometimes called a smart collection, works differently. Instead of picking products one by one, you set a rule, for example, any product that has been given the tag "sale". Shopify then keeps this collection updated automatically as products are tagged or untagged, so you never need to remember to update it yourself.

Both types of collection appear inside your code in exactly the same way, as a `collection` object containing a list called `products`. The difference between the two types only matters inside Admin. It does not matter at all inside your code.

### Navigation menus

These are built inside Admin, by clicking Online Store, then Navigation. Whatever menu you build here, for example a menu with links to Home, Shop, and About, becomes available inside your theme as an object called `linklists`. Dawn's header section already knows how to show this menu correctly. You simply build the menu inside Admin, and it appears on your storefront with no changes to your code at all. This is the exact same pattern you have seen everywhere else in this lesson.

### Pages, blogs, and articles

These are simple types of content used for things that are not products, such as an About Us page, or a blog post. It is useful to know that these exist, but you do not need to master them specifically in order to build themes.

### What you can safely set aside for now

Customers, orders, and discounts matter a great deal for running a real store, but Shopify handles all of the underlying logic for these on its own servers. As a theme developer, you mostly only need to know that they exist. This course will not ask you to build any order processing logic yourself.

## A pattern worth remembering, since you will see it again in Step 08

```
You fill out a form inside Admin
   This writes a new row into Shopify's database
      The matching object inside your code updates automatically, such as product, collection, or linklists
         Your existing template code shows this new information, without you changing anything
```

The code you write only once keeps working correctly, even as the data behind it changes. You are never typing real data directly into your template files. You are always going through the objects that Shopify provides, and this is exactly why adding a tenth product to your store does not require you to touch a single Liquid file.

---

## Practice before the exercise

Follow these steps.

1. In Admin, click Products, then click Add product.
2. Give it a title, a price, and one image, then click Save.
3. Scroll down to the section called Sales channels and apps, and make sure the box next to Online Store is left unchecked.
4. Open your storefront preview, and confirm that this product truly does not appear anywhere.
5. Go back to Admin, open the same product, check the box next to Online Store, and click Save.
6. Go back to your storefront preview, refresh the page, and confirm that the product now appears.

Getting into the habit of checking this one setting will save you a lot of confusion later on.

## The exercise for this step

Follow these steps in order.

1. In Admin, create three or four products. Give at least one of them a real variant, such as an option for Size or Color. Add an image and a description to each one, and make sure the Online Store box is checked for all of them.
2. Create one manual collection, add all of these products to it, and then add this collection to your main navigation menu.
3. Without writing or changing a single line of code, open your storefront preview and visit that collection's page.
4. Look closely at what you see. The product grid, the prices, and the images should already be showing correctly, because Dawn's collection page template, and the sections inside it, already know how to loop over the list of products inside `collection.products`, using the same objects and filters you practiced in Steps 02 to 04.

**When you are done, check your work here:** [solution.md](./solution.md)

---

**Next step:** [Step 07, Sections, blocks, and the Theme Editor](../step07_sections_and_blocks)
