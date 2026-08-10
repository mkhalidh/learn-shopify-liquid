# Step 02: Liquid Basics, Variables and Tags

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

**Time needed:** 2 to 3 hours
**What you need before this step:** [Step 01, How an online store actually works](../step01_mental_model)
**Next step:** [Step 03, Liquid basics, objects and filters](../step03_liquid_objects_and_filters)

---

## What is Liquid, explained simply

Liquid is a simple coding language that lets you mix real data into your HTML. Instead of typing the words Blue Mug and the price 12 dollars directly into your HTML, which would be wrong for every other product on your store, you write an instruction that says, put the product's title here, and put the product's price here. Liquid then fills in the real values for you, at the moment the page loads.

You do not need any coding experience for this to make sense. We are starting from the very first building block.

## How to try the code in this lesson for yourself

Before we look at any code, let us set up a safe place where you can actually try it, step by step. You do not need to touch any theme files yet. Shopify's own themes already include a simple, safe tool for testing small pieces of Liquid code.

Follow these steps exactly, in order. The exact names of some buttons can differ slightly depending on which version of Shopify you are using, so screenshots are included below for each stage.

1. Open your web browser and log in to your store's Admin panel.
2. On the left side of the screen, click on Online Store. This takes you straight to your theme's page.
3. Find your active theme, and click the button next to it that says Edit theme. On older versions of Shopify, this same button may instead say Customize, it does exactly the same thing.

![The Online Store screen in Shopify Admin, showing the active Horizon theme with the Edit theme button](./images/theme-list-edit-theme-button.png)

4. This opens the Theme Editor. In the middle of the screen you will see a live preview of your homepage. On the left side, you will see a list of everything on the page, grouped by name, such as Announcement bar, Header, and a group called Template, which contains Hero and other sections.
5. Click on any section in that list, for example Hero, to expand it. Once expanded, you should see a blue link with a plus icon that says Add block, along with anything already inside that section.
6. Click that Add block link.

![The Theme Editor with the Hero section expanded, showing the Add block link above its existing content](./images/theme-editor-hero-add-block.png)

7. A search box will pop up, with two tabs near the top labeled Blocks and Apps. Type the word custom into the search box.
8. Under a heading called Custom, you will see an option called Custom Liquid, with a small code icon next to it. Click it.

![The Add block search box after typing custom, showing the Custom Liquid option under a Custom heading](./images/add-block-search-custom-liquid.png)

9. A new panel opens on the left side, titled Custom Liquid, with a box underneath it labeled Liquid code. This is where you type your Liquid code, not directly on the page itself.
10. Click inside that Liquid code box, and type or paste the Liquid code you want to try. To check that everything is working, start with this simple line.

```liquid
<p>{{ "This is my store" }}</p>
```

11. Look at the live preview on the right side of the screen. It will update automatically, showing you the result of your code. If everything is working, you should see the sentence "This is my store" appear on the page.

![The Custom Liquid panel with the code typed in, and the live preview on the right showing the result on the page](./images/custom-liquid-code-box-result.png)

12. When you want to save your work, click the Save button, usually found at the top right of the screen.

If your theme does not have a Custom Liquid option anywhere, do not worry. You can also test your code using a different method. Go back to Online Store, then click the three dots next to your theme, then click Edit code. Open the file called `index.liquid` inside the `templates` folder, or any section file you can find, and carefully add your test code near an existing line, without deleting anything that was already there. Save the file using the Save button, then open your storefront preview to see the result. Please only use this second method if the first one truly does not work for you, since it is easier to accidentally break something this way.

We will use this same method throughout Step 02, Step 03, and Step 04.

---

## Building block one: output, which means printing a value

```liquid
{{ "Hello, world!" }}
```

Anything written between two curly brackets, like this, `{{ }}`, gets printed onto the page, exactly where you placed it. That is the entire idea behind output.

**Try this now.** Using the Custom Liquid box you opened above, type the following line exactly as shown, then save.

```liquid
<p>{{ "Welcome to my store" }}</p>
```

**What you should see.** On your storefront preview, in the spot where you added this block, you should now see the sentence "Welcome to my store" written on the page, inside a paragraph.

---

## Building block two: variables, which store a value so you can use it again

A variable is like a labeled box that holds a value, so that you can use that value again later without typing it out a second time. In Liquid, you create a variable using the word `assign`.

```liquid
{% assign store_name = "Blue Mug Co." %}
<h1>{{ store_name }}</h1>
```

You can read this code out loud like this. Create a box called `store_name`, and put the text Blue Mug Co. inside it. Later, print whatever is currently inside that box.

**Try this now.** Type the two lines above into your Custom Liquid box, then save.

**What you should see.** On your storefront, you should see the words "Blue Mug Co." shown as a large heading, in the spot where you placed the block.

Variables can also hold numbers, and you can do simple math with them.

```liquid
{% assign price = 10 %}
{% assign discounted_price = price | minus: 2 %}
<p>Was ${{ price }}, now ${{ discounted_price }}</p>
```

Do not worry about the part that says `| minus: 2` just yet. This is called a filter, and it is the full subject of Step 03. For now, just know that `assign` creates a labeled box that holds a value.

**Try this now.** Type the three lines above into your Custom Liquid box, then save.

**What you should see.** On your storefront, you should see the sentence "Was $10, now $8".

There is a second way to create a variable, called `capture`. This is useful when the value you want to store is itself made up of a small piece of HTML or logic, rather than a single simple value.

```liquid
{% capture greeting %}
  Hello, welcome to the store!
{% endcapture %}
<p>{{ greeting }}</p>
```

Instead of directly setting a simple value, `capture` runs everything that is written between it and `endcapture`, and then stores the result of that inside the variable.

**Try this now.** Type the four lines above into your Custom Liquid box, then save.

**What you should see.** On your storefront, you should see the sentence "Hello, welcome to the store!".

**Now try this small task on your own, before moving on.** Create a variable called `my_name`, and store your own name inside it. Then print a sentence that says "My name is" followed by your name, using the variable you just created.

Here is one correct way to write it, so you can check your own attempt afterward.

```liquid
{% assign my_name = "Alex" %}
<p>My name is {{ my_name }}.</p>
```

---

## Building block three: tags, which are used to make basic decisions

A tag, written using a curly bracket and a percent sign, like this, `{% %}`, does not print anything by itself. Instead, it controls what happens next, similar to making a decision or repeating an action in everyday life.

The most common tag is called `if`. It works exactly the way the word if works in everyday English. If something is true, do one thing. Otherwise, do something else.

```liquid
{% assign is_open = true %}

{% if is_open %}
  <p>We're open!</p>
{% else %}
  <p>Sorry, we're closed.</p>
{% endif %}
```

**Try this now.** Type the code above into your Custom Liquid box, then save.

**What you should see.** On your storefront, you should see the sentence "We're open!". Now try changing `true` to `false` in the first line, save again, and check the preview. This time, you should see the sentence "Sorry, we're closed."

You can also check more than one condition at once, using the word `elsif`, which is short for else if.

```liquid
{% assign stock = 0 %}

{% if stock > 10 %}
  <p>Plenty in stock</p>
{% elsif stock > 0 %}
  <p>Low stock, hurry!</p>
{% else %}
  <p>Out of stock</p>
{% endif %}
```

**Try this now.** Type this code into your Custom Liquid box, then save.

**What you should see.** Since `stock` is set to 0, you should see the sentence "Out of stock" on your storefront.

There is also a tag called `unless`, which works like the word `if`, but written the opposite way around. It means, unless something is true, do this.

```liquid
{% unless is_open %}
  <p>Sorry, we're closed.</p>
{% endunless %}
```

### A common mistake that almost every beginner makes at first

In Liquid, only two things are treated as false. These are the word `false` itself, and the idea of nothing at all, which Liquid calls `nil`. Every other value, including the number 0 and an empty piece of text, is treated as true. This surprises many people, since in some other coding languages, 0 or empty text is treated as false.

```liquid
{% assign count = 0 %}
{% if count %}
  This WILL print, even though count is 0!
{% endif %}
```

**Try this now.** Type the code above into your Custom Liquid box, then save. Even though this may feel wrong, you should see the sentence "This WILL print, even though count is 0!" on your storefront. This proves that Liquid treats the number 0 as true.

If you actually want to check whether something is empty, you should compare it directly, instead of only checking whether it exists.

```liquid
{% if count == 0 %}
  <p>Nothing here yet.</p>
{% endif %}
```

**Now try this small task on your own, before moving on.** Write an `if` and `else` block that prints the words "Big number" when a variable called `x` is greater than 100, and prints the words "Small number" otherwise. First set `x` to 5 and check the result, then change `x` to 500 and check the result again.

---

## Building block four: tags used for repeating, called loops

The tag called `for` repeats a block of code once for every item inside a list.

```liquid
{% assign fruits = "apple, banana, cherry" | split: "," %}

{% for fruit in fruits %}
  <p>{{ fruit }}</p>
{% endfor %}
```

The word `split` takes one piece of text and turns it into a list. This is another filter, and it will be explained properly in Step 03. For now, please just trust that it works as shown.

**Try this now.** Type the code above into your Custom Liquid box, then save.

**What you should see.** On your storefront, you should see three separate lines of text, showing the words "apple", "banana", and "cherry", one after another.

Here are two extra pieces that are useful to know right away.

The tag `{% else %}`, when placed inside a loop, only runs if the list was completely empty. This gives you a free way to show a helpful message instead of a blank space.

```liquid
{% for fruit in fruits %}
  <p>{{ fruit }}</p>
{% else %}
  <p>No fruits found.</p>
{% endfor %}
```

The word `forloop.index` tells you which repeat you are currently on, starting from the number 1.

```liquid
{% for fruit in fruits %}
  <p>{{ forloop.index }}. {{ fruit }}</p>
{% endfor %}
```

**Try this now.** Type the code above into your Custom Liquid box, then save.

**What you should see.** On your storefront, you should see the lines "1. apple", "2. banana", and "3. cherry".

**Now try this small task on your own, before moving on.** Create a list containing three made up product names of your choice. Then loop over that list, and print each name with a number in front of it, similar to the example above.

---

## The exercise for this step

This exercise asks you to combine everything from this lesson into one block of Liquid code. You will type this code into the same Custom Liquid box you used throughout this lesson.

Follow these steps in order.

1. Open the Theme Editor, in the same way described at the start of this lesson, and open the Custom Liquid box you have been using, or add a new one if needed.
2. Delete any old test code that is currently inside the box, so you are starting with an empty box.
3. Create a variable that holds a list of at least four made up product names. Use the `split` method shown above to do this.
4. Below that, write a loop that goes through your list and prints every name, with a number in front of it, using `forloop.index`.
5. Below that, create a separate variable that holds a fake stock count, as a plain number.
6. Below that, write an `if`, `elsif`, and `else` block, using the same logic shown in the practice section above, to print "Plenty in stock", "Low stock", or "Out of stock" depending on the number you chose.
7. Set your stock number to exactly 0 at least once while testing, and confirm for yourself that using `{% if stock %}` alone, without comparing it to a number, would have shown the wrong message. Write one short sentence, as a comment in your code or on paper, explaining why this happens. You can write a comment in Liquid using `{% comment %} your text here {% endcomment %}`.
8. Click Save, and check your storefront preview to confirm everything prints correctly.

**When you are done, check your work here:** [solution.md](./solution.md)

---

**Next step:** [Step 03, Liquid basics, objects and filters](../step03_liquid_objects_and_filters)
