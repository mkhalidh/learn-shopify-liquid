# Step 08: Solution and Answer Key

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

## Part one, showing the two metafields on the product page

Add the following code near the top of your product section file, such as `main-product.liquid`.

```liquid
{% if product.metafields.custom.material != blank %}
  <p><strong>Material:</strong> {{ product.metafields.custom.material }}</p>
{% endif %}

{% if product.metafields.custom.care_instructions != blank %}
  <div class="care-instructions">
    <strong>Care instructions:</strong>
    {{ product.metafields.custom.care_instructions }}
  </div>
{% endif %}
```

To test this, open one product where both fields are filled in, and confirm both lines appear. Then open a different product where you left `care_instructions` empty, and confirm that only the Material line appears, with the Care instructions block missing completely, rather than showing up empty.

## Part two, the testimonials section

Create a new file named `testimonials.liquid` inside the `sections` folder, and put the following code inside it.

```liquid
<div class="testimonials">
  {% assign testimonials = shop.metaobjects.testimonial.values %}
  {% for testimonial in testimonials %}
    <blockquote>
      <p>"{{ testimonial.quote.value }}"</p>
      <cite>{{ testimonial.name.value }}, {{ testimonial.rating.value }} stars</cite>
    </blockquote>
  {% else %}
    <p>No testimonials yet.</p>
  {% endfor %}
</div>

{% schema %}
{
  "name": "Testimonials",
  "presets": [{ "name": "Testimonials" }]
}
{% endschema %}
```

You may notice that this schema has no `"settings"` list at all. This is on purpose. All of the actual content comes from the testimonial entries you created inside Admin, so there is nothing for a store owner to type directly into this section's settings. This is the entire point of using a metaobject here. A store owner can manage all of the testimonials without ever needing to open this section's settings panel.

## Step by step instructions to test both parts

1. Save both files inside VS Code.
2. Open your storefront preview, and visit a product page where both metafields are filled in. Confirm both lines of text appear correctly.
3. Visit a different product page, one where you left the care instructions field empty. Confirm that only the material line appears.
4. Open the Theme Editor, click Add section, find Testimonials in the list, and click it to add it to your homepage.
5. Look at the homepage preview, and confirm all three of your testimonial entries appear, each showing its own name, quote, and rating.

## What "done" looks like

Both metafields should be defined inside Admin, under Settings, then Custom data, then Products, and both should be filled in on at least one product. Leaving a metafield empty on a different product should make its entire block disappear from that product's page, rather than showing an empty box. The Testimonial metaobject type should be defined with the three fields, name, quote, and rating, should have three real entries filled in, and your new section should show all three, without any testimonial text being typed directly into the Liquid file itself.

## Common mistakes and how to fix them

If a metafield shows nothing at all, even though you filled it in, check the namespace being used. The word `custom` is the default namespace that Admin uses for metafields you create through its own screens, but if a field was created differently, it might use a different namespace, and `product.metafields.custom.x` would not be able to find it. You can check the exact namespace shown on the Custom data screen inside Admin.

If `shop.metaobjects.testimonial.values` shows nothing at all, make sure the metaobject type's handle is spelled exactly as `testimonial`, in lowercase letters, matching what is shown inside Admin, under Settings, then Custom data, then Metaobject definitions. This part of the code is sensitive to both spelling and capital letters.

**Next step:** [Step 09, Products, collections, the cart, and forms](../step09_product_collection_cart)
