# Step 01: Solution and Answer Key

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

## What each folder is actually for

You did not need to guess these exactly. The full explanation comes later, in Step 05. For now, here is the simple, plain English version.

| Folder | What it actually holds |
|---|---|
| `layout` | The outer frame that appears on every single page, such as the top menu bar and the footer at the bottom. |
| `templates` | One file for every type of page, such as a product page, a collection page, and a cart page. Each file lists which pieces should appear on that type of page. |
| `sections` | Reusable pieces of a page, such as a large banner or a row of featured products. These pieces can be added, removed, or rearranged. |
| `snippets` | Small, reusable bits of code that you can use in more than one place, such as a reusable price tag. |
| `assets` | Your images, your styling files, and your JavaScript files. |
| `config` | Store wide settings, such as your brand's main color, that appear as options inside the Theme Editor. |
| `locales` | Text that has been translated, used for stores that sell in more than one language. |

## An example answer for the request explanation

Here is an example of a good explanation, written the way you might say it out loud.

"When a customer clicks a product link, Shopify looks up that product's information from its own database. I do not write any code for that lookup. Then Shopify finds the correct file inside my Theme, the file that knows how to display a product page, and it hands that file the product's information, such as the title, the price, and the pictures. My Liquid code then turns that information into an actual webpage. Finally, that finished webpage is sent to the customer's browser."

If your own explanation included the idea that Shopify fetches the data automatically, and that your only job is to decide what HTML gets built from that data, then you have understood the main idea of this step. That is genuinely the whole point of everything you just read.

**Next step:** [Step 02, Liquid basics, variables and tags](../step02_liquid_basics_variables_and_tags)
