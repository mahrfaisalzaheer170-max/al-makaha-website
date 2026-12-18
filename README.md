# AL Makaha Sweet Bakers & General Store

Static storefront website for **AL Makaha Sweet Bakers & General Store** (Chak No. 219, Abadi Mirjana, Faisalabad Road, Jhang), featuring category filtering, product search, and direct WhatsApp ordering.

## Live Links

- **GitHub Pages:** `https://<username>.github.io/al-makaha-website/` *(update after deployment)*
- **Netlify:** `https://<site-name>.netlify.app/` *(update after deployment)*

## Project Structure

```text
al-makaha-website/
├── index.html      # Main storefront page (all links use relative ./images/ paths)
├── images/         # 39 extracted JPEG product & gallery photos
├── .gitignore
└── README.md
```

## Features

- Responsive storefront layout (desktop, tablet, mobile)
- Hero gallery, category cards, and About section
- 39 products across **Sweets**, **Bakery**, **Grocery**, **Snacks & Drinks**, and **Household**
- Live category filtering and search
- Direct WhatsApp order links and inquiry form
- Works on both root domains (Netlify) and subpaths (GitHub Pages) via relative `./images/...` paths

## Local Preview

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.
