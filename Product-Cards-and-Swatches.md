# Product Cards & Swatches

## Colour swatches on cards

When **Theme settings → Products → Show color swatches** is on, product cards
show a row of colour swatches for products that have a colour option.

Swatches appear when every colour value has one of:

- a **custom swatch colour** from Theme settings (see below),
- a native Shopify **colour** or **image swatch** (set in the product's variant
  options), or
- a **variant image** for that colour.

If a product's colours have none of these, the card shows no swatches (by
design) rather than empty circles.

## In-place swatch swap (1.7.0)

Clicking a swatch on a card swaps that card's **image** and **price** to the
chosen colour **without leaving the page**, and marks the swatch active.

- Each swatch is still a real link to the product page with that colour
  selected, so opening it in a new tab (or with JavaScript disabled) works as
  before.
- While a colour is selected, the card's hover-image swap is paused so hovering
  cannot reveal a different colour.

No setup is required beyond enabling colour swatches and having colour swatches
or variant images on your products.

When a colour's variants have different prices, the card shows **From** the
lowest price for that colour, and the unit price (if any) updates with the
colour (2.2.0).

## Custom and multicolour swatches (2.2.0)

**Theme settings → Products → Custom swatch colors** sets a swatch for any
option value, one per line: the name, a colon, then a colour as a hex code or
colour name.

```
Navy: #1f2a44
Black and white: #111111, #ffffff
Tricolour: red, white, blue
```

- Two or three colours make a split swatch for multicolour products.
- Names match regardless of upper or lower case.
- A custom colour overrides the native swatch and applies to the product page
  variant picker, product cards, and colour filters shown as swatches.

## Combined listings (2.2.0)

With Shopify's Combined Listings app (Shopify Plus), an option value can belong
to a sibling product. Choosing it — in the product page variant picker or on a
product card swatch — opens that product. Stores without combined listings are
not affected.

## Swatch shape and size

- **Swatch shape** (circle or square) and **Card swatch size** are set in
  **Theme settings → Products**. The card size is separate from the larger
  variant-picker swatch size on the product page.
