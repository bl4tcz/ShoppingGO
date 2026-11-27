# ShoppingGO: a vanilla JavaScript storefront

**[Live demo](https://eynort.github.io/ShoppingGO/)** · HTML · CSS · JavaScript · JSON

![ShoppingGO screenshot](./screenshot.png)

A small phone store built without frameworks: the catalog is loaded from a JSON
file and rendered with plain JavaScript, with live search as you type.

## Features

- Product catalog loaded from [`products.json`](./products.json) with `fetch`
- Live search that filters products on every keystroke
- Optimized `.webp` product images
- Responsive layout
- Zero dependencies and no build step

## Run locally

```bash
git clone https://github.com/eynort/ShoppingGO.git
cd ShoppingGO
python3 -m http.server 8000   # fetch() needs a server, not file://
# open http://localhost:8000
```

To change the catalog, edit `products.json`.

## Project structure

| Path | What it is |
| :--- | :--- |
| `index.html` | Page markup |
| `app.js` | Loads the catalog and wires up search |
| `js/ui.js` | DOM rendering |
| `products.json` | Product data |
| `assets/img/` | Logo and product images |

## License

[MIT](./LICENSE)

## Author

**Bryant Caballero**, Senior Full Stack Developer:
[portfolio](https://dev.criollolabs.com) ·
[LinkedIn](https://www.linkedin.com/in/bryantdev/) ·
[GitHub](https://github.com/eynort)

If you found it useful, a ⭐ helps others find it.
