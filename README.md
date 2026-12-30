# Restaurant Menu — Osteria Luna

A late-night Italian bistro menu site with category filters and a working order builder: pick dishes, set quantities and add-ons, and review your order in a modal before confirming. Built with vanilla HTML, CSS, and JavaScript. A learning project from my web development practice series.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**Live Demo:** https://restaurant-menu-project.vercel.app

## Screenshot

![Live demo screenshot](https://image.thum.io/get/width/1200/https://restaurant-menu-project.vercel.app/)

## Features

- 10-dish menu (Midnight Pizza, Luna Burger, Slow Sunday Pasta, Luna Tiramisu, and more) with photos and prices
- Category filters — All / Savory / Fresh / Sweet — with `aria-pressed` state
- Order builder: choose a dish, quantity (validated 1–20), and optional add-ons
- Live cart with item count, subtotal, delivery fee, and total, announced via `aria-live`
- Quick-add from menu cards, plus toast notifications when items are added
- Order review modal (Escape / backdrop click to close) before confirming
- Scroll-reveal animations with a `prefers-reduced-motion` fallback and a `<noscript>` fallback
- Responsive layout with breakpoints for tablet and mobile

> Note: this is a front-end demo — orders are simulated in the browser and nothing is sent to a server.

## Tech Stack

- HTML5 (semantic markup, labels, alt text)
- CSS3 (responsive layout, reveal animations)
- Vanilla JavaScript (cart state, filtering, modal, toasts)

## How to Run

```bash
git clone https://github.com/AyyazMunawar/restaurant-menu-project.git
cd restaurant-menu-project
```

Then open `index.html` in your browser. No build step or server needed.

## Project Structure

```
restaurant-menu-project/
├── index.html   # Hero, menu cards, order form, review modal
├── style.css    # Styling, responsive breakpoints, animations
├── script.js    # Filters, cart/order logic, modal, toast
└── images/      # Dish photos
```

## What I Learned

- Managing cart state in vanilla JS: quantities, add-ons, fees, and totals
- Validating form input in JavaScript when buttons bypass native form validation
- Accessible patterns: `aria-live` totals, labelled filters, focus handling in a modal
- Escaping values before inserting them with `innerHTML`

## Future Improvements

- Charge add-ons per item quantity and list them in the review summary
- Keep menu prices in one data source instead of repeating them in HTML and JS
- Compress dish photos (WebP) for faster loading

## Author

**Ayyaz Munawar** — BSIT student learning web development
GitHub: [@AyyazMunawar](https://github.com/AyyazMunawar)

## License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).
