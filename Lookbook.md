# Lookbook

The **Lookbook** section (2.3.0) is a sideways row of looks. Each look is a
photograph with a product, and the product's card sits under it: the name, the
price, and a button that adds the product to the cart. Shoppers move the row
with the arrows beside the card, by swiping on phones, and by dragging with the
mouse on a desktop. With enough looks the row loops.

## Set it up

1. In the Theme Editor, add the **Lookbook** section to a page.
2. Add one **Look** block for each look.
3. In each look, choose an **Image** and a **Product**. Portrait images work
   best; they are cropped to 4:5 around the focal point.
4. Optionally fill in **Variant** with a variant ID, or paste a product link
   that contains `?variant=`.

## What the card's button does

- **With a variant:** the card names that exact variant, shows its price, and
  adds it to the cart.
- **Without a variant:** a product with a single variant is added directly; any
  other product links to its page, where the shopper picks the options.
- A sold-out product shows a sold-out button.

## Settings

- **Desktop layout** — how many images show side by side on screens 990px and
  wider: **Centered** (three images and the edges of the next two), or **4**,
  **5**, or **6 images side by side**, each with its own card. This is not the
  number of looks: add as many Look blocks as you like.
- **Show product card** — on by default. Turn it off for a plain image row.
- **Eyebrow**, **Heading**, **Heading size**, **Text**, and **Text alignment**
  for the text above the row.
- **Color scheme**, **Top padding**, and **Bottom padding**.
- **Button background**, **Button text**, and **Button border** — optional
  colours for the card buttons in this section; see **[[Sections]]**.

The Lookbook is only on the pages where you add it; updating the theme does not
place it anywhere.
