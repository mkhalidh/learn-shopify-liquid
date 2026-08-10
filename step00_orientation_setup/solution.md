# Step 00: Solution and Answer Key

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

This step does not ask you to write any code, so there is no single correct answer to copy. Instead, here is a checklist you can use to make sure your setup is complete, and a simple explanation of what each Admin section is actually for.

## Checklist: is your setup complete?

Go through this list. If you can say yes to every line, your setup is complete.

- I have a Shopify Partner account, and I was able to log in to my Partner Dashboard at partners.shopify.com.
- I created a development store from my Partner Dashboard, and I saved its Admin address somewhere safe.
- I can log in to my store's Admin panel by going to `https://my-store-name.myshopify.com/admin` and I can see the dashboard.
- When I type `git --version` in my terminal and press Enter, I see a version number, and no error message.
- When I type `node -v` in my terminal and press Enter, I see a version number, and no error message.
- When I type `shopify version` in my terminal and press Enter, I see a version number, and no error message.
- VS Code is installed on my computer.
- The Shopify Liquid extension shows up as installed inside the VS Code Extensions panel, not just found in a search.
- I have a GitHub account that I can use later to save my code.

## What each Admin section actually does

You did not need to guess these perfectly. The goal was to get you looking around. Here are the real answers, explained in simple terms.

| Section | What it is actually used for |
|---|---|
| **Products** | This is where you create and manage everything you plan to sell. This includes the title, the price, any pictures, the description, and any variants, such as different sizes or colors. |
| **Orders** | This is a list of every purchase a customer has made. Each order shows its current status, such as paid, being prepared, or refunded. |
| **Online Store, then Themes** | This is where you install, look at, customize, and publish the design of your storefront. Your Theme's code lives here, and this is also where the Theme Editor is found. The Theme Editor is a tool that lets you change your store's design without writing code. |
| **Settings** | This holds store wide settings, such as your store's name, its currency, its shipping options, and its payment methods. On a development store, payments are set to a safe test mode. |
| **Navigation** | This is where you build the menus that appear on your storefront, such as a menu at the top of the page with links like Home, Shop, and About. |

## Common questions beginners have at this point

**I added a product, but I cannot find it on my storefront. Is something broken?**

No, this is completely normal at this stage. A new product only appears automatically on pages that are already set up to show it, such as a collection page, once that product has been added to a collection. You will fix this properly, using a real collection, in Step 06.

**Admin and Theme feel like two completely separate things. Is that correct?**

Yes, that is correct, and it is meant to feel that way. Admin is where you manage your store's data. Theme is where you decide how that data is displayed. This separation is the main idea of the entire course, and it is explained in much more detail in Step 01.

**I typed `shopify version` and my terminal says the command was not found. What do I do?**

This almost always means Node.js was not installed correctly, or your terminal was opened before Node.js finished installing. Close your terminal completely, open a brand new one, type `node -v` to confirm Node.js shows a version number, and then run `npm install -g @shopify/cli` again.

**I accidentally created more than one development store. Is that a problem?**

No, this is not a problem at all. Your Partner account allows you to create as many development stores as you like, for free. You can simply use the one you prefer for this course, and ignore or delete the others from your Partner Dashboard later if you want to.

**What is the actual difference between Git and GitHub? I keep mixing them up.**

This is a very common mix up, so do not worry. Git is a small program that lives on your own computer. It keeps track of every change you make to your files over time. GitHub is a separate website that stores a copy of your Git project online, so you can back it up and share it with others. You install Git once, on your computer, in this step. You will use GitHub, the website, starting in Step 10.

**Next step:** [Step 01, How an online store actually works](../step01_mental_model)
