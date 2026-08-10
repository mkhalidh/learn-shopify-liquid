# Step 12c: Solution and Answer Key

The full, working code for this sub-step is saved inside the [`theme`](./theme) folder, right next to this file.

## A checklist for success

- `templates/product.json` lists two sections, `main-product` and a reused `product-grid`.
- The gallery shows a real main image and real thumbnails, and clicking a thumbnail swaps the main image.
- Selecting a different color or size updates the price and the Add to Cart button's availability, without reloading the page.
- Selecting an out of stock combination disables the Add to Cart button and changes its text to "Sold out."
- Clicking Add to Cart fires a real `cart/add.js` request, visible in devtools, and the header's cart count updates immediately afterward.
- The Product Details tab shows the real `custom.material` and `custom.care_instructions` metafields when they are set.
- The Reviews tab shows the honest placeholder message, not fake review data.
- The "You might also like" section shows real products from a real collection, using the same `product-grid` section file from Step 12b.

## What each new file you created is actually for, in one line each

- `templates/product.json`: tells Shopify which sections appear on a product page, and reuses the homepage's product grid section instead of duplicating it.
- `sections/main-product.liquid`: the real product page, gallery, variant picker, cart form, and tabs, all built from your store's actual product data.

## Common mistakes and how to fix them

**Selecting a variant does not change the price.** Check your browser's console for JavaScript errors. This usually means the option value on a button, `data-value`, does not exactly match the spelling and capitalization of the real option value in Admin.

**The Add to Cart button never becomes disabled, even for an out of stock combination.** Confirm that variant is actually marked as not available in Admin, under its inventory settings, not just given a low quantity while inventory tracking is off.

**My metafields do not show up in the Product Details tab.** Same gotcha as Step 08, check the exact namespace shown in Admin's Custom data screen matches `custom`.

**Next sub-step:** [12d, The category page](../step12d_category_page)
