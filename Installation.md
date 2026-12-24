# Installation

Download **valor-v3.0.1.zip** from [valortheme.com](https://valortheme.com/) or [GitHub Releases](https://github.com/jrs8205/Valor-Theme/releases/tag/v3.0.1). Use the attached theme ZIP. The source archive includes other files. The [Valor Free License](https://valortheme.com/license.html) covers one Shopify store per download.

1. In Shopify admin, go to **Online Store → Themes → Add theme → Upload zip file** and choose the ZIP.
2. Open the new, unpublished theme in the Theme Editor. Choose your fonts, logo, menus and colors. Open the home page sections and select your own images, collections and products. Save.
3. Preview a collection, a product with options and the cart on a phone and a computer. Check the languages you sell in. Publish when ready.

If you’re upgrading from 3.0.0, you don’t need to check your settings.

## Updating from 2.x

Valor 3.0.0 is a major update. A new upload starts with its own defaults. Check your settings. If you brought over old templates or settings files, review saved text and the blog post template too. Follow [Upgrading from Valor 2.x](Upgrading-to-3.0) before publishing.

---

**Earlier versions**

The notes below describe their respective releases. For current button colors see [Buttons, arrows and dividers](Buttons-Arrows-and-Dividers).

## After updating to 1.7.0

The section button-style control changed from an "Use outline style" checkbox to
a **Solid / Outline / Text link** dropdown in Image banner, Slideshow, Rich
text, Image with text, and Promo grid. Buttons you had customized away from the
default may reset to the default — re-pick **Outline** or **Text link** on those
buttons after updating. Everything else keeps its look.

## After updating to 2.0.0

The global Background and Foreground colours were replaced by colour schemes.
If you had customized them, set the same colours on the first scheme in
**Theme settings → Colors**. Sections default to the first scheme.

## After updating to 2.1.0

No settings need checking. The default product template includes the new
**Product disclosures** and **EU legal guarantee** blocks; if your product
template is customized, add them in the Theme Editor. If you sell to consumers
in the EU, upload the official notice — see
**[[EU Legal Guarantee|EU-Legal-Guarantee]]**.

## After updating to 2.2.0

No settings need checking. To use the new features, open **Theme settings →
Products** (compare-at price label, custom swatch colors) and add the **Product
safety** block to your product template — see
**[[EU Product Information|EU-Product-Information]]**.

- If you edited the cart text "Taxes and shipping calculated at checkout." under
  **Online Store → Themes → Edit default theme content**, enter your wording
  again under the new cart tax note texts.
- Right-to-left stores: **Left** and **Right** alignment settings now mirror in
  right-to-left languages, like Shopify's own themes.

## After updating to 2.3.0

No settings need changing. Check these after updating:

- **Buttons over a picture:** in Image banners and Video sections with the text
  on the picture, and on Promo grid cards, a button that takes its colour from
  the colour scheme is now drawn in the colour of the text over the picture.
  With no colours set in **Theme settings → Buttons**, those buttons change
  colour. Set the section's own button colours if you want another look — see
  **[[Sections]]**.
- **Own scripts:** if a script of your own calls `valorToggleFooterColumn`, it
  stops working; the footer's columns now fold with a button of their own.

Changed for every store: the header search panel is a centred column on
desktop, the EU legal guarantee notice has zoom buttons, buttons use the
theme's font, and a sale price in red is a readable red on every colour scheme.

New options: the **[[Lookbook]]** and **Footer bar** sections (see
**[[Footer]]**), the Footer's new settings, and three button colours in every
section with a button. Every new setting starts with the behaviour the theme
had before.

## After updating to 2.2.2

Nothing to check. The update adds the **Help & feedback** group at the top of
**Theme settings** and changes nothing on the storefront.

## After updating to 2.2.1

No settings need changing. Check these after updating:

- **Page width Standard or Wide:** sections that ignored the setting now follow
  it, so they get wider on large screens. Compact (the default) is unchanged.
- **Non-default colour schemes:** sections with a colour scheme other than the
  page's now colour their whole row from edge to edge.
- **Header scheme:** if the header uses a colour scheme other than the first
  one, the header bar and the menu drawer now use that scheme.

New options: the collection banner video (see **[[Collection Page|Collection-Page]]**),
**Use drawer menu on desktop** and **Bottom border** in the header, and **Full
width** under **Theme settings → Layout → Page width**.
