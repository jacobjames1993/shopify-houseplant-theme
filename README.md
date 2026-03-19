# Houseplant Store — Shopify Theme

Custom Shopify theme for the UK's leading houseplant retailer, built on [Dawn](https://github.com/Shopify/dawn) — Shopify's reference theme.

## Prerequisites

- [Node.js](https://nodejs.org/) v18+
- [Shopify CLI](https://shopify.dev/docs/themes/tools/cli) v3+
- Access to the Shopify store (Partner or staff account)

## Setup

### 1. Install Shopify CLI

```bash
npm install -g @shopify/cli @shopify/theme
```

### 2. Clone this repo

```bash
git clone git@github.com:jacobjames1993/shopify-houseplant-theme.git
cd shopify-houseplant-theme
```

### 3. Authenticate with Shopify

```bash
shopify auth login --store your-store.myshopify.com
```

### 4. Start local development

```bash
shopify theme dev --store your-store.myshopify.com
```

This opens a local preview at `http://127.0.0.1:9292` with hot-reloading.

### 5. Push theme to Shopify

```bash
# Push to a development theme
shopify theme push --development

# Push to a specific theme
shopify theme push --theme <theme-id>
```

## Project Structure

```
├── assets/          # CSS, JS, images
├── config/          # Theme settings (settings_schema.json, settings_data.json)
├── layout/          # theme.liquid and password.liquid
├── locales/         # Translation files (en.default.json, etc.)
├── sections/        # Shopify sections (header, footer, product, etc.)
├── snippets/        # Reusable Liquid snippets
└── templates/       # Page templates (index, product, collection, etc.)
```

## Deployment

Theme deployment is automated via GitHub Actions. See [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).

**Required GitHub Secrets:**

| Secret | Description |
|--------|-------------|
| `SHOPIFY_FLAG_STORE` | Store URL (e.g. `your-store.myshopify.com`) |
| `SHOPIFY_CLI_THEME_TOKEN` | Theme access token from Shopify Partners |

On every push to `main`, the theme is automatically deployed to the live store.
On pull requests, a development theme preview is created for review.

## Customization

### Branding

Brand colors, fonts, and logo are configured in the Shopify Theme Editor (Customize) or directly in:

- `config/settings_data.json` — stored theme settings
- `config/settings_schema.json` — configurable settings schema
- `assets/base.css` — base stylesheet

### Adding Sections

Create new `.liquid` files in `sections/` and they'll be available in the Theme Editor.

## Dawn Base Theme

This theme is built on Dawn v15+. See [Dawn release notes](./release-notes.md) for the base changelog.
