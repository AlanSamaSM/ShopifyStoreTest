# Building Your First Shopify Liquid Theme — Step by Step

## Prerequisites
- Node.js installed (v18+)
- Git installed
- A free Shopify Partner account → [partners.shopify.com](https://partners.shopify.com)
- VS Code (recommended)

## Step 1: Install Shopify CLI
```bash
npm install -g @shopify/cli
shopify version  # confirm installation
```

## Step 2: Scaffold a Theme
```bash
shopify theme init my-first-theme --clone-url https://github.com/Shopify/dawn.git
```
This clones **Dawn** (Shopify's official reference theme) as your starting point.

## Step 3: Understand the Theme Structure
| Folder | What it does |
|---|---|
| `layout/` | Outer HTML shell (`theme.liquid`) — header, footer, `{{ content_for_layout }}` |
| `templates/` | JSON files that define which sections appear on each page type |
| `sections/` | Reusable components with Liquid + `{% schema %}` for theme editor settings |
| `snippets/` | Small reusable partials, included via `{% render 'name' %}` |
| `assets/` | CSS, JS, images, fonts |
| `config/` | Global theme settings (colors, fonts, logo) |
| `locales/` | Translation strings |

## Step 4: Create a Development Store
- Log into your Shopify Partner dashboard
- Go to **Stores** → **Add store** → **Development store**
- This gives you a free store to test your theme on

## Step 5: Connect & Preview Your Theme Locally
```bash
cd my-first-theme
shopify theme dev --store your-dev-store.myshopify.com
```
- Opens a live preview URL (localhost)
- Hot-reloads as you edit files
- First time: authenticates via browser

## Step 6: Edit Sections & See Changes Live
- Modify files in `sections/` — changes appear instantly in the browser
- Liquid syntax basics: `{{ variable }}`, `{% if %}`, `{% for %}`
- Each section has a `{% schema %}` JSON block that defines what merchants can customize

## Workflow: Liquid Themes vs Headless (Vercel)

**Headless (Next.js + Vercel):**
```
VS Code → git push → GitHub → Vercel auto-deploys → site is live
```

**Liquid Theme (Shopify-hosted):**
```
VS Code → shopify theme push → Shopify hosts the theme directly
       → git push → GitHub (backup & version control only)
```

Key difference: **Shopify hosts and serves the theme** — no Vercel, no build step. GitHub is for version control, not deployment.

| Action | Command |
|---|---|
| Live preview while developing | `shopify theme dev --store your-store.myshopify.com` |
| Upload theme to store | `shopify theme push` |
| Publish as the live theme | `shopify theme publish` |

> **Tip:** You can add GitHub Actions later to auto-run `shopify theme push` on every push to `main` — giving you the same "push to deploy" feel as Vercel.

## Step 7: Push Your Theme to Shopify
```bash
shopify theme push
```
Uploads your local theme to the store's theme library.

## Step 8: Version Control with Git
```bash
git init
git add .
git commit -m "Initial theme setup"
git remote add origin <your-github-repo-url>
git push -u origin main
```

## Next Steps (to cover later)
- Customizing sections and creating new ones
- Working with product data and Liquid objects
- Theme settings and the config schema
- Deploying to a live store with `shopify theme publish`
- Theme Check linting with `shopify theme check`
