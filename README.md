# Food_ordering_web

![WhatsApp Image 2024-07-31 at 12 14 34_7f6a556a](https://github.com/user-attachments/assets/06f6422f-2fa0-4b6f-a6b1-ff1fce770392)


# Foodie Delight v1.0.0

**Release date:** 14 December 2026

First stable release of **Foodie Delight**, an online food ordering website built with HTML5, CSS3, JavaScript and Bootstrap 5. It covers the full journey from browsing the menu to a delivered order, with customer accounts and a restaurant admin panel. It runs entirely in the browser with no backend.

## Highlights

- **7-page site:** Home, Menu, About, Contact, Login/Signup, Checkout and Admin Panel
- **Customer accounts:** sign up and log in; checkout requires a signed-in user
- **Restaurant admin panel:** separate login, live order dashboard with status tracking
- **Fun menu tools:** Budget Meal Generator and Random Dish Picker
- **Group Bill Divider** at checkout

## What's New

### Menu & Ordering
- 15 dishes across 4 categories: Pizza, Burgers, Sandwiches and Veg Starters
- Category filter on the menu page
- Spice level selector (Mild / Medium / Hot) per item before adding to cart
- Shopping cart with add, update quantity and remove, a live total and a cart badge in the navbar
- Cart persists across page reloads via `localStorage`

### Fun Tools
- **Budget Meal Generator:** enter a budget and get a random combo of dishes that fits it
- **Random Dish Picker ("Try Your Luck"):** surprises you with one random dish

### Accounts & Checkout
- Customer signup and login (`auth.js`)
- Checkout is gated behind login and redirects to the login page when no user is signed in
- Delivery form: name, phone, address, city and pincode
- **Group Bill Divider:** split the order total evenly across a chosen number of people
- Payment by **Cash on Delivery**
- Order confirmation with a receipt
- Each order gets a unique ID (e.g. `FD1001`) from a persistent counter

### Restaurant Admin Panel
- Separate admin login, reachable from the "Restaurant Admin" footer link or the login page
- Dashboard counters for Total, Pending, Accepted and Delivered orders
- Filter orders by status
- Order cards show customer details, items with spice level, total, payment method and timestamp
- Move orders from Pending to Accepted to Delivered
- Refresh button to reload the latest orders

### Pages
- **Home:** hero banner, popular categories, featured items
- **About:** story, mission, ingredients and chefs
- **Contact:** contact form, address and opening hours

## Tech Stack

| Layer | Technology |
|---|---|
| Structure | HTML5 |
| Styling | CSS3, Bootstrap 5.3.3 (Login, Checkout, Admin) |
| Logic | Vanilla JavaScript (ES6+): `script.js`, `auth.js`, `checkout.js`, `orders.js`, `admin.js` |
| Storage | Browser `localStorage` |

## Known Limitations

- **Client-side only.** Users, orders and the cart live in the browser's `localStorage`, so data is per-browser and per-device.
- **Not production-secure.** Customer and admin authentication is handled in browser JavaScript. Do not use it for real accounts or sensitive data without adding a backend.
- Cash on Delivery is the only payment method.
- No live order notifications. The admin panel needs a manual **Refresh** to pick up new orders.

## Getting Started

1. Download or clone the repository.
2. Open `index.html` in a modern browser.
3. Browse the menu, add items to the cart, sign up, then check out.
4. To manage orders, use the **Restaurant Admin** link in the footer.

Bootstrap and icons load from a CDN, so an internet connection is needed for full styling on the Login, Checkout and Admin pages.

## Roadmap

- Backend and database for real authentication and shared orders
- Online payment gateway
- Live order updates and notifications
- Search on the menu page

## Credits

Built by **Nemish Variya** as the final project of the Skill Based Training Program (Full Stack Web Development with AI/ML) at CDIAC, Surat, under Mr. Himanshu Rakholiya. Institute mentor: Ms. Bhakti K. Patel, Tapi Diploma Engineering College.
