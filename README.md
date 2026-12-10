# Ibn Al Arab Store — Public Service Images

This repository is a public, static image library for the Ibn Al Arab Store.

## Safety and architecture
- The store application repository remains private.
- Images are served as static files from GitHub; this repository does not use Firebase Storage or Firestore.
- Never upload customer data, supplier credentials, API tokens, private catalog exports, or pricing information here.
- Image mappings must use stable supplier product IDs only.
- Prefer original artwork or assets that we have permission to redistribute. Do not copy copyrighted brand logos or product artwork without permission.

## Image mapping
The planned mapping file is `catalog-images.json`. Each key is a stable service/product ID and each value is a relative image path in this repository.

Example:
```json
{
  "SUPPLIER_PRODUCT_ID": "assets/services/SUPPLIER_PRODUCT_ID.webp"
}
```

No service mappings are populated yet because the approved catalog's actual product IDs and names must be obtained from its owner-controlled export. This avoids guessing IDs or assigning the wrong artwork.

## Static image URL
Once an image is committed, its public URL can be formed as:
`https://raw.githubusercontent.com/Tammamshalesh1/ibnalarabstore-images/main/assets/...`

Use lazy-loaded images and a local UI fallback in the store. Do not fetch image mappings from Firestore.
