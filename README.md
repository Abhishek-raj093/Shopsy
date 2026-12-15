# Shopsy

Shopsy is a responsive e-commerce landing page built with React and Tailwind CSS. It showcases a promotional hero carousel, product collections, top-rated products, a newsletter subscription section, customer testimonials, dark mode, and an order popup.

## Features

- Responsive product and category layout
- Promotional hero slider
- Top-selling and top-rated product sections
- Light and dark theme toggle
- Product order popup
- Newsletter subscription form
- Customer testimonial carousel
- Scroll reveal animations with AOS
- Footer with navigation and social links

## Tech Stack

- React 18
- Vite 5
- Tailwind CSS 3
- React Icons
- React Slick
- Slick Carousel
- AOS

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Installation

```bash
git clone <repository-url>
cd Shopsy
npm install
```

### Development

Start the local development server:

```bash
npm run dev
```

Vite will print the local URL, usually `http://localhost:5173`.

### Production Build

```bash
npm run build
npm run preview
```

The production files are generated in `dist/`.

### Lint

```bash
npm run lint
```

## Project Structure

```text
Shopsy/
├── public/
├── src/
│   ├── assets/          # Images and visual assets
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
├── postcss.config.js
├── tailwind.config.js
└── vite.config.js
```

## Customization

- Edit the primary and secondary brand colors in `tailwind.config.js`.
- Update product data in `src/components/Products/Products.jsx` and `src/components/TopProducts/TopProducts.jsx`.
- Update hero slides in `src/components/Hero/Hero.jsx`.
- Update testimonial content in `src/components/Testimonials/Testimonials.jsx`.
- Replace images under `src/assets/`.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |
