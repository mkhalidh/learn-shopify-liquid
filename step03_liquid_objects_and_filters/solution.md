# Step 03: Solution and Answer Key

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

## The full code for this exercise

```liquid
{% assign price_in_cents = 1999 %}
<p>{{ price_in_cents | money }}</p>

{% assign description = "" %}
<p>{{ description | default: "No description available." }}</p>

{% assign title = "the blue mug" %}
<p>{{ title | capitalize }}</p>

{% assign product_titles = "Mug, Plate, Bowl" | split: ", " %}
<p>{{ product_titles | size }} products</p>
```

## Step by step instructions to try this yourself

1. Log in to Admin, click Online Store, click Themes, and click Customize.
2. Open your Custom Liquid block from earlier in this lesson, or add a new one.
3. Remove any old code, and paste in the full code shown above.
4. Click Save.
5. View your storefront preview.

## What you should see on the screen

```
$19.99

No description available.

The blue mug

3 products
```

## Explaining each result

The first line shows $19.99, because the `money` filter reads the number 1999 as 19 dollars and 99 cents, and formats it using your store's currency settings.

The second line shows the backup message, because the `description` variable was set to an empty piece of text, so the `default` filter replaced it with the message you provided.

The third line shows "The blue mug", with only the letter T capitalized. This is because `capitalize` only changes the very first letter of the whole piece of text, not the first letter of every word.

The fourth line shows "3 products", because the list held three items, Mug, Plate, and Bowl, and the `size` filter counted them.

## A common mistake to watch for

Many beginners expect `capitalize` to make every single word start with a capital letter, giving a result like "The Blue Mug". This is not what it does. It only capitalizes the first letter of the entire piece of text, giving a result like "The blue mug". This is a normal thing to get confused by the first time, so do not worry if this happened to you.

**Next step:** [Step 04, Liquid practice lab](../step04_liquid_practice_lab)
