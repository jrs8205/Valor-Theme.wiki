# Installation

Valor is delivered as a theme ZIP from [valortheme.com](https://valortheme.com)
and, from 2.2.0 on, from
[GitHub Releases](https://github.com/jrs8205/Valor-Theme/releases/latest). Both
carry the same file; its SHA-256 checksum is listed with each release.

## Install the theme

1. Download the latest `valor-vx.y.z.zip` from the website or GitHub Releases.
2. In your Shopify admin, go to **Online Store → Themes**.
3. Click **Add theme → Upload zip file**, choose the ZIP, and upload.
4. Valor is added as an **unpublished** theme. Click **Customize** to open the
   Theme Editor and preview it.
5. When you are happy, click **Publish**.

> Always preview a new theme (or an update) on an unpublished copy before
> publishing to your live store.

## Update to a new version

Shopify does not update uploaded themes in place, so an update is a new upload:

1. Upload the new `valor-vx.y.z.zip` as above (it arrives unpublished).
2. Re-apply your settings and content, or use the Theme Editor to copy over your
   customizations, then preview.
3. Publish the updated theme when ready.

Your existing published theme keeps working until you publish the new one, so
there is no downtime.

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
