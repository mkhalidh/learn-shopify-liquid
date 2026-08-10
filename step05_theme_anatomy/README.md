# Step 05: A Closer Look at a Theme's Files

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

**Time needed:** 3 to 4 hours
**What you need before this step:** [Step 04, Liquid practice lab](../step04_liquid_practice_lab)
**Next step:** [Step 06, The Admin panel and how data reaches your code](../step06_admin_and_data)

---

You already had a quick look at a theme's folders back in Step 01, and you have been writing real Liquid code since Step 02. This lesson slows down and explains, in plain English, exactly what each folder is for, and how they all fit together. From this point on, you will be working inside these folders for real, so it is worth understanding them properly.

## The folders, explained simply

**The `layout` folder, and the file inside it called `theme.liquid`.** This file is the outer wrapper that appears around every single page on your store. It holds the parts that appear on every page, such as your header at the top and your footer at the bottom. Inside this file, there is one special spot, written as `{{ content_for_layout }}`, and this is where the specific content for whichever page is being shown gets placed.

**The `templates` folder.** This folder holds one file for every type of page, such as the homepage, a product page, a collection page, a cart page, a normal page, a blog, and an error page. Each file is simply a list that says, on this type of page, show these particular sections, and show them in this order.

**The `sections` folder.** This folder holds reusable pieces of a page, such as a large banner, a row of featured items, or a footer. Each piece can have its own settings that a store owner can change. Most of your custom work as a developer will happen inside this folder, and it is explained fully in Step 07.

**The `snippets` folder.** This folder holds small, reusable pieces of code, such as a price tag or a star rating, that you might want to reuse in several different places. You bring one of these into your code by writing `{% render 'snippet-name' %}`. Unlike sections, snippets do not have settings that a store owner can change. They are simply reusable pieces of code.

**The `assets` folder.** This folder holds your images, your styling files, and your JavaScript files. You point to a file inside this folder using something called the `asset_url` filter, for example `{{ 'theme.css' | asset_url | stylesheet_tag }}`.

**The `config` folder, and the two files inside it, `settings_schema.json` and `settings_data.json`.** These hold store wide design settings, such as your brand's main color or your chosen font. These settings appear under a section called Theme settings inside the Theme Editor, and the second file simply stores whichever choices the store owner has made.

**The `locales` folder.** This folder holds translated text, used by stores that sell in more than one language.

## How a page is actually built out of these pieces

![A five step diagram showing a request coming in, the layout running first as the outer frame, the template filling that frame in, the template listing out its sections, and a section using a snippet](./images/page-build-flow.webp)

```
A request comes in for a page
   The layout file runs first. This is the frame, such as the header, the footer, and the page's basic setup.
        Inside that frame, the special spot for page content is filled in with...
               the matching template file, for example the file for product pages.
                      That template file lists out its sections, for example
                             a section for the main product details, which
                                 might use a snippet, such as one for showing the price
                             and a separate section for showing related products.
```

In plain English, the layout is like a picture frame that stays the same for every page. The template decides which photos, meaning which sections, go inside that frame, and in what order, depending on what type of page it is. Sections can also borrow small reusable pieces, called snippets, instead of repeating the same piece of code in many places.

## Why you will learn by reading a theme called Dawn

Dawn is a real, high quality theme that Shopify itself built and gave away for free. Shopify also recommends it as the best starting point for new theme developers. Instead of learning from a random tutorial written by someone else, you will be reading the same code that Shopify's own engineers wrote and consider correct. Every folder and idea explained above exists inside Dawn, in a form you can open and read for yourself right now.

---

## A quick reminder about the terminal

You already opened a terminal back in [Step 00](../step00_orientation_setup), and you already installed both Git and the Shopify CLI there. You will use that same terminal again in this lesson. If you need a reminder of how to open one, please look back at the section called "A short explanation of the terminal, and installing Git" inside Step 00.

One new command you will need in this lesson is `cd`, which means change directory, and it is used to move into a folder. For example, typing `cd dawn` and pressing Enter moves you into a folder named dawn.

## Practice before the exercise

Once you have followed the exercise below and downloaded Dawn onto your computer, open its `sections` folder inside VS Code, and click on any one file that ends in `.liquid`. Scroll all the way down to the bottom of that file. You will see a block starting with `{% schema %}`. You do not need to understand it yet, since that is the full subject of Step 07. For now, simply notice that it exists, and that it roughly matches the settings you have already seen while using the Theme Editor.

## The exercise for this step

Follow these steps in order.

1. Open a terminal, as explained above.
2. Type the following command, and press Enter. This downloads a full copy of the Dawn theme onto your computer, inside a new folder called dawn.

```bash
git clone https://github.com/Shopify/dawn.git
```

3. Type the following command, and press Enter. This moves you inside the new dawn folder, so that your next commands run in the correct place.

```bash
cd dawn
```

4. Type the following command, and press Enter. This connects the Dawn theme on your computer to your development store, and starts a live preview.

```bash
shopify theme dev
```

5. The first time you run this command, it may ask you to log in to Shopify, and to choose which development store to connect to. Follow the instructions shown on the screen.
6. Once it finishes starting, the terminal will show you a web address, usually starting with `http://127.0.0.1`. Copy this address, and open it inside your web browser. This is your live, local preview of the Dawn theme, connected to your real store.
7. Leave this terminal window open and running. Open the dawn folder inside VS Code, so you can edit its files.
8. Inside VS Code, open the `sections` folder, and click on any file that ends in `.liquid`.
9. Find a line of text inside that file that is shown in the preview, such as a heading. Change the words slightly, for example by adding your own name to the end of the sentence.
10. Save the file. In VS Code, you can save a file by pressing Ctrl and S together on Windows, or Command and S together on a Mac.
11. Go back to your browser, where your local preview is open. Do not refresh the page yourself.

**What you should see.** Within a second or two of saving your file, the browser should automatically update on its own, showing your small text change, without you needing to click refresh.

**When you are done, check your work here:** [solution.md](./solution.md)

---

**Next step:** [Step 06, The Admin panel and how data reaches your code](../step06_admin_and_data)
