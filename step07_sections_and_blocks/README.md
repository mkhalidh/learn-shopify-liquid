# Step 07: Sections, Blocks, and the Theme Editor

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

**Time needed:** 4 to 5 hours
**What you need before this step:** [Step 06, The Admin panel and how data reaches your code](../step06_admin_and_data)
**Next step:** [Step 08, Adding your own custom data](../step08_metafields_and_metaobjects)

---

This is where most of your day to day work as a theme developer actually happens. Everything before this lesson helped you build your understanding, and taught you the basic Liquid words such as variables, tags, objects, and filters, in Steps 02 to 04. In this lesson, you will finally combine all of it into something a real store owner would actually use, which is a custom page piece that they can edit themselves, without touching any code.

**Before you continue.** If the ideas of `if` and `for`, or reading a value using a dot, such as `section.settings.something`, or using a filter such as `default`, do not feel comfortable to you yet, it is worth going back and reviewing [Step 02](../step02_liquid_basics_variables_and_tags) and [Step 03](../step03_liquid_objects_and_filters) first. This lesson expects those ideas to feel natural to you, since you will be writing them constantly from now on.

## How you will be working from now on

Starting with this lesson, you will build your own section files using VS Code, inside the dawn folder you downloaded in Step 05, while `shopify theme dev` is running in your terminal. If that terminal window is not currently open and running, open it now, go to your dawn folder, and type `shopify theme dev`, then press Enter, before continuing.

## The parts that make up a section file

A section file is made of two parts. The first part is your HTML and Liquid code, which decides what actually appears on the page. The second part is a block at the very bottom of the file, starting with `{% schema %}`, which decides what settings a store owner sees inside the Theme Editor. This schema works like a form that Shopify builds automatically for you. You simply write down, for example, that this section has a text field called `heading`, and a color picker called `bg_color`, and Shopify creates that entire form for you, without you needing to build any admin screens yourself.

```liquid
<div style="background: {{ section.settings.bg_color }}">
  <h2>{{ section.settings.heading }}</h2>
</div>

{% schema %}
{
  "name": "Custom Hero",
  "settings": [
    { "type": "text", "id": "heading", "label": "Heading", "default": "Welcome" },
    { "type": "color", "id": "bg_color", "label": "Background color", "default": "#ffffff" }
  ]
}
{% endschema %}
```

Notice how the word `heading`, used as an `id` inside the settings list, is the exact same word used when reading the value back, as `section.settings.heading`. The schema is the agreement between what the store owner sees inside the Theme Editor, and what your code is able to use. This is the same idea of reading a value using a dot, which you learned in Step 03, just now applied to settings that you defined yourself, instead of settings that Shopify already built for you.

## The common types of settings you can use

| Setting type | What it looks like to the store owner | How you read it in your code |
|---|---|---|
| `text` | A single line text box | `section.settings.my_field`, which gives you a piece of text |
| `richtext` | A text box with formatting buttons | `section.settings.my_field`, which gives you a piece of formatted HTML text |
| `color` | A color picker | `section.settings.my_field`, which gives you a color code |
| `image_picker` | A button to upload or choose an image | `section.settings.my_field`, which gives you an image |
| `checkbox` | An on and off switch | `section.settings.my_field`, which gives you either true or false |
| `range` | A slider | `section.settings.my_field`, which gives you a number |
| `select` | A dropdown list of choices | `section.settings.my_field`, which gives you the piece of text for whichever choice was picked |
| `url` | A tool for picking a link | `section.settings.my_field`, which gives you a web address |

If you ever need a setting type that is not listed here, you can find the full list on the official page, [shopify.dev section schema](https://shopify.dev/docs/storefronts/themes/architecture/settings/input-settings).

## Blocks, which are repeatable pieces inside a section

A section can also define a list called `blocks` inside its schema, for example a block type called feature, with an icon and some text. You then loop over `section.blocks` inside your code, using the exact same `{% for %}` loop you learned in Step 02, except this time you are looping over blocks instead of products.

```liquid
<div class="features">
  {% for block in section.blocks %}
    <div class="feature" {{ block.shopify_attributes }}>
      <img src="{{ block.settings.icon | image_url: width: 64 }}" alt="">
      <p>{{ block.settings.text }}</p>
    </div>
  {% endfor %}
</div>

{% schema %}
{
  "name": "Feature Row",
  "blocks": [
    {
      "type": "feature",
      "name": "Feature",
      "settings": [
        { "type": "image_picker", "id": "icon", "label": "Icon" },
        { "type": "text", "id": "text", "label": "Feature text" }
      ]
    }
  ],
  "presets": [{ "name": "Feature Row" }]
}
{% endschema %}
```

Store owners can add, remove, and reorder these blocks inside the Theme Editor without writing any code at all. This is how a store owner might build a row with three features, simply by clicking a button labeled Add block three times. Two small details are worth knowing here. The part written as `block.shopify_attributes` adds some hidden information that the Theme Editor needs, so it can highlight and select each block correctly while editing. You should always include it on the main wrapping element of each block. The part written as `"presets"` is what makes your section show up inside the list when a store owner clicks Add section inside the Theme Editor. Without at least one preset listed, your section can still exist, but a store owner will not be able to find it and add it themselves.

## How a schema and a template work together

You may remember from [Step 05](../step05_theme_anatomy) that a file inside the `templates` folder simply lists which sections appear on a page, and in what order. When a section includes `"presets"` inside its schema, it becomes something a store owner can add for themselves, directly from the Theme Editor, without you ever needing to edit that template file by hand. This is the real, no code experience that Shopify offers store owners, and it works entirely because of the schema you write.

---

## Practice before the exercise

Before trying the full exercise, please build one very small practice section first. This will help you get comfortable with the steps of creating, adding, and testing a section, before you try something bigger.

Follow these steps in order.

1. Open VS Code, and inside it, open your dawn folder if it is not already open.
2. In the file list on the left side of VS Code, find the folder called `sections`, and click on it to open it.
3. Right click on the `sections` folder, and choose the option to create a new file.
4. Name the new file exactly `announcement-bar.liquid`, and press Enter.
5. Click on this new, empty file to open it for editing.
6. Type or paste the following code into the file exactly as shown.

```liquid
<p style="text-align:center;">{{ section.settings.message | default: "Free shipping on all orders!" }}</p>

{% schema %}
{
  "name": "Announcement Bar",
  "settings": [
    { "type": "text", "id": "message", "label": "Message" }
  ],
  "presets": [{ "name": "Announcement Bar" }]
}
{% endschema %}
```

7. Save the file, by pressing Ctrl and S together on Windows, or Command and S together on a Mac.
8. Open your Admin panel in your browser, click Online Store, click Themes, and click Customize, on the same theme that is connected to `shopify theme dev`.
9. Near the top of the sections list on the left side of the Theme Editor, click the button labeled Add section.
10. In the list that appears, look for the name Announcement Bar, and click on it to add it to the page.

**What you should see.** A new bar should appear on your homepage, showing the sentence "Free shipping on all orders!". Click on this new section inside the Theme Editor's sidebar, find the setting called Message, and type something different into it. As you type, the text shown on the page should update to match what you typed. If this works correctly, you are ready to try the full exercise below.

## The exercise for this step

Build two brand new custom sections. Please write these yourself, rather than copying an existing section from inside the dawn folder, even if your version is simple.

The first section should be a hero banner, containing a heading, a subheading, and a button, where the button has its own text and its own link address.

The second section should be an image next to some text, placed side by side.

Both sections must follow these rules. Each section must have at least three settings that a store owner can change. At least one of the two sections must also include a block type that can be repeated, for example the hero banner could allow repeatable small badges, or the image and text section could allow repeatable paragraphs of text.

Follow these steps to build and test them.

1. Inside the `sections` folder in VS Code, create a new file for your hero banner, and give it a sensible name, such as `custom-hero.liquid`.
2. Write the HTML and Liquid code for the hero banner, followed by a `{% schema %}` block that defines its settings, and if you are adding blocks to this section, its block type as well. You can use the practice example above, and the code examples earlier in this lesson, as a guide for how to structure this.
3. Save the file.
4. Repeat steps one to three for your second section, the image and text section, giving it a sensible file name such as `image-text-split.liquid`.
5. Open the Theme Editor in your browser, click Add section, and add both of your new sections to your homepage.
6. Click on each setting inside the Theme Editor's sidebar, and change its value. Confirm that every single setting you created actually changes something visible on the page.
7. If you added a repeatable block type, click the Add block button a few times, and confirm that each new block can be edited on its own, separately from the others.

**When you are done, check your work here:** [solution.md](./solution.md)

---

**Next step:** [Step 08, Adding your own custom data](../step08_metafields_and_metaobjects)
