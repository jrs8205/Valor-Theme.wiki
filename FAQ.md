# FAQ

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
