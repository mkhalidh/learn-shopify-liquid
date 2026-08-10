# Step 01: How an Online Store Actually Works

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

**Time needed:** 2 to 3 hours
**What you need before this step:** [Step 00, Getting set up for free](../step00_orientation_setup)
**Next step:** [Step 02, Liquid basics, variables and tags](../step02_liquid_basics_variables_and_tags)

---

This is the most important step in the whole course. Please do not skip ahead to writing code until this step makes sense to you. Everything after this step is really just this one idea, explained again in more and more detail.

## The main idea, in one simple sentence

Shopify has already built the engine of the store for you. This engine stores the products, handles the orders, and manages the shopping cart. Your only job is to build what the customer actually sees on the screen.

If you have built websites before where you had to design the database and write the code that fetches data from it, you can forget about doing that here. With Shopify, the database and the code that fetches data from it are already built for you, by Shopify, before your code even starts running. Your job is only to decide what the final page looks like.

## What happens when a customer visits a page, explained step by step

Imagine a customer clicks a link that takes them to a page for a product called Blue Mug. Here is what happens, explained in everyday language.

1. The customer's web browser sends a request to Shopify's servers, asking for that page.
2. Shopify recognizes what kind of page this is. In this case, it knows this is a product page. Shopify then goes and gets the real information about this product, such as its title, price, and pictures, from its own database. You do not write any code for this step. It simply happens on its own.
3. Shopify figures out which file inside your Theme is responsible for showing product pages, and it hands that file the product information it just collected.
4. Your code, written in the Liquid language, takes that information and turns it into a real webpage, made of HTML.
5. The finished webpage is sent back to the customer's browser, and the customer sees the product page.

![A five step diagram showing a browser requesting a page, Shopify fetching the data, Shopify finding the matching template, Liquid building the HTML, and the finished page being sent back to the browser](./images/request-lifecycle.webp)

Out of all these steps, only step four is something you actually build. Every other step, such as finding the product, checking if it is in stock, and remembering what is inside a customer's cart, is already handled for you by Shopify.

## Admin, Theme, and Storefront, explained together

You already met these three words in Step 00. Now that you have seen the steps above, here is how they all connect to one another.

| Word | What it is | Who uses it | What you actually do with it |
|---|---|---|---|
| **Admin** | The dashboard where your store's data lives, and where you edit it | You, the store owner or developer | You add and edit products, orders, and settings here. This is where the data used in step two above comes from. |
| **Theme** | Your code. This is made up of HTML, CSS, JavaScript, and the Liquid language | You, the developer | You write the files that decide how the data becomes a webpage. This is step four above. |
| **Storefront** | The finished, public website | Your customers | Nobody edits this part directly. It is simply the result of your Theme being used to display the data from Admin. |

A simple way to remember all of this is to say, Admin holds the data, Theme is the code that displays the data, and Storefront is the final result that customers see.

## One more idea worth knowing: what is an app?

Shopify also allows other developers to build Apps. An App is a small add on tool, sometimes free and sometimes paid, that adds extra features to a store, such as advanced product reviews, loyalty points, or shipping calculators. Apps are a more advanced topic, and you do not need them for this course. It is simply useful to know that they exist, so you are not confused if you come across the word later.

## Why can I not write completely normal, full power code?

Later, when you start writing Liquid code in Step 02, you will notice that it is quite limited on purpose. For example, it cannot call outside services, and it cannot touch files sitting on the server. This limit is intentional. Your code runs on Shopify's own servers, alongside the code of thousands of other stores at the same time. Keeping the language simple and limited helps keep every store safe and secure. Keep this reason in mind, since it explains almost every question you will ever have that starts with, why can Liquid not simply do this.

---

## Practice before the exercise

1. In Admin, click on Online Store, then click on Themes.
2. Find your current theme, then click the three dots button next to it, and click Edit code.
3. This opens your Theme's actual code files. These are the same files mentioned in step four above.
4. For now, just look at the list of folders on the left side of the screen. Do not click into or change anything yet. You will study these folders properly in Step 05.

## The exercise for this step

1. While you still have the Edit code screen open from the practice task above, write down, in plain English and before reading any outside articles, one short guess for what each of these folder names might mean: `layout`, `templates`, `sections`, `snippets`, `assets`, `config`, and `locales`.
2. In your own words, and without looking back at this page, explain what happens between the moment a customer clicks a product link and the moment the finished page appears on their screen. You can write this down, or say it out loud to yourself.

**When you are done, check your work here:** [solution.md](./solution.md)

---

**Next step:** [Step 02, Liquid basics, variables and tags](../step02_liquid_basics_variables_and_tags)
