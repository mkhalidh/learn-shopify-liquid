# Step 12a: Solution and Answer Key

This sub-step is a hands on build, not a puzzle with one exact answer, since the exact colors and spacing depend on what you personally measured inside Figma. The full, working code for this sub-step is saved inside the [`theme`](./theme) folder, right next to this file, so you can open it and compare directly against your own work at any time.

## A checklist for success

- Your `figma-shop-theme` folder has all seven required folders: `layout`, `templates`, `sections`, `snippets`, `assets`, `config`, and `locales`.
- Running `shopify theme dev` inside that folder connects successfully to your development store.
- `layout/theme.liquid` includes `{{ content_for_header }}` inside the `<head>` tag, `{{ content_for_layout }}` inside the `<body>` tag, and the two Fontshare `<link>` tags for Satoshi and Clash Display.
- A thin announcement bar appears above the header, showing the real message from the design.
- A header appears on every page, showing your store's name in the bold display font, a real navigation menu pulled from Admin with the links Shop, On Sale, New Arrivals, and Brands, a rounded search bar, and account and cart icons.
- A footer appears on every page, with a working newsletter signup form matching the real heading text, a logo and tagline with social icons, four real link columns pulled from four real menus in Admin, payment badges, and a copyright line.
- Adding a product to your cart updates the small number badge on the cart icon, without you needing to write any extra code for that part, since `cart.item_count` updates automatically.
- Running `shopify theme push` creates a new, unpublished theme visible in Admin, under Online Store, then Themes, and previewing it shows the real, working header and footer, not just your local `theme dev` session.

## What each file you created is actually for, in one line each

- `config/settings_schema.json`: identifies your theme to Shopify, and is where theme wide settings would live if you added any.
- `locales/en.default.json`: holds translated text, required for a theme to be valid, even left empty here.
- `templates/index.json`: tells Shopify which sections appear on the homepage, and in what order.
- `sections/placeholder.liquid`: a temporary stand in section, deleted once the real homepage exists in sub-step 12b.
- `layout/theme.liquid`: the shared frame around every page, header, footer, and the required Shopify tracking code.
- `sections/header.liquid` and `sections/footer.liquid`: the real, reusable navigation and footer, built from real settings and blocks.
- `assets/base.css`: every visual style for the theme so far, loaded once from `theme.liquid`.

## Common mistakes and how to fix them

**My page is completely blank, with an error instead of the placeholder message.** This almost always means one of the required files is missing or misspelled, most often `config/settings_schema.json` or `templates/index.json`. Check the exact file names and folder names again, spelling and capitalization both matter.

**Running `shopify theme push` shows an error naming `theme_documentation_url` as required.** This means your `theme_info` entry is missing the `theme_documentation_url` and `theme_support_url` fields shown in Part 3. Both need to be present, even if, like in this project, they simply point back to your own repository rather than a real published theme's documentation.

**My fonts still look like the browser default, not Clash Display or Satoshi.** Double check the two `<link>` tags from Fontshare are inside `<head>`, above where `base.css` loads, and that the font family names in your CSS exactly match what Fontshare's embed code uses, usually `'Satoshi'` and `'Clash Display'`.

**My header shows no navigation links at all.** This means the linklist named in your header's `menu` setting does not exist in Admin yet. Go to Online Store, then Navigation, and confirm a menu with the handle `main-menu` exists, which is what a menu named exactly "Main menu" automatically becomes, and that it has the four real links from Part 7.

**My footer columns are empty.** Each footer column block needs its own menu assigned to it inside the Theme Editor. Creating the four menus in Admin, Company, Help, FAQ, and Resources, is not enough on its own, you also need to open each block's settings and pick the matching menu from the dropdown.

**The newsletter form does not seem to do anything when I submit it.** Make sure you are testing this on your real storefront preview, connected to your actual store, not a disconnected file. The `{% form 'customer' %}` tag needs a real Shopify session behind it to work.

**My CSS changes are not showing up.** Confirm `layout/theme.liquid` correctly links to `base.css` using `{{ 'base.css' | asset_url | stylesheet_tag }}`, and that you saved the CSS file itself after editing it.

**Next sub-step:** [12b, The homepage](../step12b_homepage)
