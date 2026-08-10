# Step 12d: Solution and Answer Key

The full, working code for this sub-step is saved inside the [`theme`](./theme) folder, right next to this file.

## A checklist for success

- `templates/collection.json` exists and lists a single `main-collection` section.
- The filter sidebar shows real filter groups pulled from `collection.filters`, not hardcoded values.
- Checking a filter and clicking Apply Filter narrows down the product grid, and adds the filter to the page's web address.
- The sort dropdown changes the order of products when changed.
- The product grid shows real products, with real prices, and a Sold out badge only on unavailable ones.
- Pagination appears once a collection has more than nine products, and correctly moves between pages.

## An example answer for the exercise's final question

Here is an example of a good explanation. "The filter sidebar loops over `collection.filters`, an object Shopify builds automatically from whatever real options and tags my products actually have. I never typed a specific filter value into the code, so this exact same file works correctly for any collection, showing whichever real filters make sense for that collection's real products."

## Common mistakes and how to fix them

**My sidebar shows no filters at all.** This usually means your products do not share a consistent option name, such as Size or Color, across enough products in that collection, or that filtering has not been enabled for your store. Check Admin's Search & Discovery settings, and make sure a few products in the collection share real, matching option values.

**Pagination never appears, even with many products.** Confirm you are actually looking at a collection with more than nine products, since `{% paginate collection.products by 9 %}` only creates extra pages once there are more items than that.

**Sorting does not seem to do anything.** Make sure your `<select>` element's `name` attribute is exactly `sort_by`, and that `onchange="this.form.submit()"` is present, so choosing a new option actually submits the form.

**Next sub-step:** [12e, The cart page](../step12e_cart_page)
