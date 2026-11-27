# Official Merch Store (preview)

Single-file storefront: `index.html`. Open it in a browser — no build step.

**Status:** preview only. Checkout does not take payment; it will hand off to Shopify once connected.

## Edit
- `CONFIG` (top of the `<script>`): store name, committee name, "Paid for by" line, logo path, hero copy, free-shipping threshold.
- `PRODUCTS`: names, prices, colors, sizes, descriptions. Set `image` to a photo path to replace the drawn mockup.
- `:root` CSS variables: brand colors and fonts.

## Before launch
- Replace placeholder branding with the committee's official assets.
- Confirm contributor fields, attestation wording, disclaimer and FAQ with compliance.
- Connect Shopify (Buy Button / Storefront API) for checkout.
