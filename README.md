# Catalog Desk for Shopify

A local web form connected to an n8n workflow that turns product photos and short notes into a live Shopify listing.

## What It Does

1. Accepts brand name, category, base size, price, rough notes, and labeled photo URLs in `index.html`.
2. Sends the payload to an n8n webhook (`POST /webhook/shopify-listing-v2`).
3. Runs four parallel branches in n8n:
   - Converts base sizes to US, UK, EU, and CN using a fixed lookup table.
   - Generates a formatted HTML product description with Google Gemini.
   - Generates a product title with Google Gemini and adds the trademark symbol next to the brand name in code.
   - Orders product photos by label priority (Hero, Side, Back, Detail, Size Tag).
4. Publishes the product to Shopify through the Shopify Admin API and returns the live product ID and generated copy to the page.

## Project Files

- `index.html`: Local upload tool with live size conversion, photo ordering, storefront preview, and copy review.
- `shopify_listing_cloud_workflow.json`: Importable n8n workflow with all four parallel branches and Shopify node configuration.

## Setup

1. Create a Shopify development store and custom app with `read_products` and `write_products` scopes.
2. Save your Shopify Access Token and Google Gemini API key inside n8n Credentials.
3. Import `shopify_listing_cloud_workflow.json` into n8n, attach both credentials, and publish the workflow.
4. Open `index.html` in a browser and confirm the webhook URL under Endpoint Settings matches your n8n webhook.

## Usage

1. Enter the brand name, category, price, base size, and rough product notes.
2. Add direct image URLs and assign each photo a view label.
3. Check the Storefront Preview tab if you want to inspect the layout first.
4. Click Publish to Shopify. Once n8n responds, the live product link and generated copy appear on the page for review or manual edits.

## Tech Stack

HTML, CSS, JavaScript, n8n, Google Gemini API, and Shopify Admin API.
