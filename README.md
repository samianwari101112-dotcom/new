# Fallow & Form

Fallow & Form is a fictional homewares store built as a client demonstration. It uses React, JavaScript, Vite, and Tailwind CSS. The visual identity and generated photography are original to the demo.

## Run locally

Use Node.js 22.12 or later and npm. From this project folder, run:

```sh
npm ci
npm run dev
```

Open the local address printed by Vite. To verify the catalog and cart logic, run `npm test`. To compile and serve the production build, run `npm run build` followed by `npm run preview`.

## What you can try

- Browse exactly 100 products in four departments, with original local WebP images and product-specific attributes.
- Search product names, filter by department, subcategory and price, sort by price or name, and load further results.
- Use keyboard-accessible category menus, mobile navigation, Quick View and shareable product detail URLs with related products.
- Save a wishlist, add items to the shopping bag, adjust quantities, remove items and review totals. The bag and wishlist persist in browser storage.
- Try Demo Checkout and the newsletter signup. Both are local simulations. Checkout takes no payment, order or personal details. Newsletter addresses are discarded.

## Project structure

| Path | Contents |
| --- | --- |
| `src/data/catalog.js` | Product records, category definitions and collections |
| `src/components/` | Navigation, pages, product cards, dialogs, and footer |
| `src/store.js` and `src/useStore.js` | Hash routing, search, cart logic and persistence |
| `src/styles.css` | Design tokens, responsive styling and Tailwind imports |
| `public/images/` | Local WebP product and campaign images |
| `test/store.test.js` | Node tests for catalog integrity, search, routes and cart totals |
| `.github/workflows/deploy.yml` | GitHub Actions build, test and Pages deployment |

The first value in each product record is its stable ID. Keep IDs unchanged when editing or moving records so product URLs and saved carts keep working. Each image name uses the corresponding product ID. Prices are in US dollars.

## Publish on GitHub Pages

1. Push the contents of this folder to the `main` branch of a GitHub repository with GitHub Pages available. Include the hidden `.github` folder and the npm lockfile.
2. In the repository’s **Settings → Pages**, set **Source** to **GitHub Actions**.
3. Under **Actions → Deploy storefront to GitHub Pages**, run the workflow on `main` if a push has not started it. The workflow runs the catalog tests, builds `dist` and uploads it to Pages.
4. Open the URL reported in the deployment job or in **Settings → Pages**.

The relative Vite base and hash routes support GitHub Pages project paths such as `https://OWNER.github.io/REPOSITORY/#/shop`. The same build also works at a domain root.

[GitHub Pages workflow documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages) · [Vite static deployment guide](https://vite.dev/guide/static-deploy#github-pages)
