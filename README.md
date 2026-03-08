# TechnoAir Solutions — Industrial Company Website

A full React website for an industrial equipment distributor. Built with React 18, React Router v6, and CSS Modules.

## 🚀 Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Start dev server
npm start

# 3. Open http://localhost:3000
```

## 📁 Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── Navbar           # Fixed nav with brands dropdown
│   ├── HeroSlider       # Auto-scrolling brand hero
│   ├── StatsBar         # Key metrics strip
│   ├── AboutSection     # Company about section
│   ├── BrandCard        # Individual brand card
│   ├── BrandsSection    # Scrollable brands row
│   ├── ProductCard      # Product category card
│   ├── ServicesSection  # Services grid
│   ├── ClientsMarquee   # Auto-scrolling client logos
│   ├── ContactSection   # Contact form + info
│   ├── FAQ              # Accordion FAQ
│   └── Footer           # Site footer
│
├── pages/
│   ├── HomePage         # Assembles all home sections
│   ├── BrandPage        # All products for a brand
│   └── ProductCategoryPage  # Sub-products for a category
│
└── data/
    ├── brands.json      # ← Edit brands, products, features here
    └── company.json     # ← Edit company info, stats, services here
```

## ✏️ Customization Guide

### Change Company Info
Edit `src/data/company.json`:
- `name`, `tagline` — Company branding
- `stats[]` — Numbers in the stats bar
- `about` — About section text and team photo URL
- `services[]` — Services with icon names (from lucide-react)
- `clients[]` — Client logos (use image URLs)
- `contact` — Address, phone, email, hours

### Change Brands / Products
Edit `src/data/brands.json`:
- Each brand has: `name`, `slug`, `tagline`, `brief`, `heroImage`, `logo`, `color`
- `productCategories[]` — Each is a major product line with `image`, `brief`, `features[]`
- Product images are URLs — just replace with your own

### Color Palette
Edit `src/index.css` — all colors are CSS variables:
```css
--navy: #35426A
--light-bg: #F2F5F7
--slate: #7D879F
--periwinkle: #B9C1D6
...
```

### Add More Brands
Add a new object to `brands.json` array. The navbar dropdown and all pages update automatically.

### Real Sub-Products
In `ProductCategoryPage.jsx`, the `generateSubProducts()` function creates placeholder models.
Replace it with real product data — add a `subProducts[]` array inside each category in `brands.json`.
