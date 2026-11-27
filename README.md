# E-Commerce Storefront (React)

A product catalogue and cart built with React 18 and React Router. Products load from a REST API. You can filter them by brand, category and price range, and your cart is saved in the browser so it's still there after a refresh.

**Live demo:** https://react-stan-e-commerce-website.netlify.app/

## Features

- **Product listing** fetched from a REST API with Axios
- **Filters:** select several brands and categories, plus a min–max price range. Brand and category options are built from the product data, not hard-coded.
- **Cart:** add and remove items and see a running total. The cart is saved to `localStorage`.
- **Routing:** `/` for products and `/carts` for the cart, using React Router v6

## Tech stack

React 18 · React Router 6 · Axios · CSS · Create React App · Netlify

## Project structure

```
e-commerce-app/
└── src/
    ├── App.js                 # routes
    └── Components/
        ├── Product.js         # listing + filter logic
        ├── Card.js            # product card / add to cart
        ├── Cart.js            # cart page, totals, remove
        └── styles/
```

## Run locally

```bash
cd e-commerce-app
npm install
npm start      # http://localhost:3000
```
