# ARGENTUM / BLACK HAND BULLION Ecommerce Scaffold

This scaffold converts the uploaded static storefront into a deployable ecommerce structure.

## What changed

- `public/index.html` now links external `styles.css` and `app.js`.
- The demo `placeOrder()` flow was replaced with `startCheckout()`.
- Netlify Functions were added for server-side checkout.
- Product prices are duplicated server-side in `server/products.js` so frontend prices are not trusted.
- Legal page templates were added.
- Database schema draft was added.

## Local development

```bash
npm install
cp .env.example .env
npm run dev
```

## Required before real launch

1. Client-owned Netlify account.
2. Client-owned domain/DNS access.
3. Approved payment processor.
4. Environment variables configured in Netlify.
5. Stripe webhook endpoint configured if using Stripe.
6. Real product photos and inventory.
7. Client-approved Privacy, Terms, Shipping, and Return pages.
8. Kentucky/client accountant-approved tax handling.
9. Final test purchase.

## Payment warning

This store sells silver / precious-metal items. Confirm payment processor approval before launching card checkout.
