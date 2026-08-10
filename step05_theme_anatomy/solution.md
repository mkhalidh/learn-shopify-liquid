# Step 05: Solution and Answer Key

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

This lesson's exercise is a hands on setup task, not a puzzle with one exact answer. Because of this, the answer key here is a checklist of what success looks like, along with fixes for the most common problems.

## A checklist for success

- Dawn has been downloaded onto your computer, using the command `git clone https://github.com/Shopify/dawn.git`.
- Running `shopify theme dev` inside the dawn folder connects successfully to your development store. The first time you run it, it should ask you to log in and choose a store.
- A local preview address opens inside your browser, usually looking something like `http://127.0.0.1:9292`, and it shows your store using the Dawn design.
- You changed some visible text inside one file found in the `sections` folder, saved that file, and watched your browser update on its own, without you needing to refresh it manually.

## Common problems and how to fix them

**The command keeps asking me to log in every single time.** This is normal the very first time you run it for a project. After that, it should remember that you are logged in. If it keeps asking you every time, make sure you are running the command from inside the dawn folder each time, and not from a different folder.

**I made a change, but it did not show up anywhere.** Please check that you edited a file that is actually being used on the page you are looking at. For example, if you changed a file called `sections/hero.liquid`, but your homepage's template does not actually include a hero section, then you will not see any change. Try editing a part of the page you can already see clearly, such as the header at the top or the footer at the bottom, since these are almost always included on every page.

**I do not know which file controls which part of the page.** This is completely normal at this stage of the course. Step 07 will teach you how to build your own sections from scratch, and once you have done that, this will become much easier to understand. For now, it is perfectly fine to explore by trial and error, meaning you change something, save it, and look at the result.

**Next step:** [Step 06, The Admin panel and how data reaches your code](../step06_admin_and_data)
