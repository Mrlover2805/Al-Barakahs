# 🍉 Al-Barakah's Fresh Cut Fruits

A modern, mobile-first **Progressive Web App (PWA)** for ordering handcrafted fresh fruit bowls — built with pure HTML, CSS, and vanilla JavaScript. No frameworks, no dependencies.

🌐 **Live Site:** [karthik291005.github.io/Al-Barakahs](https://karthik291005.github.io/Al-Barakahs/)
📸 **Instagram:** [@al_barakahs_fresh_fruits_](https://www.instagram.com/al_barakahs_fresh_fruits_)

---

## 📋 Table of Contents

- [Features](#features)
- [Pages](#pages)
- [Menu](#menu)
- [Pricing & Delivery](#pricing--delivery)
- [Payment Methods](#payment-methods)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)

---

## ✨ Features

- **Progressive Web App (PWA)** — installable on Android & iOS, works offline via Service Worker
- **Shopping Cart** — add items, adjust quantities, persisted with `localStorage`
- **Dynamic Delivery Charge Calculator** — area-based delivery pricing with dropdown selection
- **UPI QR Payment** — scan-and-pay with GPay, PhonePe, Paytm, BHIM, or any UPI app
- **WhatsApp Order Confirmation** — one-tap WhatsApp chat to confirm order and share payment screenshot
- **Dark Mode Toggle** — persisted across sessions
- **Scroll Reveal Animations** — smooth `IntersectionObserver`-based entrance animations
- **Fully Responsive** — optimised for mobile, tablet, and desktop

---

## 📄 Pages

| File | Description |
|------|-------------|
| `index.html` | Landing page — hero, menu preview, why-choose-us, stats, contact info |
| `order.html` | Full ordering page — all bowls with size selector and add-to-cart |
| `cart.html` | Cart review, delivery area selector, UPI QR payment, WhatsApp confirmation |
| `contact.html` | Contact details, address, social links, Google Maps embed |

---

## 🍓 Menu

### Solo Bowls
Single-fruit bowls, freshly cut daily.

| Bowl | Description |
|------|-------------|
| Watermelon Bowl | Juicy watermelon chunks, freshly cut and chilled |
| Muskmelon Bowl | Sweet, aromatic muskmelon cut fresh every morning |
| Banana Bowl | Fresh banana slices — energy-packed and naturally sweet |
| Papaya Bowl | Ripe papaya cubes — great for digestion and glowing skin |
| Sweet Lime Bowl | Tangy sweet lime segments — refreshing Vitamin C boost |
| Pineapple Bowl | Tropical pineapple chunks — sweet, tangy, and incredibly fresh |
| Strawberry Bowl | Premium strawberries — vibrant, juicy & antioxidant-rich |
| Apple Bowl | Crisp apple slices — an everyday classic full of fibre |
| Kiwi Bowl | Exotic kiwi slices — bursting with Vitamin C and flavour |

### Combo Bowls
Thoughtfully blended multi-fruit bowls.

| Bowl | Contents | Benefit |
|------|----------|---------|
| Hydration Bowl | Watermelon, Sweet Lime & Muskmelon | Ultimate hydration |
| Digest Ease Bowl | Papaya, Pineapple & Muskmelon | Nature's digestive remedy |
| Fit Fuel Bowl | Apple, Banana & Papaya | Power-packed for active days |
| Blood Builder Bowl | Pomegranate, Apple & Papaya | Rich in iron & antioxidants |
| Glow Up Bowl | Orange, Kiwi & Strawberry | Vitamin C glow from within |
| Immunity Shield Bowl | Kiwi, Orange, Apple & Pomegranate | Daily immunity armour |

---

## 💰 Pricing & Delivery

### Bowl Sizes & Prices

Bowls are available in multiple sizes. Prices start from:
- **250g** — from ₹45
- **450g** — from ₹79
- **500g** — from ₹69

### Delivery Charges

| Distance | Charge |
|----------|--------|
| 0 – 3 km | 🟢 FREE |
| 4 – 5 km | 🟡 ₹18 |
| 6 – 7 km | 🟠 ₹27 |
| 8 – 9 km | 🔴 ₹36 |
| 10 km+ | ⚫ ₹45+ |

> Delivery rate: **₹9 per km** beyond the free 3 km zone.

### Subscription Plans

| Plan | Price |
|------|-------|
| Weekly | ₹499 |
| Monthly | ₹2100 |

---

## 💳 Payment Methods

Payment is via **UPI QR Code** on the cart page.

Supported UPI apps:
- **GPay** (Google Pay)
- **PhonePe**
- **Paytm**
- **BHIM**
- Any UPI-compatible app

**Workflow:**
1. Scan the QR code shown in the cart
2. Pay the displayed amount
3. Screenshot the transaction
4. Send the screenshot via WhatsApp to confirm your order
5. Option to skip payment and confirm via WhatsApp only

---

## 🛠 Tech Stack

| Technology | Usage |
|------------|-------|
| HTML5 | Page structure and semantic markup |
| CSS3 | Styling, animations, dark mode, responsive layout |
| Vanilla JavaScript | Cart logic, UPI amount, delivery calculator, PWA install |
| Service Worker (`sw.js`) | Offline caching (PWA) |
| Web App Manifest (`manifest.json`) | PWA installability metadata |
| `localStorage` | Cart persistence and dark mode preference |
| `IntersectionObserver` | Scroll-reveal animations |
| Schema.org JSON-LD | SEO structured data for Google |

---

## 📁 Project Structure

```
Al-Barakahs/
├── index.html              # Homepage
├── order.html              # Order page
├── cart.html               # Cart & checkout
├── contact.html            # Contact page
├── shared.css              # Global styles (shared across all pages)
├── sw.js                   # Service Worker for PWA offline support
├── manifest.json           # PWA manifest
├── favicon.ico             # Browser favicon
├── favicon-32.png          # 32×32 favicon
├── favicon-192.png         # 192×192 favicon (PWA icon)
├── logo.jpg.jpeg           # Brand logo
├── googleb9b25c61a6534655.html  # Google Search Console verification
│
├── Bowl Images
│   ├── watermelonbowl.jpg
│   ├── muskmelonbowl.jpg
│   ├── bananabowl.jpg
│   ├── papayabowl.jpg
│   ├── sweetlimebowl.jpg
│   ├── pineapplebowl.jpg
│   ├── strawberrybowl.jpg
│   ├── applebowl.jpg
│   ├── kiwibowl.jpg
│   ├── hydrationbowl.jpg
│   ├── digesteasebowl.jpg
│   ├── fitfuelbowl.jpg
│   ├── bloodbuilderbowl.jpg / BloodBuilderBowl.jpg
│   ├── glowupbowl.jpg
│   └── immunityshieldbowl.jpg
│
├── Menu & Info Images
│   ├── solo menu.jpg.png
│   ├── mix menu.jpg.png
│   └── delivery criteria.jpg.png
│
└── Payment Images
    ├── scanner.jpg.jpeg / scanner.jpg.png   # UPI QR code
    ├── googlepay.jpg
    ├── phonepay.jpg
    ├── paytm.jpg
    └── bhim.jpg
```

---

## 🚀 Getting Started

This is a static website — no build step or server required.

### Run Locally

```bash
git clone https://github.com/Karthik291005/Al-Barakahs.git
cd Al-Barakahs
# Open index.html in your browser, or serve with any static server:
npx serve .
```

### Deploy to GitHub Pages

The site is already configured for GitHub Pages at:
```
https://karthik291005.github.io/Al-Barakahs/
```

To deploy your own fork:
1. Fork the repository
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Your site will be live at `https://<your-username>.github.io/Al-Barakahs/`

---

## 📍 Business Info

**Al-Barakah's Fresh Cut Fruits**
18-05-43, 3rd Line, Vijayawada, Andhra Pradesh

📞 Call / WhatsApp for orders and inquiries
📸 [Instagram](https://www.instagram.com/al_barakahs_fresh_fruits_)

---

## 📄 License

This project is the property of **Al-Barakah's Fresh Cut Fruits**. All rights reserved.