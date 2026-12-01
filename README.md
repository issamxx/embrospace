<div align="center">

# EmbroSpace — Digital Embroidery E-Commerce Platform & Native Android App

**Full-Stack Commercial Web Platform (Laravel 12) + Native Android App (Kotlin & Jetpack Compose)**

![Laravel 12](https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP 8.2+](https://img.shields.io/badge/PHP-8.2+-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.3-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-Material_3-4285F4?style=for-the-badge&logo=android&logoColor=white)
![Filament 3](https://img.shields.io/badge/Filament-3.2-F59E0B?style=for-the-badge)

> 🔒 **Commercial Project Showcase:** This repository presents the architecture, features, and UI previews of **EmbroSpace (Web & Android)**. Source code is kept private to protect intellectual property.

</div>

---

## 📱 Native Android App Previews (Kotlin + Jetpack Compose)

![EmbroSpace Android App Showcase](./embro_app_showcase.jpg)

| Home & Before/After Slider | Shop Catalog & Filters | PayPal & WhatsApp Checkout | Custom Digitizing Upload |
| :---: | :---: | :---: | :---: |
| ![Android Home](./embro_app_home.png) | ![Android Shop](./embro_app_shop.png) | ![Android Checkout](./embro_app_checkout.png) | ![Android Custom Design](./embro_app_custom.png) |

---

## 🖼️ Web Platform UI Previews

### Storefront Homepage (Interactive Before/After Slider, Live Search, Dark/Light Theme)
![EmbroSpace Homepage](./embro_home.png)

### Custom Embroidery Digitizing & Client Showcase Gallery
![EmbroSpace Custom Designs](./embro_custom.png)

---

## ✨ Core Features Implemented

- **Digital Product Storefront (Web & Mobile):** Collection-based catalog browsing (2,800+ designs), interactive Before/After comparison slider, live search with autocomplete, shopping cart with thumbnails and quantity controls, and persistent wishlist.
- **Native Android App (`Kotlin + Jetpack Compose`):** Connected to a dedicated `/api/v1/...` Laravel REST API with automatic server discovery, Dark/Light themes matching the web palette, offline preview catalog, and multipart image upload for custom digitizing requests.
- **PayPal & WhatsApp Checkout + Order Notifications:** Supports PayPal order checkout and 1-click WhatsApp fallback ordering, with instant email notifications (`NewOrderNotificationMail`) and a role-protected Admin Orders Dashboard (`/admin/orders`) for payment verification and manual delivery tracking.
- **Performance & Asset Optimization:** Eliminated N+1 queries, added `Cache::remember` query caching, lazy/async image decoding, and optimized media assets (reducing project storage footprint by >95% while keeping full visual quality).
- **Technical SEO:** Dynamic `/sitemap.xml` generated from active catalog records and `/robots.txt`.

---

## 🏗️ High-Level Architecture

```mermaid
flowchart LR
    Web["Web Browser (Responsive Blade + JS)"] --> Laravel["Laravel 12 Core + REST API (/api/v1)"]
    Android["Native Android App (Kotlin + Jetpack Compose)"] --> Laravel
    Admin["Admin Dashboard (/admin/products & /admin/orders)"] --> Laravel
    Laravel --> DB["MySQL Database (Products, Categories, Orders, Custom Designs, Users)"]
    Laravel --> Mail["Order Notification Emails & PayPal / WhatsApp Flow"]
```

---

## 👨‍💻 Author & Contact

**Issam Derai** — Web & Mobile Developer | Network, Systems & Cybersecurity Technician  
🔗 [LinkedIn](https://www.linkedin.com/in/issam-derai) · 💻 [GitHub](https://github.com/issamxx) · 🌐 [Portfolio](https://issamxx.github.io/) · ✉️ [issamexd@gmail.com](mailto:issamexd@gmail.com)

---

*© 2026 Issam Derai — All Rights Reserved.*
