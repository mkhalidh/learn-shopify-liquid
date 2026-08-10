# Step 02: Solution and Answer Key

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

## The full code for this exercise

Here is the complete code, written the way it should look once every part of the exercise has been finished. You can type this exactly into your Custom Liquid box to check your own version against it.

```liquid
{% assign product_names = "Blue Mug, Red Mug, Green Mug, Yellow Mug" | split: ", " %}

{% for name in product_names %}
  <p>{{ forloop.index }}. {{ name }}</p>
{% endfor %}

{% assign stock_count = 0 %}

{% if stock_count > 10 %}
  <p>Plenty in stock</p>
{% elsif stock_count > 0 %}
  <p>Low stock</p>
{% else %}
  <p>Out of stock</p>
{% endif %}

{% comment %}
  I did not write "if stock_count" by itself, because in Liquid, the number 0 counts as true.
  Only the word false, and nil, which means nothing at all, count as false.
  So "if stock_count" would have shown the wrong message even when stock_count was 0.
  Instead, I compared the number directly, using "stock_count > 0" and similar comparisons.
{% endcomment %}
```

## Step by step instructions to try this yourself

1. Log in to your store's Admin panel, click Online Store, click Themes, and click Customize on your current theme.
2. Click on a section on your homepage, click Add block, and choose Custom Liquid. If you already have one from earlier in this lesson, you can reuse it instead.
3. Click inside the text box, remove anything that is already there, and paste the full code shown above.
4. Click the Save button at the top of the screen.
5. Look at your storefront preview.

## What you should see on the screen

```
1. Blue Mug
2. Red Mug
3. Green Mug
4. Yellow Mug

Out of stock
```

## What to check if your result looks different

If your list printed nothing at all, check the text you used with `split`. The piece of text between the quotes must exactly match how your list is separated. In the example above, this is a comma followed by a space, written as `", "`.

If your stock message always shows "Plenty in stock" no matter what number you use, you have probably written `{% if stock_count %}` on its own, instead of writing a full comparison such as `{% if stock_count > 10 %}`. Please read the comment box above the exercise again, since this is the exact mistake it warns you about.

If `forloop.index` printed nothing, or gave you an error, remember that it only works while you are inside a `{% for %}` loop. It cannot be used outside of one.

**Next step:** [Step 03, Liquid basics, objects and filters](../step03_liquid_objects_and_filters)
