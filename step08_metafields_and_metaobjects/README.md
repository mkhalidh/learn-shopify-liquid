# Step 08: Adding Your Own Custom Data

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

**Time needed:** 3 hours
**What you need before this step:** [Step 07, Sections, blocks, and the Theme Editor](../step07_sections_and_blocks)
**Next step:** [Step 09, Products, collections, the cart, and forms](../step09_product_collection_cart)

---

## Before you continue

This lesson asks you to edit files inside your dawn folder again, the same way you did in Step 07. Open a terminal, move into your dawn folder using `cd dawn`, and type `shopify theme dev`, then press Enter, if that is not already running. Keep this terminal window open for the rest of this lesson.

## Why you need this

Products, collections, and pages only come with a fixed set of built in fields. Real stores almost always need something extra, such as a material, some care instructions, nutritional information, or a custom spec sheet. Shopify gives you two ways to add this extra information.

The first way is called a metafield. A metafield lets you attach a new, custom field onto something that already exists, such as a product. It is similar to adding a new column onto a table that you do not otherwise control. An example would be `product.metafields.custom.material`.

The second way is called a metaobject, and it goes further. A metaobject lets you create an entirely new, reusable type of content, similar to creating your own brand new table. This is useful for things that are not products at all, such as frequently asked questions, testimonials, or team member profiles.

## How this new data reaches your code

Once a metafield has been created, using Admin, then Settings, then Custom data, and it has been filled in with a real value, you can read it using a dot, in exactly the same way you learned in Step 03, just with one extra layer.

```liquid
{{ product.metafields.custom.material }}

{% if product.metafields.custom.care_instructions != blank %}
  <div class="care-instructions">
    {{ product.metafields.custom.care_instructions }}
  </div>
{% endif %}
```

This follows the exact same pattern you learned in [Step 06](../step06_admin_and_data), where filling in a value inside Admin makes it automatically available inside your code, with nothing else needed. The only difference here is that this field did not already exist inside Shopify. You created it yourself.

Metaobjects work in a similar way, but you read them using a slightly different starting point. A metaobject definition is similar to a type or a category, and each entry you create is one example of that type.

```liquid
{% assign testimonials = shop.metaobjects.testimonial.values %}
{% for testimonial in testimonials %}
  <blockquote>
    <p>{{ testimonial.quote.value }}</p>
    <cite>{{ testimonial.name.value }}, {{ testimonial.rating.value }} stars</cite>
  </blockquote>
{% endfor %}
```

The exact way you read a metaobject can change slightly depending on how you are using it, for example whether you are reading it directly by its type, or through a metafield on another item that points to it. If you run into specific questions later, the official page, [shopify.dev metaobjects documentation](https://shopify.dev/docs/apps/build/custom-data/metaobjects), covers every detail. The main idea stays the same in every case. You create a custom type, you fill it in using Admin, and then you use it inside your code.

## Deciding whether you need a metafield or a metaobject

| Your situation | What to use |
|---|---|
| You need one extra field on something that already exists, such as a product, a page, or a collection | Use a metafield |
| You need a completely new kind of content that is not tied to one single product, such as testimonials, team members, or frequently asked questions | Use a metaobject |
| You need a structured piece of information that a product should point to, such as that product's own size guide | Use a metaobject, and connect it to the product using a metafield |

---

## Practice before the exercise

Follow these steps to try creating and using your very first metafield.

1. Log in to Admin, click Settings, then click Custom data.
2. Click Products, then click Add definition.
3. Give it the name Material, choose the type Single line text, and click Save.
4. Open any one of your products, scroll down to find the new Material field near the bottom of the page, and type in a value such as "100% cotton". Click Save.
5. Open the `sections` folder inside VS Code, find the file used for showing a single product, which is usually named something close to `main-product.liquid`, and open it.
6. Near the top of the file, without deleting any existing code, add the following line.

```liquid
<p>Material: {{ product.metafields.custom.material | default: "Not specified" }}</p>
```

7. Save the file.

**What you should see.** On the product page for the product you just edited, you should see the sentence "Material: 100% cotton". If you visit a different product's page, one where you have not filled in this field, you should instead see the sentence "Material: Not specified".

## The exercise for this step

Follow these steps in order.

1. Go back to Admin, then Settings, then Custom data, then Products, and create a second metafield definition. Name it Care instructions, and give it the type Multi line text.
2. Fill in a value for this new field on at least one of your products.
3. Inside the same product section file you edited above, add code for both metafields, `material` and `care_instructions`, but this time, only show each one if it actually has a value. You already learned how to check whether something is blank, back in Step 02 and Step 03.
4. Save the file, and check two different products on your storefront preview, one where both fields are filled in, and one where they are left empty, to confirm the blocks only appear when there is real information to show.
5. Go back to Admin, then Settings, then Custom data, and this time click Metaobject definitions, then click Add definition.
6. Name this new type Testimonial, and give it three fields, one called Name with the type Single line text, one called Quote with the type Multi line text, and one called Rating with the type Number.
7. Click Save, then create three separate testimonial entries, filling in a name, a quote, and a rating for each one.
8. Following the same steps you learned in Step 07, create a brand new section file, and give it a sensible name such as `testimonials.liquid`. Inside it, write a loop that goes through all of your testimonial entries and displays each one.
9. Add this new section to your homepage using the Theme Editor, and confirm that all three of your testimonials appear correctly.

**When you are done, check your work here:** [solution.md](./solution.md)

---

**Next step:** [Step 09, Products, collections, the cart, and forms](../step09_product_collection_cart)
