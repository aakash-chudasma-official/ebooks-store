# Talkmate Digital Store

A static, mobile-friendly storefront for Talkmate's nine digital products.

## Publish to GitHub Pages

1. Create a public GitHub repository, e.g. `talkmate-store`.
2. Upload `index.html`, `styles.css` and the `assets` folder to the repository root.
3. In **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
4. Save. Visit the URL GitHub Pages provides.

## Product links

Each product is a full clickable `<a class="card">` element with its provided Razorpay URL. Links navigate in the **same tab** (no `target="_blank"`).

## Update products

Edit the matching `<a class="card"> ... </a>` section in `index.html` to change title, description, price, cover, or checkout URL. Book covers are CSS-styled illustrations, not the original book artwork. Replace them with your own approved cover image assets later if desired.

## Notes

- No filters, tracking pixel, analytics, scripts requiring a server, or shopping cart.
- The nine listed product prices and Razorpay URLs were provided by the store owner.
- The website itself doesn't process payments; payment occurs on Razorpay.
- Test each live Razorpay link, offer availability and fulfillment before promoting the store.
