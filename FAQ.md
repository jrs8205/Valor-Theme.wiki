# FAQ

### Where do I report a bug or suggest an idea?

On the public [feedback board](https://valortheme.com/feedback). No account is
needed, and others can add to a post and vote. From 2.2.2, **Theme settings →
Help & feedback** in the Theme Editor links to it with your Valor version
filled in. Private questions go through the
[contact form](https://valortheme.com/#contact).

### After updating to 2.3.0, the buttons on my banner changed colour

From 2.3.0 a button over a picture — in the Image banner and the Video section
when the text sits on the picture, and on Promo grid cards — takes the colour
of the text over the picture when its colour comes from the colour scheme. To
choose the colours yourself, set **Button background**, **Button text**, and
**Button border** in that section (per slide or card in the Slideshow and the
Promo grid), or in **Theme settings → Buttons** for the whole theme. See
**[[Sections]]**.

### Can I add the variant to a Lookbook card?

Yes. Fill in the look's **Variant** with the variant ID, or paste a product link
that contains `?variant=`. The card then names that variant, shows its price,
and adds it to the cart. See **[[Lookbook]]**.

### Colour swatches aren't showing on my product cards

1. Turn on **Theme settings → Products → Show color swatches**.
2. Make sure each colour value has a native Shopify colour/image swatch or a
   variant image. Cards hide swatches when a colour has none of these.

See **[[Product Cards & Swatches|Product-Cards-and-Swatches]]**.

### The "Filter images by colour" gallery isn't grouping images

Name each image's ALT text starting with the colour (e.g. "Navy hero"). Colour
matching ignores separators, so `Navy-White` / `Navy White` / `Navy/White` all
match.

### The description "truncate / word limit" doesn't seem to cut anything

Truncation only trims when the description has more words than the limit. Short
descriptions (a few words) won't visibly truncate at the default limit — lower
the word limit below the description length to see it.

### After updating to 1.7.0, some section buttons look different

The section button-style control became a **Solid / Outline / Text link**
dropdown (previously a checkbox). Re-pick **Outline** or **Text link** on any
buttons that reset to the default. See **[[Installation]]**.

### How do I make the Featured collection full width?

Turn on the section's **Full width** option — it stretches the section edge to
edge.

### My phone margins are too wide or too narrow

Adjust **Theme settings → Layout → Page margin (mobile)** (default 16px),
independently from the desktop margin.

### Where do I get the EU legal guarantee notice, and can I use the SVG file?

Download it from the European Commission in your store's language and upload it
unmodified in **Theme settings → EU legal guarantee**. PNG, JPG, and SVG files
all work (the English version is published as SVG). See
**[[EU Legal Guarantee|EU-Legal-Guarantee]]**.

### A discount code "can't be applied to your cart", but it works on its own

The cart only accepts a code when Shopify applies it. If the code works alone
but not together with an automatic discount, allow the two discounts to combine
in Shopify admin — **both** discounts must allow combining with the other's
type (product, order, or shipping discounts). Also check the code's product,
customer, minimum-purchase, and market eligibility.

### Does Valor support right-to-left languages?

Yes, from 2.2.0. When your store runs in Arabic, Hebrew, or Urdu, the layout
mirrors automatically: the cart drawer opens from the left, the mobile menu from
the right, and arrows, sliders, galleries, and text alignment follow the reading
direction. **Left** and **Right** alignment settings follow it too.

### The cart says "Taxes included." — where does that come from?

From 2.2.0 the cart tax note follows your store's tax settings: it says taxes
(and duties) are included when your prices include them, and says what is
calculated at checkout. "Shipping" links to your shipping policy when you have
one. To change the wording, use **Online Store → Themes → Edit default theme
content** and search for "tax note".

### Can each collection have its own banner video?

Yes, from 2.2.1. Add the collection metafields `custom.banner_video` and
`custom.banner_video_mobile` (type File, videos) under **Settings → Metafields
and metaobjects → Collections**, then upload the videos on the collection's page.
Valor uses them automatically; the videos chosen in the Theme Editor stay the
default for the other collections. See **[[Collection Page|Collection-Page]]**.

### My dark section's colour now reaches the screen edges

From 2.2.1 a section's colour scheme fills its whole row, as in Shopify's own
themes; the content stays within the page width. To keep a section the same
colour as the page, give it the page's colour scheme.

### After updating to 2.0.0, my colours are back to the defaults

2.0.0 replaced the two global colour settings with colour schemes. Set your old
background and text colours on the first scheme in **Theme settings → Colors**.
