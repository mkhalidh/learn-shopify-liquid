# Step 10: Solution and Answer Key

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

This is a workflow exercise rather than a coding puzzle, so there is no single block of code to compare against. Instead, here is a checklist of what a correct, finished result looks like.

## A checklist for success

- Your theme folder has been set up as a Git project, using the `git init` command, and it has at least one saved commit.
- A file named `.gitignore` exists inside your theme folder, and it excludes the `.shopify` folder and the `node_modules` folder.
- A new, empty repository was created on the GitHub website first, before you connected it to your project.
- Your local project has been connected to that GitHub repository, and your files have been uploaded to it, using `git push`.
- Your repository includes a `README.md` file, which explains what the project is, lists the custom sections you built in Step 07, and lists the metafields and metaobject you created in Step 08.

## An example README file for your theme project

```markdown
# My Shopify Theme Project

A custom Shopify theme built on top of Dawn, created while learning Shopify and Liquid theme development.

## Custom sections
- Custom Hero: a hero banner with a heading, a subheading, a button, and repeatable badge blocks.
- Image + Text Split: a two column section that combines an image with some text.
- Testimonials: shows testimonial entries pulled from a custom metaobject.

## Custom data
- Metafields: custom.material and custom.care_instructions, both added to products.
- Metaobject: testimonial, with the fields name, quote, and rating.

## Working on this project locally
1. Install the Shopify CLI, using: npm install -g @shopify/cli
2. Run: shopify theme dev
```

Your own file does not need to match this one exactly. The real goal is that a stranger could read your file and understand what your project does, without you needing to explain it to them out loud.

## Common mistakes and how to fix them

If you notice that the `.shopify` folder was accidentally uploaded to GitHub, this usually means you ran `git add .` before you had created your `.gitignore` file. You can remove it from Git's tracking, without deleting it from your computer, by running `git rm -r --cached .shopify`, and then creating a new commit as usual.

If your `git push` command gives you an error mentioning the word `master` instead of `main`, this means your project is using an older default branch name. You can check your current branch name by typing `git branch`, and adjust your push command to match the name it shows you.

**Next step:** [Step 11, Final project, build a full store](../step11_capstone)
