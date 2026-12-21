# Catalog Desk for Shopify

Review a storefront preview from product photos, size, price, and notes. When the operator chooses to publish, an n8n workflow formats the sizes, orders the images, drafts the title and description, and creates the product in the configured Shopify store.

## Live demo

No public publishing demo has been verified. The preview can be inspected locally without publishing.

## Tech stack

HTML, CSS, JavaScript, n8n, Google Gemini, and the Shopify Admin API.

## Getting started

```powershell
git clone https://github.com/nomankhan0347893-web/Shoipfy-4u.git
cd Shoipfy-4u
Start-Process .\index.html
```

For a preview, enter sample product details and review them without pressing **Publish to Shopify**. No frontend build is required.

To connect your own development store:

1. Import [the cloud workflow](shopify_listing_cloud_workflow.json) into n8n. Configure Gemini credentials and connect a Shopify development store with an app allowed to read and write products.
2. Review its webhook, size tables, image order, and product creation node. Restrict access to your webhook before connecting it to the page.
3. Replace the bundled endpoint with your own n8n webhook under **Endpoint Settings**. This export is configured to create a product, not just a draft, when the request reaches Shopify. Use a development store and dummy catalog data while testing.

## Configuration

No local environment variables are required by the static frontend. Keep the Shopify Admin API token and Gemini key in n8n credentials, not in the HTML.

[Apache 2.0 license](LICENSE)
