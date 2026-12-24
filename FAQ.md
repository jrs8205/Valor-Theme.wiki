# FAQ

### How do I update from 2.x?

Upload **valor-v3.0.0.zip** as a new, unpublished theme. A new upload starts with its own defaults. Check sizes and lines. If you brought over old templates or settings files, check saved text and the blog post template too. Follow [Upgrading from Valor 2.x](Upgrading-to-3.0) before publishing.

### Where do I report a bug or suggest an idea?

Choose **Theme settings → Help and feedback** to open the [feedback board](https://valortheme.com/feedback) with the theme version filled in. Use the [contact form](https://valortheme.com/#contact) for private questions.

### Why is an English heading still showing?

The store may have saved the words in a template. Empty fields can use translated defaults where the help says so. Translate saved headings such as Quick links as content if clearing them hides the heading. See [Languages](Languages).

### Why did a button on my banner change color?

Check the button settings in the section, slide or card, then its color scheme and **Theme settings → Buttons**. Automatic colors over a picture can follow the text there. See [Buttons, arrows and dividers](Buttons-Arrows-and-Dividers).

### Can I add the variant to a Lookbook card?

Yes. Enter the ID or a product link containing `?variant=` in **Variant**. Check availability, selling plans and quantity rules. See [Lookbook](Lookbook).

### Colour swatches aren't showing on my product cards

Turn on **Show color swatches on product cards** in **Theme settings → Products**. Every value of one option needs a swatch. Check **Custom swatch colors** first, then Shopify color or image swatches. A variant image can fill a gap only for an option recognized as a color. If no option has a complete set, the row stays hidden. See [Product cards and swatches](Product-Cards-and-Swatches) for how Valor chooses between sets.

### Why are my gallery images not grouped by color?

Check the option name. **Filter gallery images by color** recognizes color names in every included language, including compounds. An option can have swatches on its card without being recognized as a color. Turn on the setting and start the alt text with the color value. Images without a match stay visible. See [Product media](Product-Media).

### Why is the full description still visible?

In **Featured product → Description**, choose **Display style → Always visible**, enable **Truncate description** and set **Word limit (when truncated)** below the word count. The default is 30. The full product page has a different Description block.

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

### Where do I get the EU legal guarantee notice?

Use the European Commission link under **Theme settings → EU legal guarantee**. Upload the official color image unchanged. The uploaded image stays the same when shoppers switch languages. See [EU legal guarantee](EU-Legal-Guarantee).

### A discount code "can't be applied to your cart", but it works on its own

The cart only accepts a code when Shopify applies it. If the code works alone
but not together with an automatic discount, allow the two discounts to combine
in Shopify admin — **both** discounts must allow combining with the other's
type (product, order, or shipping discounts). Also check the code's product,
customer, minimum-purchase, and market eligibility.

### Does Valor support right-to-left languages?

Valor mirrors the layout for Arabic, Hebrew and Urdu. Add translations for these languages separately. Drawers and directional arrows follow the reading direction, as do Left and Right alignment choices. See [Languages](Languages).

### The cart says "Taxes included." — where does that come from?

From 2.2.0 the cart tax note follows your store's tax settings: it says taxes
(and duties) are included when your prices include them, and says what is
calculated at checkout. "Shipping" links to your shipping policy when you have
one. To change the wording, use **Online Store → Themes → Edit default theme
content** and search for "tax note".

### Can each collection have its own banner images and videos?

Yes. Choose separate images and videos for desktop and phone. A single valid banner file on a collection replaces the whole shared set for that collection. Follow [Collection page](Collection-Page) to set up the four file fields.

### My dark section's colour now reaches the screen edges

From 2.2.1 a section's colour scheme fills its whole row, as in Shopify's own
themes; the content stays within the page width. To keep a section the same
colour as the page, give it the page's colour scheme.

### After updating to 2.0.0, my colours are back to the defaults

2.0.0 replaced the two global colour settings with colour schemes. Set your old
background and text colours on the first scheme in **Theme settings → Colors**.
