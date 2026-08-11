# Step 12f: Solution and Answer Key

This sub-step is a final polish and checklist task, not a puzzle with one exact answer. The complete, working theme, including the mobile responsive styles, is saved inside the [`theme`](./theme) folder, right next to this file.

## A checklist for success

- Every page, homepage, product, category, and cart, stacks cleanly on a narrow screen, with no horizontal scrolling and no overlapping text or images.
- You compared at least three real values against the Figma file's actual mobile frames, and adjusted your media query to match more closely than the starting numbers given in this lesson.
- Every item on the Part 4 checklist passes, on both desktop and mobile.
- If you chose to publish, your store's real, live storefront address shows your finished theme.

## Common mistakes and how to fix them

**A heading or block of text gets cut off at the edge of the screen on mobile, instead of wrapping.** This is almost always the same bug: a flex container was switched to `flex-direction: column` for mobile, but its `align-items` value, set for the desktop side by side layout, was left in place. Once the direction flips, that `align-items` value applies to the new horizontal axis, and shrinks each stacked child down to its own content width instead of stretching it to fill the screen. Add `align-items: stretch` to the same mobile rule that sets `flex-direction: column`, and it fills the width correctly again.

**My layout looks fine in devtools, but broken on my real phone.** Devtools device previews are a close approximation, not a perfect match. Always do a final check on a real device if you have one, since real mobile browsers can render fonts and spacing very slightly differently.

**Publishing did not seem to change anything on my storefront.** Make sure you are visiting your store's real, public web address, not a preview or admin link, and try a hard refresh, holding Shift while clicking refresh, since your browser may have cached the previous theme's files.

**I am nervous about publishing at all.** That is a completely reasonable instinct to have, and it is exactly why this course only ever asks you to do this on a free development store, never a store with real customers. Publishing here carries no real risk, and reverting is as simple as publishing your previous theme again from the same list in Admin.

---

### You have finished this module

**[Back to the module overview](../README.md)**
