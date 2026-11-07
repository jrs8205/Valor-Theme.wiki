# Collection Page

The collection page shows the collection's banner, title and description, the
filter and sort bar, and the product grid. Open a collection in the Theme Editor
and select the **Collection** section.

## Banner

Turn on **Show collection banner**. The banner shows, in this order:

1. the collection's own video (see below),
2. the **Banner video** chosen in the Theme Editor,
3. the image set on the collection in Shopify admin.

It is hidden when there is none of these. **Banner height** (Small, Medium,
Large) sets the banner's shape on desktop.

## Banner video (2.2.1)

- **Banner video** — a landscape video, for example 1920 × 1080. On desktop it
  fills the banner at the chosen height, so keep the important part near the
  centre.
- **Mobile video** (optional) — a portrait or square cut for phones, for example
  1080 × 1920. It shows in its own shape, so it is never cropped to the wide
  banner. Without one, phones play the banner video.

Videos play muted and on a loop, with a pause button. They don't start by
themselves when the shopper prefers reduced motion, and they keep playing while
shoppers filter and sort. Only the video for the current screen width loads.

### A different video for each collection

The videos chosen in the Theme Editor are the default for every collection. To
give a collection its own:

1. Go to **Settings → Metafields and metaobjects → Collections → Add
   definition**.
2. Create a definition with the namespace and key `custom.banner_video`, type
   **File**, accepting videos. Create `custom.banner_video_mobile` the same way
   for phones.
3. Open the collection under **Products → Collections** and upload its videos in
   the metafields at the bottom of the page.

Valor uses the collection's own videos automatically — nothing needs connecting
in the Theme Editor. A collection with its own videos uses them as a pair; the
others keep the default.

## Filter and sort bar

Filtering uses Shopify's storefront filters (the Search & Discovery app).
**Enable filtering** and **Enable sorting** turn the bar's parts on or off.

- **Line thickness** (2.2.1) — the lines above and below the filter and sort bar,
  0–6 px. 0 removes them.
- **Line color** (2.2.1) — leave empty to use the colour scheme's border colour.

The search results page has the same settings.
