# Step 12b: Solution and Answer Key

Like Step 12a, this is a hands on build, so the full, correct code lives in this sub-step's [`theme`](./theme) folder, ready to compare against your own work at any point.

## A checklist for success

- `templates/index.json` lists all six sections, in order: hero, brand strip, new arrivals, top selling, category grid, and testimonials.
- The Hero section shows the real heading, body text, button, and three stats, and adding a fourth stat block through the Theme Editor works without any code changes.
- The brand strip shows five logos of your own choosing, not the real trademarked brand logos from the Figma file.
- Both New Arrivals and Top Selling use the same `product-grid.liquid` file, each pointed at a different real collection, showing real product titles, real formatted prices, and a Sold out label only on unavailable products.
- The category grid shows four tiles in an uneven layout, two small, two wide, matching the real Figma bento layout.
- The testimonials section shows real cards with stars, a name, an optional verified badge, and a quote.
- Running `shopify theme push` again, into your same existing unpublished theme from Step 12a, updates its live preview in Admin to show the complete, real homepage.

## What each new file you created is actually for, in one line each

- `sections/hero.liquid`: the top banner, with a real heading, body text, button, and reusable stat blocks.
- `sections/brand-strip.liquid`: a strip of logo images a store owner uploads themselves, standing in for the trademarked logos shown in the Figma file.
- `sections/product-grid.liquid`: one reusable section, used twice, that loops over a real Shopify collection instead of hardcoded products.
- `sections/category-grid.liquid`: the bento style category tiles, sized small or wide per block.
- `sections/testimonials.liquid`: real customer quote cards, built from blocks, not the fake reviews shown in the design file.

## An example answer for the final question

Here is an example of a good explanation. "The product grid section never types out a specific product's name or price. It only ever loops over whichever collection a store owner picks in its settings. This means the exact same section works for any store, selling any products, and keeps working correctly forever as products are added, removed, or go out of stock, without anyone ever needing to edit this file again."

## Common mistakes and how to fix them

**My product grid shows nothing at all.** Open the section's settings in the Theme Editor, and confirm a real collection has actually been chosen in the Collection setting. An empty collection setting has nothing to loop over.

**The category grid tiles are all the same size.** Check that two of your four blocks have their Tile size setting set to Wide, not Small, and that your CSS includes the `.category-tile--wide { grid-column: span 2; }` rule.

**My hero stats do not update when I add a new block.** Make sure you are reading `block.settings.number` and `block.settings.label` inside the `{% for block in section.blocks %}` loop, not a hardcoded value copied from an earlier block.

**Next sub-step:** [12c, The product page](../step12c_product_page)
