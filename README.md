# AJ Brand Shoes — Shopify theme

A responsive Shopify Online Store 2.0 theme starter for AJ Brand Shoes. The visual identity uses ink black, warm cream, and copper; storefront prices and checkout currency are controlled by your Shopify store settings and product data.

## Included
- Custom AJ wordmark header, announcement bar, navigation, search, cart count, and footer newsletter form
- Home page hero, featured collection, and brand story section
- Product and collection templates, product variant/quantity selection, cart, and contact form
- Responsive styling and keyboard-friendly navigation basics
- Sections are editable in Shopify's theme editor

## Install in Shopify
1. Download this repository as a ZIP from GitHub (Code → Download ZIP), or package the theme files as a Shopify theme ZIP.
2. In Shopify Admin, open **Online Store → Themes → Add theme → Upload zip file** and upload the theme ZIP.
3. Open **Customize** on the uploaded theme. Choose your hero/story images and select the collection for the featured products.
4. Add your real shoes in **Products → Add product**. Add product photos, USD prices, sizes as variants, descriptions, inventory, and shipping details. Create a collection and add your products to it. The theme does not invent products or accept test purchases.
5. Create **About** and **Contact** pages under **Online Store → Pages**. Assign the `contact` template to the contact page. Add links to your navigation menu under **Content → Menus** (or **Online Store → Navigation**, depending on your Shopify admin).
6. Confirm the store currency under **Settings → Store details → Store currency**. Shopify checkout uses the store's configured currency/markets.
7. Preview, test product variants and checkout, add policy/contact details, then publish when ready.

## Theme structure
- `layout/theme.liquid` — global layout
- `templates/` — home, collection, product, page, contact, and cart templates
- `sections/` — configurable storefront sections
- `snippets/product-card.liquid` — reusable product card
- `assets/` — styling and small interaction script

## Important
This repository contains theme source code; it cannot log in to or modify your Shopify admin automatically. Product catalog, real product photography, shipping/tax rules, payment setup, domain, and checkout settings must be configured in Shopify. Use only product images and brand assets you have permission to use.
