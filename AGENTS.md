# Twin Signature working store

The active project is the client's store, `rz7pdc-r0.myshopify.com`.
The user confirmed full collaborator access on 16 December 2026. Shopify CLI
theme listing and a live-theme download succeeded using that access.

- Published theme: `194997551403`, named `twin-signature-client-theme`.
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
and footer image-picker settings (`shopify://shop_images/twin-signature.png`).
Use the theme editor Header > Logo and Footer > Footer logo controls to replace it.
The theme asset remains as the fallback when no image is selected.
The corrected Her Majesty image is still pending client files.

Black Dynasty launch pricing is intentionally Rs.2,999; the other four perfumes
are Rs.2,499. The client confirmed the higher Black Dynasty price.
