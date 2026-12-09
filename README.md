# LocalMart — neighborhood marketplace demo

LocalMart is a responsive, no-build demo for a neighborhood shop marketplace and home-services booking experience. It includes a customer storefront and a merchant studio dashboard.

## Demo routes

- `/` — customer storefront with product categories, local shops, shopping bag, demo checkout, and service-request form.
- `/customer/` — customer storefront shortcut.
- `/merchant/` — merchant dashboard with sample sales, inventory editing, product creation, order status updates, and service requests.

## Run locally

Open `index.html` in a browser, or serve the folder with any static web server. For example:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`. No build tools or dependencies are required. Cart and merchant catalog changes are stored in browser local storage.

## GitHub Pages

The site is static and can be hosted from the repository root. In GitHub, open **Settings → Pages**, select **Deploy from a branch**, then choose `main` and `/(root)`. The Pages URL will appear in the Pages settings once the deployment completes.

## Demo limitations

This project is a front-end prototype. Product, store, order, rating and service data are illustrative. Checkout and booking requests show local demo confirmations; they do not process payments, send requests, or use a server/database. User changes are stored only in the current browser.
