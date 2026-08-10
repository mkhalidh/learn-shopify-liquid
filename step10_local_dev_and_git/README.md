# Step 10: Working on Your Computer, and Saving Your Work with Git

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

**Time needed:** 2 to 3 hours
**What you need before this step:** [Step 09, Products, collections, the cart, and forms](../step09_product_collection_cart)
**Next step:** [Step 11, Final project, build a full store](../step11_capstone)

---

By now, you have already been using `shopify theme dev` since Step 05. This lesson explains that workflow properly, and also teaches you the habit of saving your work using Git, the same way you would for any other coding project.

## The Shopify CLI commands worth knowing

| Command | What it does |
|---|---|
| `shopify theme dev` | Starts a live preview on your own computer, connected to your development store. This is the command you will use most often while working. |
| `shopify theme push` | Uploads the theme files on your computer to a theme stored on your Shopify store. |
| `shopify theme pull` | Downloads a theme from your Shopify store onto your computer. This is useful if you made an edit directly inside Admin's Edit code screen and want a copy of it on your computer. |
| `shopify theme list` | Shows you every theme currently saved on your store. Themes that are not published yet are a safe way to test changes without affecting your live store. |

A typical way of working looks like this. You run `shopify theme dev` while you make changes on your computer, watching them appear live. Later, when you want to share a preview link with someone else, or when you are ready to publish your changes, you use `shopify theme push`, and you should normally do this on a theme that has not been published yet, rather than pushing directly onto your live theme.

## Saving your work using Git and GitHub

You should treat your theme folder exactly the way you would treat any other coding project. Open a terminal, move into your theme's folder, and type the following commands, one at a time, pressing Enter after each one.

```bash
git init
git add .
git commit -m "Initial theme setup"
git remote add origin https://github.com/your-username/your-repo-name.git
git push -u origin main
```

There is nothing special about Shopify here. This is the exact same workflow you likely already use for other projects. This is intentional. Your Shopify theme project should fit naturally into the same habits you already have, rather than needing an entirely new way of thinking about saving your work.

There are two folders that you should tell Git to ignore, meaning you do not want them saved or uploaded. You can do this by creating a file named `.gitignore` inside your theme folder, and typing the following two lines inside it.

```gitignore
.shopify/
node_modules/
```

The folder named `.shopify` holds information about your local login session, and it is not something you want to save or share with anyone else.

## Remembering that this all stays free

A development store never asks you to pay, no matter how much you build on top of it. You would only ever need to choose a paid plan at the exact moment you decide, on purpose, to turn the store into a real, live store that sells to real customers. This is entirely optional, and it is not something this course asks you to do.

---

## The exercise for this step

Follow these steps in order.

1. If you have not signed in to GitHub inside a web browser recently, do so now.
2. On the GitHub website, click the plus icon near the top right of the page, and click New repository.
3. Give your repository a name, such as `my-shopify-theme`, and click Create repository. Leave it empty for now, without adding a README or any other files on the website itself.
4. Open a terminal, and move into your theme's folder using the `cd` command, the same way you did back in Step 05.
5. If you have not already done so, create the `.gitignore` file described above, using the two lines shown.
6. Type the following commands, one at a time, replacing the web address in the fourth line with the exact address shown on your new GitHub repository's page.

```bash
git init
git add .
git commit -m "Initial theme setup"
git remote add origin https://github.com/your-username/your-repo-name.git
git push -u origin main
```

While running the last command, `git push -u origin main`, a browser window or a small sign in box may open on its own, asking you to log in to GitHub. This is normal, and it is simply Git confirming that you are allowed to upload files to this repository. Log in if asked, and then return to your terminal.

7. Go back to your repository's page on the GitHub website, and refresh it.

**What you should see.** Your theme's files and folders should now be visible on the GitHub website, inside your new repository.

8. Inside your theme's folder, create a new file named `README.md`, and write a short description of your project inside it. Explain what the project is, list the custom sections you built during this course, and list the metafields and metaobjects you created.
9. Save this file, and then run the following three commands again, so that this new file is also saved and uploaded.

```bash
git add .
git commit -m "Add project README"
git push
```

**When you are done, check your work here:** [solution.md](./solution.md)

---

**Next step:** [Step 11, Final project, build a full store](../step11_capstone)
