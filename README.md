# Ibn Al Arab Store — service artwork

This public repository contains visual artwork metadata for the store catalog only.

- No Firebase reads or writes are involved.
- No supplier credentials, prices, profit margins, order parameters, customer records, or wallet data are stored here.
- `catalog-images.json` maps the 338 approved supplier product IDs to original generated name tiles.
- These tiles are decorative service identifiers, **not official app logos**. They can be replaced later with verified official artwork.
- The JSON uses inline SVG data URLs, so no separate image-hosting subscription or object storage is required.

The store can fetch this static file from GitHub Pages/CDN. This does not consume Firebase quota.
