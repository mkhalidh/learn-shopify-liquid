# Step 07: Solution and Answer Key

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

## The first file, a hero banner with repeatable badge blocks

Create a file named `custom-hero.liquid` inside the `sections` folder, and put the following code inside it.

```liquid
<div class="hero" style="background: {{ section.settings.bg_color | default: '#f4f4f4' }}; text-align:center; padding:60px 20px;">
  <h1>{{ section.settings.heading | default: "Welcome to our store" }}</h1>
  <p>{{ section.settings.subheading | default: "Great products, honest prices." }}</p>

  {% if section.settings.button_label != blank %}
    <a href="{{ section.settings.button_link }}">{{ section.settings.button_label }}</a>
  {% endif %}

  <div class="hero-badges">
    {% for block in section.blocks %}
      <span class="badge" {{ block.shopify_attributes }}>{{ block.settings.badge_text }}</span>
    {% endfor %}
  </div>
</div>

{% schema %}
{
  "name": "Custom Hero",
  "settings": [
    { "type": "text", "id": "heading", "label": "Heading", "default": "Welcome to our store" },
    { "type": "text", "id": "subheading", "label": "Subheading" },
    { "type": "text", "id": "button_label", "label": "Button label" },
    { "type": "url", "id": "button_link", "label": "Button link" },
    { "type": "color", "id": "bg_color", "label": "Background color", "default": "#f4f4f4" }
  ],
  "blocks": [
    {
      "type": "badge",
      "name": "Badge",
      "settings": [
        { "type": "text", "id": "badge_text", "label": "Badge text" }
      ]
    }
  ],
  "presets": [{ "name": "Custom Hero" }]
}
{% endschema %}
```

## The second file, an image next to text

Create a file named `image-text-split.liquid` inside the `sections` folder, and put the following code inside it.

```liquid
<div class="split-section" style="display:flex; align-items:center; gap:32px;">
  <div class="split-image">
    {% if section.settings.image %}
      <img src="{{ section.settings.image | image_url: width: 600 }}" alt="{{ section.settings.heading }}">
    {% endif %}
  </div>
  <div class="split-text">
    <h2>{{ section.settings.heading | default: "About this product" }}</h2>
    <div>{{ section.settings.body }}</div>
  </div>
</div>

{% schema %}
{
  "name": "Image + Text Split",
  "settings": [
    { "type": "image_picker", "id": "image", "label": "Image" },
    { "type": "text", "id": "heading", "label": "Heading" },
    { "type": "richtext", "id": "body", "label": "Body text" }
  ],
  "presets": [{ "name": "Image + Text Split" }]
}
{% endschema %}
```

## Why the first section has five settings, and the second has three

The exercise asked for at least three settings on each section, and asked for at least one of the two sections to include a repeatable block type. The hero banner comfortably passes the settings requirement, and also satisfies the block requirement. The image and text section only needed to reach the settings requirement, so it was kept simpler on purpose. There is no single correct number of settings beyond the minimum. Adding more settings simply gives the store owner more control, but it also makes your schema more complex to write and maintain.

## Step by step instructions to test both sections

1. Save both files inside VS Code.
2. Open your Admin panel in your browser, click Online Store, click Themes, and click Customize.
3. Click the Add section button, and look for Custom Hero in the list. Click it to add it to your page.
4. Click the Add section button again, and look for Image + Text Split. Click it to add it as well.
5. Click on the Custom Hero section inside the sidebar, and try changing each of its settings, one at a time. Watch the preview update after each change.
6. Click the Add block button inside the Custom Hero section a few times, and confirm that each new badge can be given its own separate text.
7. Click on the Image + Text Split section, and try changing its settings as well.

## What "done" looks like

Both sections should appear inside the Add section list, shown using the name you gave them inside the schema, such as Custom Hero, rather than the file name you used. Every setting you wrote should appear as something you can edit inside the Theme Editor's sidebar once that section is selected. Changing any setting, such as the heading text or the background color, should update the live preview immediately, without needing to reload the page. For the section that has blocks, clicking Add block should add a new, separate copy each time, and each one's own settings, such as its badge text, should be editable on its own, without affecting the others.

## Common mistakes and how to fix them

If your section does not appear inside the Add section list at all, you are most likely missing the `"presets"` part of the schema. Without it, Shopify has no starting configuration to offer when a store owner tries to add the section fresh.

If one of your settings does not appear, or does not seem to do anything, check that the `"id"` you used inside the schema exactly matches the word you used when reading it back in your code, written as `section.settings.that_exact_id`. A small spelling mistake here will not show an error message. It will simply show nothing at all.

If your block settings are not updating separately for each block, make sure you are reading `block.settings.x` inside your loop, and not `section.settings.x` by mistake. Only `block.settings` gives you the value that belongs to that one specific block.

**Next step:** [Step 08, Adding your own custom data](../step08_metafields_and_metaobjects)
