# Step 06: Solution and Answer Key

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

Just like Step 05, this is a hands on setup exercise, and not a puzzle with a single exact answer. Here is what doing it correctly looks like, along with an explanation of which file is actually responsible for the result you see.

## A checklist for success

- Three or four products exist inside Admin, and each one has a title, a price, at least one image, and the Online Store box checked under sales channels.
- At least one product has real variants, for example a Size option with the choices Small, Medium, and Large. You can check this under that product's Variants section.
- A manual collection exists, and it contains those products.
- That collection has been added to your main navigation menu, which you can do by clicking Online Store, then Navigation, inside Admin.
- Visiting the collection's page on your storefront preview shows a working product grid, with real titles, real images, and correctly formatted prices, and you did not need to write any code to make this happen.

## Which file is actually responsible for showing this

Inside Dawn, the chain of files responsible for this works like this.

First, the file called `templates/collection.json` lists the sections that appear on a collection page. This is usually something like a banner section, followed by a section that shows the grid of products.

Second, the section responsible for the product grid, usually named something close to `main-collection-product-grid.liquid`, is the file that actually contains a loop written using `{% for product in collection.products %}`. Inside that loop, it uses the exact same objects and filters you practiced in Steps 02 to 04, such as `product.title` and `product.price | money`.

Here is a short explanation of why this works for any collection you create. The section never mentions a specific product by name. It only ever says, loop over whatever is currently inside `collection.products`. Because of this, it automatically works correctly no matter which collection you are looking at, and no matter how many products that collection contains.

## If your collection page looks empty or looks wrong

If the product grid appears completely empty, this almost always means that the Online Store box was not checked as a sales channel on your products. Go back to each product in Admin, and check that box.

If your collection does not appear anywhere on your storefront, the page will usually still work if you visit its web address directly, but you will not be able to click your way to it from your store's menu until you add it under Online Store, then Navigation.

If your product's variants, such as its sizes, are not showing up as a dropdown menu, this is expected at this stage. Building the actual dropdown menu is more advanced code, and it is covered fully in Step 09. Admin alone does not produce that dropdown on its own.

**Next step:** [Step 07, Sections, blocks, and the Theme Editor](../step07_sections_and_blocks)
