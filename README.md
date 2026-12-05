# Hakuna Matata Fragrance

An ICT final project showcasing a perfume-shopping website for Hakuna Matata Fragrance. The site is built primarily with HTML and CSS, with a small amount of JavaScript for interactive behavior.

## Explore the website

The project is a collection of linked static pages. Start at the repository's `index.html`; it redirects visitors to the login page. From there, explore the shopping experience:

1. **Login and account access** — `WebPages/login.html` is the entry point for the login/account flow, including the login, sign-up, and forgotten-password work.
2. **Home** — `WebPages/home.html` introduces the fragrance brand, highlights categories and best sellers, and provides links into the collection.
3. **Product collection** — `WebPages/productsection.html` presents the fragrance catalog, category and price controls, product cards, and a link to the scent quiz.
4. **Product details** — `WebPages/productinfo.html` is the product information page linked from product cards.
5. **Wishlist** — `WebPages/wishlist.html` is where visitors can review saved products.
6. **Shopping cart** — `WebPages/cart.html` collects selected products before checkout.
7. **Checkout** — `WebPages/checkout.html` continues the purchase flow.
8. **Receipt and thank-you** — `WebPages/receipt.html` completes the checkout journey.
9. **Scent quiz / surprise** — `WebPages/quiz.html` offers a small interactive gift-box surprise.

Use the navigation links, wishlist actions, and floating cart link to move between the shopping pages. Some controls and pages are part of a front-end project demonstration; no back-end or live payment service is documented here.

## Run locally

This is a static website. Clone or download the repository, then serve the project root using a local web server and open `index.html` in your browser. For example, with Python installed:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>. Serving from the project root keeps the page and asset paths working as intended.

**Live Preview :** <https://arbat1004.github.io/hakuna-matata-fragrance/>

## Project structure

- `index.html` — entry page and redirect to the account flow
- `WebPages/` — website pages, stylesheets, scripts, and image assets
- `Design/` — project design materials and references

## Contributors

- **Hamdan Jafar** — login, sign-up, and forgotten-password experience; product section.
- **Palak Ijaz** — cart, wishlist, checkout, and receipt/thank-you pages.
- **Arbat1004 (project creator)** — all remaining project work and pages.

## Built with

HTML, CSS, and JavaScript.
