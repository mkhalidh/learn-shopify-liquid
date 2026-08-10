# Step 12a: A Blank Theme, and the Shared Layout

**Instructor:** Muhammad Khalid Hussain. [Portfolio](https://web-sepia-zeta-76e1668kme.vercel.app/)

**Time needed:** 3 to 4 hours
**What you need before this step:** [Step 07, Sections, blocks, and the Theme Editor](../../step07_sections_and_blocks)
**Next sub-step:** [12b, The homepage](../step12b_homepage)

---

## What we are doing in this sub-step, and why

Every page we build for the rest of this module needs two things that never change: the navigation bar at the top, and the footer at the bottom. In Step 05, you learned that this shared part lives inside `layout/theme.liquid`. In this sub-step, we are going to create a completely empty Shopify theme by hand, with no Dawn code inside it at all, and build that shared layout, matching the header and footer from the Figma file.

## Part 1: Why we are not using `shopify theme init` this time

You might expect to use the same command from Step 05, `git clone` or `shopify theme init`, to get started. We are not doing that here, on purpose. Both of those commands give you Shopify's Dawn theme already built for you. Since the entire point of this module is learning to build a theme with nothing borrowed, we are going to create every required file ourselves, by hand, so you understand exactly what a theme is truly made of, with nothing hidden.

## Part 2: Creating the empty theme folder structure

1. Open a terminal, and move to wherever you keep your projects, for example your Desktop or a folder called Projects.
2. Create a new folder for this project, and move into it.

```bash
mkdir figma-shop-theme
cd figma-shop-theme
```

3. Inside this folder, create the exact folders a Shopify theme expects, the same names you learned about back in Step 05.

```bash
mkdir layout templates sections snippets assets config locales
```

**What you should see.** If you open this folder in VS Code now, you should see seven empty folders, named exactly `layout`, `templates`, `sections`, `snippets`, `assets`, `config`, and `locales`, and nothing else yet.

## Part 3: Creating the smallest set of files Shopify actually requires

A Shopify theme will not run at all unless a few specific files exist, even if they are mostly empty. Let us create each one now.

1. Inside `config`, create a new file named `settings_schema.json`, and put the following inside it. This is the absolute minimum this file is allowed to contain.

```json
[
  {
    "name": "theme_info",
    "theme_name": "Figma Shop Theme",
    "theme_author": "You",
    "theme_version": "1.0.0"
  }
]
```

2. Inside `locales`, create a new file named `en.default.json`, and put just this inside it, for now.

```json
{}
```

3. Inside `templates`, create a new file named `index.json`. This file decides what shows up on your homepage. For now, we will point it at a temporary placeholder section, since we have not built the real homepage yet, that comes in sub-step 12b.

```json
{
  "sections": {
    "main": {
      "type": "placeholder"
    }
  },
  "order": ["main"]
}
```

4. Inside `sections`, create a file named `placeholder.liquid`, and put this inside it.

```liquid
<div style="padding: 120px 20px; text-align: center;">
  <p>The homepage is coming in sub-step 12b.</p>
</div>

{% schema %}
{ "name": "Placeholder" }
{% endschema %}
```

**What you should see.** Your theme now has the smallest possible set of files needed for Shopify to accept it as a real theme, even though it does nothing useful yet.

## Part 4: Connecting this new, empty theme to your development store

1. In your terminal, while inside the `figma-shop-theme` folder, run the following command.

```bash
shopify theme dev
```

2. The first time you run this, it will ask you to log in and choose your development store, the same way it did in Step 05.
3. Once it starts, open the local preview link it gives you.

**What you should see.** A nearly blank white page, showing only the sentence "The homepage is coming in sub-step 12b." If you see that sentence, your brand new, empty theme is successfully running, connected to your real store.

---

## Part 5: Building the shared layout file

Now we build the file that wraps every single page, `layout/theme.liquid`. This is the file you learned about in Step 05, the picture frame that every page sits inside.

1. Inside `layout`, create a new file named `theme.liquid`, and put the following inside it.

```liquid
<!doctype html>
<html lang="{{ request.locale.iso_code }}">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>
      {{ page_title }}
      {%- unless page_title contains shop.name %} - {{ shop.name }}{% endunless -%}
    </title>

    {% if page_description %}
      <meta name="description" content="{{ page_description | escape }}">
    {% endif %}

    {{ content_for_header }}

    {{ 'base.css' | asset_url | stylesheet_tag }}
  </head>

  <body>
    {% section 'header' %}

    <main id="MainContent">
      {{ content_for_layout }}
    </main>

    {% section 'footer' %}
  </body>
</html>
```

Two lines here are worth explaining, since they are new.

The line `{{ content_for_header }}` is required by Shopify on every theme. It quietly inserts some tracking and configuration code that Shopify itself needs, for things like analytics and installed apps, to work correctly. You do not need to understand everything it does, you just always need to include it, once, inside your `<head>` tag.

The line `{{ 'base.css' | asset_url | stylesheet_tag }}` loads a CSS file from your `assets` folder. We have not created that file yet, so let us do that now.

2. Inside `assets`, create a new, empty file named `base.css`. We will fill this in as we build the header and footer next.

## Part 6: The two fonts this design actually uses, and a licensing note

Before building anything, it is worth knowing exactly which fonts this design uses, and why we are not using the exact same font files.

Looking closely at the Figma file's text layers, the heading font is called **Integral CF**, a bold, condensed, geometric font, and the body and navigation font is called **Satoshi**, a clean, regular weight grotesk.

Here is an important, very real lesson about working from a Figma file, one you will run into constantly as a working developer. **Integral CF is a paid, commercial font**, not something you are allowed to embed on a live website for free. Satoshi, on the other hand, is completely free to use, even commercially, through a site called [Fontshare](https://www.fontshare.com).

Since this course has a strict $0 budget, we are going to make a real, professional substitution. For Satoshi, we use the real thing, it is free. For Integral CF, we substitute a free, similarly bold, condensed display font called **Clash Display**, also from Fontshare, which has a very close visual feel. This exact situation, a designer using a paid font you are not able to license, happens all the time in real client work, and swapping in a close, free alternative is a completely normal, professional solution, as long as you check you are allowed to use the replacement font commercially, which Fontshare's fonts are.

1. Open [fontshare.com](https://www.fontshare.com), search for **Satoshi**, and copy the CSS embed link it gives you. Do the same for **Clash Display**.
2. Add both links inside the `<head>` of your `layout/theme.liquid` file, just above the line that loads `base.css`.

```liquid
<link rel="stylesheet" href="[the Satoshi link you copied]">
<link rel="stylesheet" href="[the Clash Display link you copied]">
```

## Part 7: Building the header, matching the Figma navigation bar exactly

The header in this design is actually two stacked pieces: a thin announcement bar across the very top, and the main navigation bar below it. Here is exactly what the real file contains, confirmed directly from the design file itself, not guessed.

- **Announcement bar:** the text "Sign up and get 20% off to your first order. Sign Up Now", with a small close icon on the right.
- **Logo:** "SHOP.CO", in Clash Display, bold, 32px, black.
- **Navigation links:** Shop, On Sale, New Arrivals, and Brands, in Satoshi, regular weight, 16px, black.
- **Search bar:** a pill shaped bar with a light gray background, `#F0F0F0`, containing the placeholder text "Search for products...", in a faded black, `rgba(0,0,0,0.4)`.
- **Icons:** a cart icon and an account icon, on the far right.

1. Inside `sections`, create a new file named `header.liquid`, and put the following inside it.

```liquid
<div class="announcement-bar">
  <p>{{ section.settings.announcement_text }}</p>
</div>

<header class="site-header">
  <a href="/" class="site-header__logo">{{ section.settings.logo_text }}</a>

  <nav class="site-header__nav">
    {% for link in linklists[section.settings.menu].links %}
      <a href="{{ link.url }}">{{ link.title }}</a>
    {% endfor %}
  </nav>

  <form action="/search" method="get" class="site-header__search">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="7"></circle><line x1="21" y1="21" x2="16.65" y2="16.65"></line></svg>
    <input type="search" name="q" placeholder="Search for products...">
  </form>

  <div class="site-header__icons">
    <a href="/account" aria-label="Account">
      <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path><circle cx="12" cy="7" r="4"></circle></svg>
    </a>
    <a href="/cart" aria-label="Cart, {{ cart.item_count }} items" class="site-header__cart">
      <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="9" cy="21" r="1"></circle><circle cx="20" cy="21" r="1"></circle><path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"></path></svg>
      {% if cart.item_count > 0 %}
        <span class="site-header__cart-count">{{ cart.item_count }}</span>
      {% endif %}
    </a>
  </div>
</header>

{% schema %}
{
  "name": "Header",
  "settings": [
    { "type": "text", "id": "announcement_text", "label": "Announcement bar text", "default": "Sign up and get 20% off to your first order. Sign Up Now" },
    { "type": "text", "id": "logo_text", "label": "Logo text", "default": "SHOP.CO" },
    { "type": "link_list", "id": "menu", "label": "Navigation menu", "default": "main-menu" }
  ]
}
{% endschema %}
```

Notice the line `{% for link in linklists[section.settings.menu].links %}`. This uses the exact same `linklists` object you learned about in Step 06, except this time, instead of it being hardcoded to always use the store's main menu, we made it a setting, so a store owner can choose a different menu if they ever need to.

2. Add the following CSS to the bottom of your `base.css` file. Every value here, the exact colors, sizes, and spacing, comes directly from measuring the real Figma file, not a guess.

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: 'Satoshi', sans-serif;
  color: #000008;
}

h1, h2, h3, .site-header__logo {
  font-family: 'Clash Display', sans-serif;
}

.announcement-bar {
  text-align: center;
  padding: 10px;
  font-size: 14px;
}

.site-header {
  display: flex;
  align-items: center;
  gap: 40px;
  padding: 24px 5%;
}

.site-header__logo {
  font-weight: 700;
  font-size: 32px;
  color: #000008;
  text-decoration: none;
  white-space: nowrap;
}

.site-header__nav {
  display: flex;
  align-items: center;
  gap: 24px;
}

.site-header__nav a {
  color: #000008;
  text-decoration: none;
  font-size: 16px;
  white-space: nowrap;
}

.site-header__search {
  flex: 1;
  display: flex;
  align-items: center;
  gap: 12px;
  background: #F0F0F0;
  border-radius: 62px;
  padding: 12px 16px;
}

.site-header__search input {
  border: none;
  background: none;
  outline: none;
  font-size: 16px;
  font-family: 'Satoshi', sans-serif;
  width: 100%;
}

.site-header__search input::placeholder {
  color: rgba(0, 0, 0, 0.4);
}

.site-header__icons {
  display: flex;
  align-items: start;
  gap: 14px;
}

.site-header__icons a {
  position: relative;
  color: #000008;
}

.site-header__cart-count {
  position: absolute;
  top: -8px;
  right: -8px;
  background: #000008;
  color: #FFFFFF;
  font-size: 10px;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}
```

3. Before this works, you need a real navigation menu in Admin. Log in to Admin, click Online Store, then Navigation, and confirm a menu named Main menu exists, with links named Shop, On Sale, New Arrivals, and Brands, matching the real design. If it does not exist yet, create it, the same way you practiced in Step 06.

**What you should see.** A thin announcement line above a clean header, with your store's name on the left in the bold display font, your real navigation menu next to it in the regular font, a rounded search bar in the middle, and account and cart icons on the right.

## Part 8: Building the footer, matching the Figma design exactly

The real footer has three parts: a black, rounded newsletter band, a row of four link columns next to a logo and social icons, and a bottom row with payment badges and a copyright line. Every piece of text below is copied directly from the real file.

1. Inside `sections`, create a new file named `footer.liquid`, and put the following inside it.

```liquid
<footer class="site-footer">
  <div class="site-footer__newsletter">
    <h2>{{ section.settings.newsletter_heading }}</h2>

    {% form 'customer' %}
      {% if form.posted_successfully? %}
        <p>Thanks, you are subscribed.</p>
      {% else %}
        <input type="hidden" name="contact[tags]" value="newsletter">
        <input type="email" name="contact[email]" placeholder="Enter your email address" required>
        <button type="submit">Subscribe to Newsletter</button>
      {% endif %}
    {% endform %}
  </div>

  <div class="site-footer__columns">
    <div class="site-footer__brand">
      <p class="site-footer__logo">{{ section.settings.logo_text }}</p>
      <p class="site-footer__tagline">{{ section.settings.tagline }}</p>
      <div class="site-footer__social">
        {% if section.settings.twitter_url != blank %}<a href="{{ section.settings.twitter_url }}" aria-label="Twitter">𝕏</a>{% endif %}
        {% if section.settings.facebook_url != blank %}<a href="{{ section.settings.facebook_url }}" aria-label="Facebook">f</a>{% endif %}
        {% if section.settings.instagram_url != blank %}<a href="{{ section.settings.instagram_url }}" aria-label="Instagram">◎</a>{% endif %}
        {% if section.settings.github_url != blank %}<a href="{{ section.settings.github_url }}" aria-label="GitHub">gh</a>{% endif %}
      </div>
    </div>

    {% for block in section.blocks %}
      <div class="site-footer__column" {{ block.shopify_attributes }}>
        <p class="site-footer__column-heading">{{ block.settings.heading }}</p>
        {% for link in linklists[block.settings.menu].links %}
          <a href="{{ link.url }}">{{ link.title }}</a>
        {% endfor %}
      </div>
    {% endfor %}
  </div>

  <div class="site-footer__bottom">
    <p class="site-footer__copyright">{{ shop.name }} &copy; 2000-{{ 'now' | date: '%Y' }}, All Rights Reserved</p>
    <div class="site-footer__badges">
      <span>VISA</span><span>Mastercard</span><span>PayPal</span><span>Apple Pay</span><span>G Pay</span>
    </div>
  </div>
</footer>

{% schema %}
{
  "name": "Footer",
  "settings": [
    { "type": "text", "id": "newsletter_heading", "label": "Newsletter heading", "default": "STAY UPTO DATE ABOUT OUR LATEST OFFERS" },
    { "type": "text", "id": "logo_text", "label": "Logo text", "default": "SHOP.CO" },
    { "type": "textarea", "id": "tagline", "label": "Tagline", "default": "We have clothes that suits your style and which you're proud to wear. From women to men." },
    { "type": "url", "id": "twitter_url", "label": "Twitter link" },
    { "type": "url", "id": "facebook_url", "label": "Facebook link" },
    { "type": "url", "id": "instagram_url", "label": "Instagram link" },
    { "type": "url", "id": "github_url", "label": "GitHub link" }
  ],
  "blocks": [
    {
      "type": "menu_column",
      "name": "Footer menu column",
      "settings": [
        { "type": "text", "id": "heading", "label": "Column heading", "default": "COMPANY" },
        { "type": "link_list", "id": "menu", "label": "Menu" }
      ]
    }
  ],
  "presets": [
    {
      "name": "Footer",
      "blocks": [
        { "type": "menu_column", "settings": { "heading": "COMPANY" } },
        { "type": "menu_column", "settings": { "heading": "HELP" } },
        { "type": "menu_column", "settings": { "heading": "FAQ" } },
        { "type": "menu_column", "settings": { "heading": "RESOURCES" } }
      ]
    }
  ]
}
{% endschema %}
```

Notice that each footer column is its own **block**, exactly like you practiced in Step 07, and each block points at its own menu, using `link_list`, exactly like the header does. This means, to match the real design, you need to create four real menus in Admin, named Company, Help, FAQ, and Resources, containing these exact real links from the Figma file.

- **Company:** About, Features, Works, Career
- **Help:** Customer Support, Delivery Details, Terms & Conditions, Privacy Policy
- **FAQ:** Account, Manage Deliveries, Orders, Payments
- **Resources:** Free eBooks, Development Tutorial, How to - Blog, Youtube Playlist

2. Add the following CSS to the bottom of `base.css`.

```css
.site-footer {
  background: #F0F0F0;
  padding: 40px 5% 0;
}

.site-footer__newsletter {
  background: #000008;
  color: #FFFFFF;
  border-radius: 20px;
  padding: 36px 64px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  flex-wrap: wrap;
}

.site-footer__newsletter h2 {
  font-size: 40px;
  line-height: 1.1;
  margin: 0;
  max-width: 550px;
}

.site-footer__newsletter form {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.site-footer__newsletter input,
.site-footer__newsletter button {
  width: 349px;
  padding: 12px 16px;
  border-radius: 62px;
  border: none;
  font-family: 'Satoshi', sans-serif;
  font-size: 16px;
}

.site-footer__newsletter button {
  font-weight: 500;
  cursor: pointer;
}

.site-footer__columns {
  display: flex;
  justify-content: space-between;
  gap: 24px;
  padding: 48px 0;
  flex-wrap: wrap;
}

.site-footer__logo {
  font-family: 'Clash Display', sans-serif;
  font-weight: 700;
  font-size: 28px;
  margin: 0 0 20px;
}

.site-footer__tagline {
  font-size: 14px;
  color: rgba(0, 0, 0, 0.6);
  max-width: 248px;
}

.site-footer__social {
  display: flex;
  gap: 12px;
  margin-top: 20px;
}

.site-footer__social a {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: #000008;
  color: #FFFFFF;
  display: flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  font-size: 12px;
}

.site-footer__column {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.site-footer__column-heading {
  font-weight: 500;
  letter-spacing: 3px;
  text-transform: uppercase;
  margin: 0;
}

.site-footer__column a {
  color: rgba(0, 0, 0, 0.6);
  text-decoration: none;
  font-size: 16px;
}

.site-footer__bottom {
  border-top: 1px solid #D6DCE5;
  padding: 24px 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 16px;
}

.site-footer__copyright {
  font-size: 14px;
  color: rgba(0, 0, 0, 0.6);
  margin: 0;
}

.site-footer__badges {
  display: flex;
  gap: 8px;
}

.site-footer__badges span {
  background: #FFFFFF;
  border-radius: 6px;
  padding: 6px 10px;
  font-size: 12px;
  font-weight: 600;
}
```

3. In Admin, under Online Store, then Navigation, create the four menus listed above, Company, Help, FAQ, and Resources, each with its real links. Then, in the Theme Editor, click on your Footer section, click each of the four Footer menu column blocks, and assign the matching menu to each one.

**What you should see.** A black, rounded newsletter band with the exact heading from the design, a logo and tagline with social icons on the left, four real link columns, and a bottom row with payment badges and a copyright line, all matching the real Figma footer.

---

## The exercise for this sub-step

1. Open the Figma file, and use the Inspect panel, the way you practiced earlier, to double check the exact spacing values used in this sub-step's CSS, and adjust anything that does not match what you measure yourself.
2. Confirm your header's cart icon correctly shows a small number badge after you add a product to your cart from your storefront, and that the badge disappears again once the cart is empty.
3. Confirm all four footer columns show the correct real links, by creating the four menus in Admin exactly as listed in Part 8, and assigning them to the right blocks.

**When you are done, check your work here:** [solution.md](./solution.md)

A complete, working copy of the theme exactly as it should look at the end of this sub-step is included in the [`theme`](./theme) folder inside this same sub-step folder, so you can compare your own files against it at any time.

---

**Next sub-step:** [12b, The homepage](../step12b_homepage)
