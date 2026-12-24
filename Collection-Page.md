# Collection page

## Collection banner images and videos

In the Theme Editor, open a collection and choose **Collection → Banner → Show collection banner**. It starts off. Set **Banner image** and **Banner video** for desktop and **Mobile image** and **Mobile video** for phones. These are shared defaults. **Banner height** controls the desktop crop. It also sets the shape of the phone banner when there is no separate mobile image or video.

**Give one collection its own files**

1. In Shopify admin, go to **Settings → Metafields and metaobjects → Collections → Add definition**. Choose **File** with a single file per field. Create the fields you need.
2. For images, allow images only. Use `custom.banner_image` for desktop and `custom.banner_image_mobile` for phones.
3. For videos, allow videos only. Use `custom.banner_video` for desktop and `custom.banner_video_mobile` for phones.
4. Open **Products → Collections**, choose the collection and upload its files into those fields. Save and preview both widths. Valor reads the fields directly.

**One valid file replaces all four shared defaults for that collection.** If the shared banner has a desktop video and you give a collection just a phone image, the desktop can show that image too. To keep the desktop video, add it to the collection as well.

Each screen uses its own video first, then its image. A missing pair usually borrows the other screen’s pair. If you supply only a mobile video and the collection has an ordinary image, desktop keeps that image. With no banner files, the ordinary collection image appears if available. Otherwise the banner stays hidden.

An image beside a video supplies the still, cropped around its focal point. Without it, the video preview supplies the still. A separate phone image on its own shows in full. Video loops muted with a pause button. It respects reduced motion and can continue through filtering and sorting.

## Grid and filters

Under **Filtering and sorting** in Collection or Search results, choose **Enable filtering** and **Enable sorting** separately. Set up your store filters in Shopify. Change **Filter and sort button text** for phones. Use **Filter bar lines** in Collection or **Filter bar lines (desktop only)** in Search results to set **Thickness**, **Color** and **Width**.

See [Search, filters and pagination](Search-and-Filters) and [Product cards](Product-Cards-and-Swatches).
