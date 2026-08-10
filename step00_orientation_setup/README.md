# Step 00: Getting Set Up for Free

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

**Time needed:** 1 to 2 hours
**What you need before this step:** Nothing. This is the very first step. You do not need a Shopify store yet. You will create one during this step.
**Next step:** [Step 01, How an online store actually works](../step01_mental_model)

---

## What you are about to do

In this step, you are going to get a real, working online store that you fully control. You will not spend any money to do this. Think of it like being handed the keys to an empty shop. Nothing is decorated yet. You are just getting the space and your tools ready.

Please follow the parts below in the exact order they are written. Each part depends on the one before it, so it is important not to skip ahead.

---

## Part 1: Create your free Shopify Partner account

A Partner account is simply Shopify's name for a developer account. It is completely free, and it is the type of account that allows you to create as many development stores as you want, at no cost at all. You do not have this account yet, so let us create it now.

1. Open your web browser and go to [partners.shopify.com](https://partners.shopify.com).
2. Look for a button on the page that says Sign up, or Join now, and click it.
3. You will be asked to enter some basic information, such as your name, your email address, and a password. Fill these in.
4. You may also be asked a few short questions about yourself, such as whether you are a developer, a freelancer, or an agency. Since this is for learning, you can pick whichever answer feels closest to true, or simply pick Developer if you are unsure.
5. Check your email inbox for a message from Shopify, asking you to confirm your email address. Open that email, and click the confirmation link inside it.
6. Once your email is confirmed, log in at [partners.shopify.com](https://partners.shopify.com) using the email and password you just created.

**What you should see.** After logging in, you should see a page called your Partner Dashboard, with your name or your business name shown near the top of the screen. This means your Partner account has been created successfully.

---

## Part 2: Create your first development store

A development store is a real Shopify store. It has the same Admin panel, the same storefront, and the same checkout process as a real, paying store. The only difference is that it is marked as a store used for learning and building, so Shopify never asks you to pay for it. The one limit is that it cannot sell to real customers and take real payments, unless you or a client later decide to turn it into a paid, live store. This limit will not affect anything you do in this course.

You are now going to create this store, using the Partner account you just made.

1. While logged in to your Partner Dashboard, look on the left side of the screen for a link called Stores, and click it.
2. Click the button that says Add store.
3. Choose the option that says Create development store, or Development store, depending on the exact wording shown to you.
4. You will be asked to give your store a name. Type any name you like, for example "My Practice Store." This name is only for you to recognize it, and it can be changed later.
5. You may also be asked to choose a purpose for the store, such as testing an idea, or building a client's store. Since this is for learning, choose whichever option is closest to "testing" or "for myself."
6. Leave any other settings as they are, and click the button to create the store.
7. Wait a moment while Shopify sets up your new store. This can take up to a minute.

**What you should see.** Once your store is ready, you will be taken to a screen showing your new store, with a button that says something like Go to store, Manage store, or Log in to store. Click this button.

8. This will open your store's Admin panel. Look at the address shown at the top of your browser. It should look something like `https://my-practice-store.myshopify.com/admin`. This address is your store's own Admin panel, and it belongs only to you. Save it somewhere safe, such as a note on your computer, since you will use it many times throughout this course.

---

## A short explanation of the terminal, and installing Git

A terminal is a program on your computer where you type text commands instead of clicking buttons. You are going to use one for the rest of this step, and again in later steps, so let us set one up properly now.

You will also need a tool called Git. Git is not the same thing as GitHub. Git is a small program that runs on your own computer and keeps track of changes to your files. GitHub, which you will sign up for later in this step, is a website that stores a copy of your work online. You need both, and the easiest way to get a terminal on Windows is to install Git, since it comes with one built in.

**On Windows:**

1. Open your web browser and go to [git-scm.com](https://git-scm.com).
2. Click the button to download Git for Windows.
3. Open the downloaded file, and follow the steps shown on your screen. It is safe to leave every setting as its default value, and simply keep clicking Next until the installation finishes.
4. Once it finishes, search for Git Bash in your Start menu, and open it. This window is your terminal, and you will use it for the rest of this course.

**On a Mac:**

1. Open the app called Terminal, using Spotlight search.
2. Type `git --version`, and press Enter.
3. If Git is not already installed, your Mac will show you a small window asking if you want to install the developer command line tools. Click Install, and wait for it to finish.

**Checking that it worked, on either Windows or Mac:**

Type the following command into your terminal, and press Enter.

```bash
git --version
```

**What you should see.** You should see a version number printed on the screen, such as `git version 2.44.0`. If you see an error message instead, please try the steps above again before continuing.

Whenever this course shows you a piece of text inside a gray box, like the one above, you are expected to type that exact text into your terminal, and then press the Enter key on your keyboard to run it.

---

## Part 3: Install Node.js

Node.js is a program that lets your computer run certain coding tools, including the Shopify tool you will install in the next part. Let us first check whether you already have it installed.

1. Open a terminal, using the instructions above.
2. Type the following command, and press Enter.

```bash
node -v
```

**What you should see.** If Node.js is already installed, you will see a version number, such as `v20.11.0`. If instead you see a message saying the command was not found or not recognized, this means Node.js is not installed yet, and you need to install it now.

3. If you need to install it, open your web browser and go to [nodejs.org](https://nodejs.org).
4. Click the button that downloads the version marked as recommended for most people.
5. Once the download finishes, open the downloaded file, and follow the steps shown on your screen to install it. It is safe to leave every setting as its default value.
6. Once the installation finishes, close your terminal completely, and open a new one.
7. Type `node -v` again, and press Enter, to confirm it is now installed correctly.

---

## Part 4: Install the Shopify CLI

The Shopify CLI is a free tool made by Shopify. It lets you see your changes to a theme instantly on your own computer, instead of uploading a file every single time you make a change.

1. In your terminal, type the following command, and press Enter.

```bash
npm install -g @shopify/cli
```

2. This may take a minute or two to finish. Wait until you see your terminal ready to accept a new command again.
3. To check that it installed correctly, type the following command, and press Enter.

```bash
shopify version
```

**What you should see.** You should see a version number printed on the screen, such as `3.60.0`. If you see an error message instead, please confirm that Node.js was installed correctly in Part 3, and then try Part 4 again.

---

## Part 5: Install VS Code and the Shopify Liquid extension

VS Code is the program you will use to write your code throughout this course.

1. Open your web browser and go to the official VS Code website, and download the version for your computer.
2. Open the downloaded file, and follow the steps shown on your screen to install it. It is safe to leave every setting as its default value.
3. Open VS Code once it has finished installing.
4. On the left side of the VS Code window, click the icon that looks like four small squares. This is called the Extensions panel.
5. In the search box at the top of this panel, type the words Shopify Liquid.
6. Look for the extension published by Shopify, and click the Install button next to it.

**What you should see.** Once installed, the button will change from saying Install to saying something like Installed, or it will show a small gear icon instead. This extension will highlight your code in different colors, warn you about mistakes, and suggest text as you type, much like a spell checker does for regular writing.

---

## Part 6: Create a GitHub account

GitHub is a place where you can back up and share your code. If you already have a GitHub account from other projects, you do not need to do anything new here, and you can skip ahead to the next part.

1. Open your web browser and go to [github.com](https://github.com).
2. Click the button that says Sign up.
3. Follow the steps shown on the screen, entering an email address, creating a password, and choosing a username.
4. Confirm your email address, the same way you did for your Shopify Partner account in Part 1.

You will use this account fully in Step 10.

---

## Three words you will hear constantly: Admin, Theme, and Storefront

Now that your store exists, let us explain three words you will keep hearing throughout this course, using a simple comparison to a real clothing shop.

| Word | What it is like in a real shop | What it actually means on Shopify |
|---|---|---|
| **Admin** | The back office, where the stock is kept and the accounts are managed | The dashboard that you log in to, where you manage products, see orders, and change settings. Customers never see this. |
| **Theme** | The interior design of the shop, such as the shelves, the signs, and the lighting | The visual design of your storefront. This is made up of files that you will write code in. |
| **Storefront** | The shop floor, where customers walk around and shop | The public website that your customers actually see and use to buy things. It is the result of your Theme being used to display your store's real data. |

As a developer, you will spend most of your time in Admin, where you manage data, and in Theme, where you write code. Your customers will only ever see the Storefront.

---

## Practice before the exercise

Now that your store, your account, and your tools are all ready, let us try clicking through Admin for the first time.

1. Open your web browser, and go to your store's Admin address, the one you saved in Part 2. It should look something like `https://my-practice-store.myshopify.com/admin`.
2. Log in, if you are not already logged in.
3. On the left side of the screen, click on Online Store, then click on Themes.
4. Find the button that says Preview, and click on it. A new tab or window will open. This is your Storefront.
5. Go back to the Admin tab. Click on Products, then click on Add product.
6. Type a short title, such as Test Mug, and type a price, such as 10.
7. Click the Save button at the top right of the page.
8. Go back to your Storefront tab and refresh the page.

**What you should see.** You may not see your new product on the Storefront yet, even after refreshing. This is completely normal, and you will learn why, and how to fix it, in Step 06. For now, the goal was only to get comfortable clicking through Admin for the first time.

## The exercise for this step

1. Log in to your store's Admin panel again, if you have closed it. Spend about 20 minutes clicking through the following sections, one at a time: Products, Orders, Online Store then Themes, Settings, and Navigation. Do not build or change anything yet. You are only looking around.
2. For each of these five sections, write one short sentence in plain English, guessing what you think that section is used for. For example, you might write, "Orders is probably a list of things that customers have bought." You will check your guesses in Step 01 and Step 06.

Once you have written your five sentences, and your Partner account, your development store, and all of your tools are ready, this step is complete.

**When you are done, check your work here:** [solution.md](./solution.md)

---

**Next step:** [Step 01, How an online store actually works](../step01_mental_model)
