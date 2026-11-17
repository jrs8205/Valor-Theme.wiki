# Footer

The footer group holds the **Footer** section and, from 2.3.0, any number of
**Footer bar** sections above or below it.

## Footer section (2.3.0 settings)

- **Column heading style** — **Theme heading** or **Small uppercase** (small
  uppercase applies on desktop).
- **Columns on phones** — **Fold menus**, **Fold all columns with a heading**,
  or **Keep all open**. A folded column opens with a tap on its heading; its
  links can't be reached with the keyboard or read by a screen reader while it
  is folded.
- **Social icons** block — a column with its own heading (default "Follow
  us") that shows the accounts from **Theme settings → Social media**.
- **Show copyright line** — on by default. **Copyright text** replaces the
  default line: `[year]` shows the current year and `[shop_name]` the name of
  the store.

The defaults keep the footer as it was before 2.3.0.

## Footer bar section

A bar made of blocks that you add above or below the Footer, as many as you
need — for example a logo and payment icons above the footer, and the copyright
line and policy links below it.

**Blocks:** Logo, Text, Menu, Policy links, Country selector, Language
selector, Payment icons, Social icons, and Legal guarantee link.

**Every block has:**

- **Position on desktop** — left, center, or right of its row.
- **Row on desktop** — 1, 2, or 3.
- **Show on** — all devices, desktop only, or phones only.

On phones the blocks stack in the order they have in the Theme Editor.

**Section settings:** color scheme, width (page width or full width), divider
lines above and below, text size, alignment on phones, the gap between rows,
and top and bottom padding.

**Block notes:**

- **Logo** shows the logo from **Theme settings → Brand**, or the store's name
  when there is none. **Own image** can replace it, for example a light logo
  for a dark colour scheme; **Size** follows the theme's logo height or a custom
  width.
- **Text** supports `[year]` and `[shop_name]`; the default is
  `© [year] [shop_name]`.
- **Menu** shows the top-level items of the chosen menu.
- **Country selector** shows when the store sells to more than one country or
  region; **Language selector** when it has more than one language.
- **Legal guarantee link** shows when an EU legal guarantee notice is uploaded —
  see **[[EU Legal Guarantee|EU-Legal-Guarantee]]**.

## After updating to 2.3.0

If a script of your own calls `valorToggleFooterColumn`, it stops working: the
footer's columns now fold with a button of their own.
