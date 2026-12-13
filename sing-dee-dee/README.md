# Sing Dee Dee Voucher

Standalone customer storefront and admin console hosted under `/sing-dee-dee/`.

- Customer storefront: `index.html`
- Admin console: `admin.html`
- Shared Supabase public configuration: `config.js`

Backend project: `hbbwhlolusiaudvoazjz` (separate Supabase project; no MK/POS database dependency).
Storage buckets: `product-images` (public), `payment-slips` (private).
Edge Functions: `create-store-order`, `upload-payment-slip`.

Do not add service-role credentials to this folder. Only the publishable key belongs in `config.js`.

Last storefront update: category filters, stock-limited cart, voucher details and redemption terms are included.

Admin console includes safe product hide/show, payment review, fulfillment and unpaid-order cancellation with stock restoration.
