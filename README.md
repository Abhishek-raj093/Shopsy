# 🚀 Shopsy

<p align="center">
  <img src="src/assets/Hero.png" alt="Shopsy landing page" />
</p>

<div align="center">
  <img src="https://img.shields.io/badge/-Vite-black?style=for-the-badge&logo=vite&logoColor=FFD62E" alt="Vite" />
  <img src="https://img.shields.io/badge/-React-black?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/-Tailwind_CSS-black?style=for-the-badge&logo=tailwindcss&logoColor=38B2AC" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/-JavaScript-black?style=for-the-badge&logo=javascript&logoColor=F7DF1E" alt="JavaScript" />
</div>

<p align="center">
  <img src="src/assets/logo.png" alt="Shopsy logo" width="120" />
</p>

---

## 🌟 Overview

Shopsy is a responsive e-commerce landing page built with React and Vite. It presents a fashion and lifestyle shopping experience with promotional offers, product collections, top-rated items, newsletter signup, customer testimonials, and an order popup.

The page combines warm orange accents, Tailwind CSS layouts, an automated product carousel, scroll reveal animations, and a light/dark theme. It adapts across desktop, tablet, and mobile screen sizes for a consistent shopping-focused presentation.

The experience includes:

- 🛍️ Promotional product hero with looping slides
- 👕 Top-selling and top-rated product collections
- 🌙 Responsive light and dark themes
- 🛒 An order popup connected to shop call-to-action buttons
- 📩 Newsletter subscription section
- 💬 Customer testimonials in a responsive carousel
- 📱 Responsive navigation and layout

> This repository contains the storefront frontend only. Search, order, subscription, and social links are interface concepts and are not connected to backend services.

---

## 📑 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Scripts](#scripts)
- [Customization](#customization)
- [Deployment](#deployment)

---

## ✨ Features

- Responsive navigation with category links and theme controls
- Promotional hero carousel for men's wear, women's wear, and sales
- Product grid with ratings and color details
- Top-rated product cards with order actions
- Promotional banner and newsletter subscription section
- Customer testimonial slider
- Order popup
- Light and dark theme support
- Scroll reveal animations with AOS

---

## 🛠️ Tech Stack

- **React 18** - Component-based UI development
- **Vite 5** - Development server and production bundler
- **Tailwind CSS 3** - Utility-first styling
- **React Icons** - Interface icons
- **React Slick** - Hero and testimonial carousels
- **AOS** - Scroll reveal animations
- **Slick Carousel** - Carousel styles

---

## 📁 Project Structure

```text
Shopsy/
├── public/
│   └── vite.svg
├── src/
│   ├── assets/
│   │   ├── hero/
│   │   ├── shirt/
│   │   ├── website/
│   │   ├── women/
│   │   ├── Hero.png
│   │   └── logo.png
│   ├── components/
│   │   ├── Banner/
│   │   ├── Footer/
│   │   ├── Hero/
│   │   ├── Navbar/
│   │   ├── Popup/
│   │   ├── Products/
│   │   ├── Subscribe/
│   │   ├── Testimonials/
│   │   └── TopProducts/
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
├── package-lock.json
├── postcss.config.js
├── tailwind.config.js
└── vite.config.js
```

---

## ⚡ Getting Started

### 📋 Prerequisites

- Node.js 18 or newer
- npm

### 🔧 Installation

1. **📥 Clone the repository:**

   ```bash
   git clone <repository-url>
   cd Shopsy
   ```

2. **📦 Install dependencies:**

   ```bash
   npm install
   ```

3. **▶️ Start the development server:**

   ```bash
   npm run dev
   ```

4. **🌐 Open the local app:**

   Visit [http://localhost:5173](http://localhost:5173), or the URL printed by Vite.

No environment variables are required for the current frontend.

---

## 📜 Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint across the project |

---

## 🎨 Customization

- Edit the primary and secondary brand colors in `tailwind.config.js`.
- Update product data in `src/components/Products/Products.jsx` and `src/components/TopProducts/TopProducts.jsx`.
- Update promotional slides in `src/components/Hero/Hero.jsx`.
- Update testimonials in `src/components/Testimonials/Testimonials.jsx`.
- Replace the storefront images under `src/assets/`.
- Update storefront links and footer details in `src/components/Navbar/Navbar.jsx` and `src/components/Footer/Footer.jsx`.

---

## 🚀 Deployment

- **Build command:** `npm run build`
- **Output directory:** `dist`

Deploy the generated `dist` directory with Vercel or any static hosting provider.

---

**Shopsy** - Discover products and shop in style.
