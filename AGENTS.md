# Twin Signature working store

The active project is the client's store, `rz7pdc-r0.myshopify.com`.
The user confirmed full collaborator access on 16 December 2026. Shopify CLI
theme listing and a live-theme download succeeded using that access.

- Published theme: `195569942827`, named `Twin Signature - Brand Story Review`.
- Previous published theme: `195557818667`, named `Twin Signature - Client Refresh Review`.
  It remains unpublished in the theme library for rollback. Its pre-publication
  download is in `../exports/twin-signature-pre-brand-story-live/`.
  The earlier `twin-signature-client-theme` is also in the library as `194997551403`.
- `shopify.theme.toml` default and development environments target this client
  store. The production environment targets its published theme.
- The original `twin-signature-4u8gmwse.myshopify.com` store was the development
  and migration source; it is no longer the active deployment destination.
- `../imusorganics` is a separate project and store.
- Preserve the client's current theme-editor settings when making future code
  changes. The local theme was synced from the client live theme and updated through
  21 December 2026. A complete file comparison matched all 138 live theme files,
  including the latest password-page background settings. The approved five-bottle
  hero, transparent client logo and active giveaway are live.
- The Shopify connector last reported Imusorganics. Verify its connected domain
  before using it for any client-store operation. CLI access to the client store
  is independently verified; the connector switch was blocked by automatic
  approval review because its switch operation revokes the existing connection
  without specifying a destination.

Migration backups are outside this Git repository at
`../exports/twin-signature-switch-2026-12-16/`.

Hero layout checks are recorded in `demo/hero-wide-fit-audit.json`. Keep the
showcase slide full width so wide monitors do not show an empty side strip.
WhatsApp is disabled on live until the example number is replaced. The updated transparent client logo is selected from Shopify Files in both header
and footer image-picker settings (`shopify://shop_images/Twin-Signature-Logo_1.png`).
Use the theme editor Header > Logo and Footer > Footer logo controls to replace it.
The theme asset remains as the fallback when no image is selected.
The corrected Her Majesty image is still pending client files.

Black Dynasty launch pricing is intentionally Rs.2,999; the other four perfumes
are Rs.2,499. The client confirmed the higher Black Dynasty price.

## AM Collection and Brand Story

`production` points to the Brand Story theme published on 30 December 2026.
Use a new unpublished theme for the next client review. The former
`client_refresh` environment targeted the draft that is now live.
In the theme editor, **Header and announcement** and **AM Collection comparison**
each have a **Color tone** setting with Light and Dark options. The published
homepage uses a Dark header and a Light comparison section.
The previous design's Git baseline is `5b7de08`.

Product cards and galleries read the images from Shopify Products → Media. The
first two images provide the card cover and hover image. For products with one
variant, the gallery starts with the first visible product image.
Royal Aura's former gray photo remains attached to the product and is omitted by
the AM Collection gallery.
Theme settings > AM Collection refresh contains client-confirmed scent accords.
The source is `demo/client-refresh/client-scent-profiles.jpg`.
Do not invent a top/heart/base pyramid: the client supplied accords, not a pyramid.
The new comparison section reads live product prices and existing inspiration /
reference-price metafields. See `demo/client-refresh/README.md` for preview and QA.

The user updated the logo in the theme editor after the initial logo trial.
The current source of truth for BOTH header and footer is
`shopify://shop_images/Twin-Signature-Logo_1.png` from Shopify Files. Preserve this
selection; do not restore `twin-signature-am-collection-logo-v1.png`. The earlier
supplied artwork remains in `demo/client-refresh/artwork/` for history.
Storefront password protection was active when this theme was published.
