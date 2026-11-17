# EU Legal Guarantee

From **27 September 2026**, stores selling goods to consumers in the EU must show
the **EU harmonised notice on the legal guarantee of conformity** prominently,
in colour, before purchase (Directive 2011/83/EU, Commission Implementing
Regulation (EU) 2025/1960). The notice is an official design published by the
European Commission in every EU language and must be used unmodified, so Valor
displays the official file you upload instead of recreating it. *(Available
from Valor 2.1.0.)*

## Set up the notice

1. Download the official notice in your store's language from the
   [European Commission](https://commission.europa.eu/publications/practical-guidelines-and-high-resolution-vector-files-eu-notice-and-label-product-guarantees_en).
   Use the colour (RGB) version. PNG, JPG, and SVG all work — the English
   version is published as SVG.
2. Open **Theme settings → EU legal guarantee** and upload the file under
   **Legal guarantee notice**.
3. Keep **Show link in footer** on. A **Your legal guarantee rights** link
   appears in the footer, and the product page **EU legal guarantee** block
   shows the same link.

Both links open the full notice in a pop-up, with:

- a link to the **Your Europe** information page in the shopper's language
  (the same destination as the notice's QR code; override it with
  **Information link** if needed), and
- a **text version** of the notice for screen readers and anyone who can't read
  the image.

The text version is in English. If your notice is in another language,
translate it under **Online Store → Themes → Edit default theme content**.

On phones (2.2.1) the notice opens at a legible size. Where it is wider than the
screen, shoppers scroll sideways, guided by a hint, or tap **Show the whole
notice** for an overview and **Show at readable size** to go back.

From 2.3.0 the pop-up has a bar of buttons above the notice, on desktop and
phones: **−** and **+** zoom the notice out and in, and **Show the whole
notice** / **Show at readable size** switch between the overview and the
readable size.

The **Footer bar** section has a **Legal guarantee link** block that opens the
same pop-up — see **[[Footer]]**.

## GARAN durability guarantee label

If a **producer** offers a free guarantee on the **whole product** for **longer
than two years**, the product page **EU legal guarantee** block can show the EU
**GARAN** label for that product:

- **Label** — the official label filled in by the producer (years, brand,
  model), unmodified.
- **Nested label** *(optional)* — the compact online version; when set, it is
  shown on the page and the full label opens on click.
- **Label text** — shown next to the label and read by screen readers, for
  example "Producer guarantee of durability: 5 years. Brand, model ABC-123".
- **Label width on the page**.

Connect these settings to **product metafields** with the Theme Editor's
dynamic source picker so each product shows its own label. The label links to
the Your Europe page on the commercial guarantee of durability.

## Not covered by the theme

Shopify's checkout and order confirmation emails are not part of the theme.
The Commission's guidelines also mention the checkout page and confirmation
emails — check those in your Shopify checkout and notification settings.
