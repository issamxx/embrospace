<div align="center">

# EmbroSpace — Digital Embroidery E-Commerce Platform

**Full-Stack Commercial Web Platform built with Laravel 12, Filament 3, Tailwind CSS 4 & Vite 7**

![Laravel 12](https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP 8.2+](https://img.shields.io/badge/PHP-8.2+-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Filament 3](https://img.shields.io/badge/Filament-3.2-F59E0B?style=for-the-badge)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Vite 7](https://img.shields.io/badge/Vite-7-646CFF?style=for-the-badge&logo=vite&logoColor=white)

> 🔒 **Commercial Project Showcase:** This repository presents the architecture, features, and UI previews of **EmbroSpace**. Source code is kept private to protect intellectual property.

</div>

---

## 🖼️ UI Previews

### Storefront Homepage (Interactive Before/After Slider, Live Search, Dark/Light Theme)
![EmbroSpace Homepage](./embro_home.png)

### Custom Embroidery Digitizing & Client Showcase Gallery
![EmbroSpace Custom Designs](./embro_custom.png)

---

## ✨ Core Features Implemented

- **Digital Product Storefront:** Collection-based catalog browsing, hoop size & stitch count specifications, instant search with live autocomplete, shopping cart, and persistent wishlist.
- **Instant Checkout & Digital Delivery:** Automated order processing with secure post-purchase file downloads.
- **Custom Design Request Module:** End-to-end client workflow for submitting custom embroidery digitizing requests and showcasing completed client garments.
- **Role-Protected Admin Panel (Filament 3):** Custom `IsAdmin` middleware and Filament 3 resources for managing products, categories, custom design requests, and orders.
- **Technical SEO & Performance:** Dynamic `/sitemap.xml` generated from active catalog records, `/robots.txt`, and optimized Vite 7 + Tailwind CSS 4 frontend assets.

---

## 🏗️ High-Level Architecture

```mermaid
flowchart LR
    Client["Customer Browser"] --> Storefront["Laravel 12 Storefront (Blade + Tailwind 4 + Vite 7)"]
    Admin["Admin User"] --> Panel["Filament 3 Admin Panel (IsAdmin Middleware)"]
    Storefront --> DB["Relational Database (Products, Categories, Orders, Custom Designs)"]
    Panel --> DB
    Storefront --> Delivery["Protected Digital File Delivery"]
```

---

## 👨‍💻 Author & Contact

**Issam Derai** — Web & Mobile Developer | Network, Systems & Cybersecurity Technician  
🔗 [LinkedIn](https://www.linkedin.com/in/issam-derai) · 💻 [GitHub](https://github.com/issamxx) · 🌐 [Portfolio](https://issamxx.github.io/issam-derai-portfolio/) · ✉️ [deraiyissame@gmail.com](mailto:deraiyissame@gmail.com)

---

*© 2026 Issam Derai — All Rights Reserved.*
