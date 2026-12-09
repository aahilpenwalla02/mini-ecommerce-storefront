# Mini Store

Aahil Penwalla — Final (Capstone) Lab Project  
Web Development I

## Live website

https://aahilpenwalla02.github.io/mini-ecommerce-storefront/

## About the project

Mini Store is a small shopping website built with HTML, CSS, and
JavaScript. It loads products from DummyJSON and lets visitors filter
products, sort prices, manage a cart, and complete a demo checkout.

This is a student project. It does not collect payments or send real orders.

## Features

- Products fetched from a public API
- Loading and friendly network error messages
- Demo sale prices and out-of-stock products
- Category filtering and price sorting
- Add to cart with quantities instead of duplicate rows
- Decrease quantities and remove products
- Updated item count, subtotals, and grand total
- Empty-cart message
- Checkout validation and order confirmation
- Responsive Flexbox layout for desktop and phone screens

## Files

- index.html: Page structure, filters, cart, and checkout form
- styles.css: Styling, hover effects, badges, and responsive layout
- script.js: Product fetching, rendering, filtering, cart, and checkout
- products-fallback.json: Supplied data for temporary development use

## Run locally

Open a terminal in the project folder and run:

python3 -m http.server 8000

Then open:

http://localhost:8000/index.html

An internet connection is needed to fetch the live product catalog.
The cart resets when the page reloads.

## Product data

API: https://dummyjson.com/products

The response contains a products array. The script transforms that array
and adds demo overrides for selected sale and out-of-stock products.
The final website uses the live API.

## Testing completed

- Confirmed products load from the live API.
- Captured the loading message using network throttling.
- Tested the friendly error message using DevTools Offline mode.
- Checked category filtering and both price sort directions.
- Added the same product twice and confirmed one row with quantity 2.
- Checked that two mascaras and one eyeshadow total $33.97.
- Tested decreasing quantities and removing the last unit.
- Tested removing an entire cart item.
- Confirmed the empty cart shows a $0.00 total.
- Tested missing checkout information and successful demo checkout.
- Checked the layout at desktop and 390-pixel phone widths.
- Tested products, filtering, sorting, cart changes, and checkout
  on the deployed GitHub Pages website.

## Deployment

The website is hosted on GitHub Pages using the main branch
and the repository root folder.

