# TS Tech Solutions — E-commerce storefront v4

## Configured store preferences
- Multiple brands (brand values are deliberately marked as awaiting confirmation until your supplier/brand list is supplied).
- Price display support in INR.
- Pan-India delivery messaging and 6-digit PIN-code capture.
- Shopping cart with quantity controls and browser-local cart persistence.
- WhatsApp order submission to +91 70107 35175.
- Bank transfer workflow after order confirmation / proforma invoice. No bank details are invented or exposed.

## Files
- `index.html` — storefront, filters, cart and WhatsApp checkout.
- `products.js` — editable product catalogue. Update brand and price fields here.
- `README.md` — these instructions.

## Important before publishing
The included products are starter catalogue examples, not confirmed stock. Prices are `null` until you enter your actual selling prices. The website then displays those prices in INR and calculates the cart subtotal. Do not publish guessed prices or brands.

Edit `products.js` for each product:
```js
{ id: 'SKU-001', name: 'Product name', category: 'Category', brand: 'Actual brand', price: 125.00, unit: 'piece', description: 'Verified specifications', icon: '▣' }
```
`price` must be a number in INR, or `null` while awaiting a verified price. Add/remove products by editing the `window.TS_PRODUCTS` array.

## Publish on GitHub Pages
1. Extract the ZIP.
2. Upload `index.html` and `products.js` to the root of your existing `ts-tech-solutions` repository, replacing the old `index.html` and adding/replacing `products.js`.
3. Commit both files to the branch configured in GitHub Pages (usually `main`, folder `/root`).
4. Wait for Pages to deploy and refresh your existing website URL.

## Payment and production limitations
This is a static storefront. WhatsApp carries the order request; it does not charge a customer or automatically verify a bank transfer. The customer submits an order request and TS Tech Solutions confirms stock, price, GST, shipping and bank details on an official invoice. For automated payment collection, order records, inventory and shipping labels, connect a backend/e-commerce platform and a payment gateway separately.
