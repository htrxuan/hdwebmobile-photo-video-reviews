=== HDWebmobile Photo & Video Reviews ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: photo reviews, video reviews, product reviews, customer reviews, review images
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.3
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Let customers attach photos and short videos to their product reviews, shown right in the review list, with file type and size checks on the server.

== Description ==

HDWebmobile Photo & Video Reviews adds an optional photo/video upload field to WooCommerce's own native product review form. Uploaded media is attached to the review and displayed in the review list on the product page, giving shoppers visual, customer-submitted proof alongside the star rating and written review.

= Key Features =
* Optional photo (JPG, PNG, GIF, WebP) and video (MP4, WebM, MOV) upload field added to the native WooCommerce review form -- no separate submission flow
* Up to a configurable number of files per review (default 3), each with its own configurable size cap for photos and videos separately
* Uploaded photos display as a thumbnail gallery (click to view full size); videos display as an inline HTML5 player, directly under the review text
* Video uploads can be turned off entirely to accept photos only
* Respects WooCommerce's own "verified purchase required to review" setting

= Technical & Security Highlights =
* **Uploads only with a real review.** Files are accepted only as part of a genuine product review submitted through WordPress's normal comment form (spam checks and moderation included).
* **Images and videos only,** checked by WordPress core's own upload handler.
* **Respects verified-owner reviews.** If your store only accepts reviews from buyers, media is accepted only from buyers too.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* No moderation queue beyond WordPress's own comment moderation -- if a review is held for moderation, its media is still attached but won't display publicly until the review itself is approved
* No client-side image compression/resizing -- large photos are stored at their original resolution (subject to the configured size cap)
* One combined multi-file field for both photos and videos -- there is no separate "photos only" vs "video only" field in the UI

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-photo-video-reviews/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-photo-video-reviews/) first so it can be fixed.

= Need help with your store? =
This plugin is made by [HD Web Mobile](https://hdwebmobile.com/), a small WordPress and WooCommerce studio. If you'd like it set up or customised for your site, or your site has a speed, checkout or PHP update problem, there are [fixed-price fixes and custom work](https://hdwebmobile.com/pricing/). Questions about the plugin itself are always answered for free here in the support forum.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-photo-video-reviews` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. That's it -- the upload field appears automatically on every product's review form. Adjust limits under WooCommerce > HDWebmobile > Photo & Video Reviews.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
It does not change the Cart or Checkout, so it works with either.

= Will it work with my theme? =
The upload field is added to WooCommerce's product review form, so it works with themes that show the standard reviews tab or block.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. No setup required to start collecting media reviews =
As soon as the plugin is active, the "Add a review" form on every product page shows a file field for photos/videos, in addition to WooCommerce's own rating and review-text fields. There's nothing to configure to turn this on.

= 2. What a customer sees =
They pick up to the configured number of photos/videos alongside writing their review as normal, and submit. No separate step, no extra page.

= 3. What shoppers see afterward =
Uploaded photos appear as small thumbnails under the review text -- click one to view it full size in a new tab. Any uploaded video appears as a standard playable video directly under the review.

= 4. Adjusting limits =
Go to **WooCommerce > HDWebmobile > Photo & Video Reviews** to turn video uploads on/off, change the maximum number of files per review, and set separate size caps (in MB) for photos and videos.

== Screenshots ==

1. The photo/video upload field added to WooCommerce's native "Add a review" form.
2. A submitted review showing an uploaded photo thumbnail gallery.
3. The Photo & Video Reviews settings tab under WooCommerce > HDWebmobile.

== Changelog ==

= 1.0.3 =
* New: an optional "Look up on WordPress.org" button on the WooCommerce > HDWebmobile page. When an administrator turns it on, newly released HDWebmobile plugins can be installed from that page. It is off by default; see External services in this readme.

= 1.0.2 =
* Improved: on the WooCommerce > HDWebmobile page, other HDWebmobile plugins that are on WordPress.org open WordPress's own plugin details window, where they can be installed. Plugins that are installed but inactive can be activated from their card.

= 1.0.1 =
* Fix: the photos and videos attached to a review are now deleted when the review is deleted or marked as spam.
* Declares compatibility with the WooCommerce Cart and Checkout blocks.
* The WooCommerce > HDWebmobile page is now a card grid with one card per plugin; each card opens its own view, and the page's styles and scripts load only on that page.

= 1.0.0 =
* Initial release: photo/video upload field on the native WooCommerce review form, secure nonce+context-verified upload processing via wp_handle_upload(), configurable file count/size limits, thumbnail gallery and inline video display in the review list.
