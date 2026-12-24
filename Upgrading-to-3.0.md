# Upgrading from Valor 2.x

**Valor 3.0.0 is a major update. Check your settings before publishing.** Keep the live theme in place. Record its font scales, section sizes, hidden lines, translations and any custom code. Upload the new ZIP as an unpublished theme and set it up alongside the old one. A new upload starts with its own defaults. Keep the new settings files and templates. The notes about saved values below apply only if you copy in old templates or settings files.

1. **Reapply custom sizes.** The old Small, Medium, Large and percentage text settings are gone. Their saved values drop out and the new pixel defaults apply. In a store upgraded from 2.3.0, default heading sizes changed by at most 1.5 px at screen widths of 390 px and 1280 px. The old sizes varied with the window width. Valor 3.0.0 switches from mobile to desktop sizes at 750 px, so the difference can be larger on tablets and small laptops. Set other choices again in pixels. When carrying over a compatible Price block, the old price size sets the desktop size. Mobile starts at 24 px in Product information and 18 px in Featured product.
2. **Read each saved label.** Empty fields with a translated fallback can show the store language for Sale, Sold out, the cart heading and Your legal guarantee rights. Saved words stay as entered, even an English default stored by an older template. Clear a saved Size guide if the field offers translated text. Clearing Pairs well with or Quick links hides the heading. Translate those saved headings in your store’s translation tool.
3. **Check cards and lines.** On phones, Collection list titles and Shop now start on the left. Check **Collection title alignment**, **Shop now alignment** and **Show arrow**. The arrow starts off. View all starts as **Outline** without an arrow. Choose **Text link** for an underlined link. Test long titles. Replace old divider switches in Announcement bar and Footer bar by setting **Thickness** to 0 for hidden or 1 for a fine line.
4. **Open a blog post.** Valor 2.3.0 shipped an empty blog post template. Keeping that `templates/article.json` keeps posts empty. Use the new template or add Featured image, Title, Content and Share.
5. **Preview both widths.** Check banner crops, galleries, button colors, the largest prices and the cart on both sides of 750 px. Expect “12 results” in search and “Finland (EUR €)” in the country selector. A drawer link leaves the cart in place until the next page opens. Save and preview before you publish.

**If you changed the code**, review the new locale picker, search and pickup markup, shared product blocks and cart items. Reapply translation edits to the new language files, including count forms. Remove dependencies on `window.routes` and the old policy template.

## Before publishing

Try a product with several variants, a large price and a long name. Check that the right option is selected in each language. Open search before typing. Follow a link from the drawer and use Back. Compare both layouts with your live theme.

See [Installation](Installation), [Languages](Languages), [Text sizes](Text-Sizes-and-Alignment) and [Product media](Product-Media).
