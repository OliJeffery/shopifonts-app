# Shopifonts — Font Previewer App

A Shopify theme app extension that adds an interactive font previewer block to your Online Store. Customers can type custom text and adjust size, letter spacing, line height, and case to preview your fonts before purchasing.

## What it does

- Renders a live font preview on any page in your theme
- Supports up to 6 font variants (Regular, Bold, Italic, etc.) loaded from WOFF2 files
- Controls: font size, letter spacing, line height, text transform, reset
- Configured entirely through the Shopify theme editor — no code required after setup

---

## Prerequisites

- A [Shopify store](https://shopify.com) (any plan, including trial)
- [Node.js](https://nodejs.org) v18 or later
- [Shopify CLI](https://shopify.dev/docs/api/shopify-cli) v3 or later

Install Shopify CLI:

```bash
npm install -g @shopify/cli
```

---

## Setup

### 1. Clone this repo

```bash
git clone https://github.com/YOUR_USERNAME/shopifonts-app.git
cd shopifonts-app
```

### 2. Create a Shopify app in the Dev Dashboard

1. Go to [dev.shopify.com/dashboard](https://dev.shopify.com/dashboard)
2. Click **Create app**
3. Name it anything (e.g. "Shopifonts")
4. Go to **Settings** and copy your **Client ID**
5. Go to **Distribution** and set it to **Unlisted** (so you can install it on your store)

### 3. Configure shopify.app.toml

Open `shopify.app.toml` and replace the placeholders:

```toml
client_id = "YOUR_CLIENT_ID"           # paste your Client ID here
application_url = "https://YOUR_STORE.myshopify.com"
dev_store_url = "YOUR_STORE.myshopify.com"
```

Replace `YOUR_STORE` with your store's subdomain (e.g. if your admin URL is `admin.shopify.com/store/my-fonts`, use `my-fonts`).

### 4. Install the app on your store

Run:

```bash
shopify app dev
```

Follow the prompts — it will open a browser and ask you to install the app on your store. After installation, press `Ctrl+C` to stop the dev server.

### 5. Deploy the extension

```bash
shopify app deploy
```

---

## Adding the block to your theme

1. Go to your Shopify admin → **Online Store → Themes → Customize**
   - Direct link: `https://admin.shopify.com/store/YOUR_STORE/themes/current/editor?template=product`
2. Click **Add section** in the left sidebar
3. Scroll to **Apps** and click **Shopifonts**
4. In the settings panel on the right:
   - Set **Font Family Name** (e.g. `Grotesk`)
   - For each variant you want to show, paste a **WOFF2 file URL** and set the weight/style
5. Click **Save**

### Uploading font files

To get a WOFF2 URL, upload your font files via Shopify admin:

1. Go to **Content → Files**
2. Click **Upload files** and select your `.woff2` files
3. Copy the URL Shopify provides — paste it into the variant's Font File URL field in the theme editor

---

## Customisation

All visual settings (font size range, letter spacing, line height, default preview text) can be adjusted in the theme editor without touching any code.

To add more than 6 variants or change the schema, edit `extensions/font-previewer/blocks/font-previewer.liquid` and redeploy with `shopify app deploy`.
