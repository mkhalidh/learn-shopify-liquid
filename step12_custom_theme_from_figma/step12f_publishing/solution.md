# Step 12f: Solution and Answer Key

This sub-step is a final polish and checklist task, not a puzzle with one exact answer. The complete, working theme, including the mobile responsive styles, is saved inside the [`theme`](./theme) folder, right next to this file.

## A checklist for success

- Every page, homepage, product, category, and cart, stacks cleanly on a narrow screen, with no horizontal scrolling and no overlapping text or images.
- You compared at least three real values against the Figma file's actual mobile frames, and adjusted your media query to match more closely than the starting numbers given in this lesson.
- Every item on the Part 4 checklist passes, on both desktop and mobile.
- If you chose to publish, your store's real, live storefront address shows your finished theme.

## Common mistakes and how to fix them

**A heading or block of text gets cut off at the edge of the screen on mobile, instead of wrapping.** There are two separate, common causes, and it is worth checking both. First, a flex container may have been switched to `flex-direction: column` for mobile without resetting its `align-items` value, which was set for the desktop side by side layout. Once the direction flips, `align-items` applies to the new horizontal axis, and shrinks each stacked child down to its own content width instead of stretching it to fill the screen, fixed with `align-items: stretch`. Second, and easy to miss even after fixing the first one, flex items have a default `min-width` of `auto`, meaning they refuse to shrink below their own content's natural minimum width no matter what `flex` or `align-items` says. Add `min-width: 0` directly to the flex item itself, such as `.hero__text` or a search bar's wrapping element, to remove that floor.

**My layout looks fine in devtools, but broken on my real phone.** Devtools device previews are a close approximation, not a perfect match. Always do a final check on a real device if you have one, since real mobile browsers can render fonts and spacing very slightly differently.

**Publishing did not seem to change anything on my storefront.** Make sure you are visiting your store's real, public web address, not a preview or admin link, and try a hard refresh, holding Shift while clicking refresh, since your browser may have cached the previous theme's files.

**I am nervous about publishing at all.** That is a completely reasonable instinct to have, and it is exactly why this course only ever asks you to do this on a free development store, never a store with real customers. Publishing here carries no real risk, and reverting is as simple as publishing your previous theme again from the same list in Admin.

---

### You have finished this module

**[Back to the module overview](../README.md)**
