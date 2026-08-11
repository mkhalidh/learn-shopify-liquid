# Step 12f: Publishing the Finished Theme

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

**Time needed:** 3 to 5 hours
**What you need before this step:** [Step 12e, The cart page](../step12e_cart_page)
**This is the last sub-step in this module.**

---

## What is left to do

Across Steps 12a to 12e, you built a real homepage, product page, category page, and cart page, entirely from scratch, matching a real Figma design. There is one real, honest gap left before this theme is genuinely finished, and it is a good one to close out this module with.

**None of the pages you have built so far actually work well on a phone.** Every measurement so far came from the Figma file's desktop frames, 1440px wide. The same Figma file also includes a full set of mobile frames, 390px wide, for every single page, and we have not used them yet. A real theme handed to a real client needs to work on both.

## Part 1: Continue from your Step 12e theme

Copy your `figma-shop-theme` folder forward from Step 12e. This sub-step's [`theme`](./theme) folder has the complete, correct code.

## Part 2: A short, plain explanation of responsive design

A website is called responsive when its layout adapts to the size of the screen it is being viewed on, instead of staying a fixed width and forcing a phone to zoom and scroll sideways. In CSS, this is done using something called a **media query**, a rule that says, only apply these styles when the screen is narrower than a certain width.

```css
@media (max-width: 768px) {
  /* any CSS written in here only applies on screens 768px wide or narrower */
}
```

768px is a common, sensible cutoff, roughly where a tablet or phone screen ends and a small laptop begins. It is a reasonable standard choice, not a value pulled from the Figma file itself. The Figma file's real mobile frames are 390px wide, and you can use the Inspect panel, exactly as you have throughout this module, to check exact mobile spacing and font sizes on those frames, and refine the numbers below with your own measurements, as part of this sub-step's exercise.

## Part 3: A few global safety rules, and a genuine flexbox gotcha

Before the media query itself, add these rules near the very top of `base.css`, right after the existing `* { box-sizing: border-box; }` rule.

```css
html {
  overflow-x: hidden;
}

body {
  margin: 0;
  overflow-x: hidden;
  font-family: 'Satoshi', sans-serif;
  color: #000008;
}

img,
svg {
  max-width: 100%;
  height: auto;
}

h1,
h2,
p {
  overflow-wrap: break-word;
  word-break: break-word;
}
```

Each of these is a small, defensive habit worth having in every project, not just this one. `img, svg { max-width: 100%; }` stops any image from ever rendering wider than its container, using its own natural, full size. `overflow-wrap: break-word` on headings and paragraphs means that even one unusually long word, a long product name or a long email address, will break onto a new line instead of forcing the page wider than the screen. `overflow-x: hidden` on `html` and `body` is a genuine last line of defense, catching anything that still manages to overflow by a pixel or two despite every other fix, without hiding a real layout problem the way it would if it were your only fix.

There is also one more, easy to miss bug worth understanding properly, since it explains problems that can look identical to the `align-items` issue from before, but are not fixed by it. Flex items have a default `min-width` of `auto`, not `0`. In plain terms, this means a flex item, by default, refuses to shrink smaller than its own content's natural minimum width, even when you tell it to grow or shrink with `flex: 1`, and even when its parent correctly stretches it. A text input is a classic example, since browsers give inputs a fairly wide built in minimum size. Add `min-width: 0` directly to `.hero__text`, `.hero__image`, and `.site-header__search`, and to the `input` inside `.site-header__search`, next to their existing `flex: 1` or `width: 100%` rules.

```css
.hero__text {
  flex: 1;
  min-width: 0;
}

.hero__image {
  flex: 1;
  min-width: 0;
}
```

```css
.site-header__search {
  flex: 1;
  min-width: 0;
  /* the rest of this rule stays the same */
}

.site-header__search input {
  width: 100%;
  min-width: 0;
  /* the rest of this rule stays the same */
}
```

The rule of thumb worth keeping from this: whenever a flex child holding real text or an input still overflows, even after you have correctly set `flex: 1` and stretched its parent, check for a missing `min-width: 0` before assuming anything else is wrong.

## Part 4: Making every page respond to a smaller screen

Add the following block to the very bottom of your `base.css` file. This single media query touches every section you have built across this entire module, header, hero, product grids, category grid, testimonials, footer, the product page, the category page, and the cart page.

```css
@media (max-width: 768px) {
  .site-header {
    flex-wrap: wrap;
    gap: 16px;
  }

  .site-header__nav {
    display: none;
  }

  .site-header__search {
    order: 3;
    width: 100%;
  }

  .hero {
    flex-direction: column;
  }

  .hero__heading {
    font-size: 36px;
  }

  .hero__stats {
    gap: 20px;
  }

  .product-grid__items,
  .collection__grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .category-grid__tiles {
    grid-template-columns: 1fr 1fr;
  }

  .category-tile--wide {
    grid-column: span 2;
  }

  .testimonials__cards {
    grid-template-columns: 1fr;
  }

  .site-footer__newsletter {
    flex-direction: column;
    align-items: stretch;
    padding: 28px;
  }

  .site-footer__newsletter h2 {
    font-size: 28px;
  }

  .site-footer__newsletter input,
  .site-footer__newsletter button {
    width: 100%;
  }

  .site-footer__columns {
    flex-direction: column;
    gap: 32px;
  }

  .product {
    flex-direction: column;
  }

  .product__gallery {
    flex-direction: column-reverse;
  }

  .product__thumbnails {
    flex-direction: row;
  }

  .product__main-image {
    width: 100%;
    height: auto;
    aspect-ratio: 4 / 5;
  }

  .collection {
    flex-direction: column;
    align-items: stretch;
  }

  .collection__sidebar {
    width: 100%;
  }

  .cart {
    flex-direction: column;
    align-items: stretch;
  }

  .order-summary {
    width: 100%;
  }
}
```

A few of these choices are worth explaining. `flex-direction: column` is used repeatedly, since a layout that sits side by side on a wide screen, like the hero's text and image, or the product page's gallery and info, almost always needs to stack on top of each other on a narrow one. `.site-header__nav { display: none; }` hides the full navigation links entirely on mobile, which is a deliberate, honest simplification. A real, polished theme would replace this with a hamburger menu, a small icon that opens the same links in a slide out panel, which is genuinely more code than fits cleanly into this lesson, and is a great next skill to research and add yourself once you are comfortable with everything this course has taught so far.

Notice that `.hero`, `.collection`, `.cart`, and `.site-footer__newsletter` each also add `align-items: stretch` alongside `flex-direction: column`. This fixes a real, easy to miss flexbox bug. Their desktop rules set `align-items: center` or `align-items: flex-start`, meaning, on a wide screen, when two things sit side by side, line them up in the middle or at the top. Once `flex-direction` switches to `column` on a narrow screen, that same `align-items` value now controls the horizontal direction instead of the vertical one, since the two axes have swapped. Left unfixed, each stacked child shrinks to only as wide as its own content needs, instead of stretching to fill the screen, which is exactly what causes a heading to render at close to its full, unwrapped width and get visually cut off at the edge of a phone screen, rather than wrapping onto multiple lines properly. Whenever you flip a flex container to `column` for a mobile layout, always check what its `align-items` value is doing on the new axis, and add `align-items: stretch` if the children need to fill the full width.

**What you should see.** Open your browser's devtools, the same tool from Step 09, and use its device toolbar, usually a small icon that looks like a phone and a tablet, to preview your storefront at a narrow width. Every page should now stack cleanly, with no horizontal scrolling and no overlapping elements.

## Part 5: A full, final check across the whole theme

Before publishing anything, walk through this checklist on your unpublished theme in Admin, using both a normal desktop view and your browser's mobile device toolbar.

- Visit the homepage. Every section, hero, brand strip, both product grids, the category tiles, and testimonials, should show real content, not empty placeholders.
- Visit a real product page. Change its size and color, confirm the price and availability update, and successfully add it to your cart.
- Visit a real collection page. Apply a filter, change the sort order, and confirm the results update correctly.
- Visit your cart. Confirm your real items appear, and that changing quantity or removing an item works.
- Click "Go to Checkout," and confirm it correctly leads to Shopify's real checkout page.
- Check that every image across the theme has real, meaningful alt text, not left blank.

## Part 6: Actually publishing the theme

Everything so far has stayed on a safe, unpublished theme. Making a theme live means it becomes the actual, real storefront that visitors see when they visit your store's web address. This is a genuinely consequential action, so only do this once you are confident the checklist above is complete, and ideally only on a development store meant for practice, not a store with real, paying customers.

1. Log in to Admin, click Online Store, then Themes.
2. Find your theme in the list below your current live theme.
3. Click the three dot menu next to it, and click Publish.
4. Confirm the action when asked.

**What you should see.** Your theme now appears at the top of the list, labeled Current theme, and visiting your store's actual storefront address, not a preview link, shows the real theme you built across this entire module.

---

## The exercise for this sub-step

1. Open the mobile frames in the Figma file for the Homepage, Product Detail Page, Category Page, and Cart, and use the Inspect panel to check at least three real spacing or font size values on each, adjusting your media query's numbers to match more closely.
2. Test your theme's mobile layout on a real phone, if you have one, not only your browser's device toolbar, and note anything that still looks wrong.
3. Complete the full checklist from Part 5, on both desktop and mobile.
4. If you are comfortable doing so, publish your theme, following Part 6, and visit your store's real storefront address to confirm it looks correct.

**When you are done, check your work here:** [solution.md](./solution.md)

A complete, working copy of the theme exactly as it should look at the end of this module is included in the [`theme`](./theme) folder inside this same sub-step folder.

---

### You have finished this module

You built a complete, real Shopify theme, with nothing borrowed from Dawn, matching an actual Figma design file, using real store data everywhere it mattered, and being honest, on purpose, everywhere the design file's mockup data was not something you should copy directly, fonts you were not licensed to use, trademarked logos, fake reviews, and a fake delivery fee. That instinct, knowing when to follow a design exactly and when to push back on it professionally, is a genuinely valuable skill, and now you have practiced it for real.

**[Back to the module overview](../README.md)**
