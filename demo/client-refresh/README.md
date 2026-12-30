# AM Collection client review

This records the original AM Collection review. See [AGENTS.md](../../AGENTS.md)
for the current live theme and its appearance settings.

Unpublished theme: **Twin Signature - Client Refresh Review**, ID `195557818667`.

[Open draft preview](https://twin-signature.com/?preview_theme_id=195557818667)

[Open draft editor](https://admin.shopify.com/store/rz7pdc-r0/themes/195557818667/editor)

The live theme `194997551403` was not edited or published. The live baseline is
Git commit `5b7de08` on master, with a full matching theme download in
`../exports/twin-signature-client-refresh-baseline/` outside this repository.
Shopify also retains the existing live theme when another theme is published.

## Included changes

- Black header with cream navigation, gold counters, dark search field and readable dropdowns.
- Warm ivory page canvas, with the approved full-width five-bottle hero preserved.
- Editable black/gold comparison section immediately after the hero. Product prices
  stay connected to the catalog; Black Dynasty is Rs.2,999, the others Rs.2,499.
  Reference prices are clearly marked approximate and may be for other bottle sizes.
- Ten original coordinated scenes: bottle with scent-accord mood props, then
  bottle + box on hover. Royal Aura's original cooler backdrop is replaced with
  the same warm family as the other four products.
- Prominent Inspired by block on PDP and quick view; visible PDP scent profiles
  below the purchase controls, plus scent captions on product cards.
- Two new images are added to each draft PDP gallery; original catalog photos remain.

## Content and image sources

The client's supplied comparison chart and scent-profile artwork are saved here.
Scent profiles use only the supplied accords, without inventing a note pyramid:

| Perfume | Confirmed scent accords |
| --- | --- |
| Royal Aura | Amber, Woody, Saffron |
| Black Dynasty | Leather, Spicy, Woody |
| Crown Elite | Fruity, Smoky, Woody |
| Queenéa | Fresh, Fruity, Floral |
| Her Majesty | Aromatic, Floral, Amber |

Imagery was created using the built-in image generation tool with the client's
existing bottle/box photos as edit targets. Full PNGs are in `artwork/`; optimized
WebP assets are `assets/am-*-v1.webp`. The final prompts are in `image-prompts.json`.
Props illustrate scent accords rather than declaring a formulation or ingredient list.
The corrected Her Majesty cap/bottle source is still pending from the client;
these review scenes preserve the existing supplied bottle shape.

The reference store's bottle/accords and hover presentation was visually reviewed
at https://scentsnstories.pk/. Its artwork and site code were not copied.

## Editing

Theme settings > **AM Collection refresh** has an enable switch and primary/hover
image pickers and scent-accord text for each perfume. Empty image pickers use the
bundled review images. Header and footer retain their existing Shopify Files logo
pickers. Homepage > **AM Collection comparison** controls its text and five product
blocks. Inspiration and reference prices use existing product metafields.

For future review uploads, specify the ID of the new unpublished theme. Keep
the previous live theme available for rollback.

## Validation

Shopify Theme Check: **0 errors**, two pre-existing warnings (unused generic
image snippet and font preload recommendation).
Shopify accepted the upload without issues.

Browser checks covered desktop, tablet and mobile render widths, including
1920, 1309, 931, 768, 698, 390, 355 and 320 CSS px. Some requested viewport widths
were scaled by the browser; checks used the measured innerWidth. No document
horizontal overflow was found on the tested homepage/PDP layouts.

Verified all five product card images load, price baselines align on desktop,
hover reveals the bottle/box scene, mobile menu contrast and predictive search,
PDP gallery selection and all five scent profiles. The mobile comparison becomes
stacked cards; the three scent accord tiles fit down to 320px. Viewport override
was reset after testing. Existing cart contents and giveaway were not modified.

One custom Shopify web-pixel sandbox error (`createShopifyExtend`) was observed
while browsing Black Dynasty. It was outside theme JavaScript; tracking setup
was not changed as part of this visual review.

## Approved AM Collection logo

The client supplied the updated logo with its AM Collection plaque. The original
PNG already has alpha transparency and was uploaded without artwork changes as
`twin-signature-am-collection-logo-v1.png` in Shopify Files. It is selected in both
draft Header > Logo and Footer > Footer logo image pickers. The source copy is
`artwork/twin-signature-am-collection-logo-v1.png`.

Header display widths are 140px desktop, 132px tablet and 114px mobile, with
natural aspect ratio. Footer widths are 210px desktop and 180px mobile. Checks at
1387px, 768px and 320px found no page overflow; the mobile logo does not overlap
menu or search/cart controls. The live theme continues to use the earlier logo.

The header was tightened after client review: 6px vertical padding per side.
Measured header heights are approximately 116px desktop, 110px tablet and 97px
mobile, reduced from the initial 146px desktop treatment. Full logo artwork and
the AM Collection plaque remain visible.

## Latest user logo selection

The user replaced the first AM Collection logo in the draft editor. Both header
and footer now use `shopify://shop_images/Twin-Signature-Logo_1.png`, pulled back
into the project from Shopify. This is the active logo selection going forward;
the earlier `twin-signature-am-collection-logo-v1.png` is retained only as history.
The updated plaque is more prominent. Current measured header heights are about
118px desktop and 98px at 320px mobile, with no horizontal overflow or overlap
with the mobile header controls. Footer image loading was confirmed. No theme
settings were pushed during this synchronization.
