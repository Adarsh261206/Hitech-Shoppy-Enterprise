<div align="center">
  <img src="assets/images/logo/hi-tech.computer.Services.webp" alt="Hi-Tech Shoppy Logo" width="180"/>
  <h1>Hitech-Shoppy-Enterprise</h1>
  <p>
    <strong>Enterprise-Grade Digital Storefront & Service Management Platform</strong>
  </p>
  <p>
    <img src="https://img.shields.io/badge/status-active-success.svg" alt="Status" />
    <img src="https://img.shields.io/badge/version-2.0.0-blue.svg" alt="Version" />
    <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    <img src="https://img.shields.io/badge/deploy-ready-ff6a00.svg" alt="Deploy" />
    <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=fff" alt="HTML5" />
    <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=fff" alt="CSS3" />
    <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=000" alt="JavaScript" />
    <img src="https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=fff" alt="PHP" />
  </p>
</div>

---

## Overview

**Hi-Tech Computer Services** — serving **1000+ clients since 2002** — is a Microsoft Certified, CCNA, and A+ accredited IT solutions provider based in Thane, India. This platform serves as a comprehensive digital storefront and service catalog, enabling clients to explore hardware products, software subscriptions, security systems, and corporate IT infrastructure solutions.

The platform is built for **performance**, **scalability**, and **seamless Vercel deployment**, with a clean separation of concerns — static assets, backend API, and server configuration are fully isolated for maintainability.

---

## Services

| Service | Description |
|---|---|
| **Laptops & Computers** | All types of laptops, custom PC builds, workstation & gaming PC builds |
| **Peripherals** | Keyboards, mice, printers, projectors, networking equipment, ergonomic accessories |
| **Security Solutions** | CCTV surveillance, biometric access control, data security, firewall solutions |
| **Software & Subscriptions** | OS licensing, Microsoft 365, cloud backup, antivirus, CRM/ERP/HRM solutions |
| **Office IT Infrastructure** | Network cabling, server setup, workstation deployment, cloud storage, power backup |
| **Corporate Supply** | Bulk hardware/software procurement, maintenance contracts, AMC services |

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | HTML5, CSS3 (Bootstrap 4, Owl Carousel, AOS), Vanilla JavaScript |
| **Backend** | PHP (contact form handling with HTML email notifications) |
| **Assets** | Font Awesome, Cameron Icon Pack, Google Fonts |
| **Maps** | Google Maps JavaScript API |
| **Analytics** | Google Analytics 4 (G-LMG312PJ5P) |
| **Hosting** | Vercel-ready (static-first architecture) |

---

## Project Structure

```
Hitech-Shoppy-Enterprise/
├── *.html                          # 10 static pages (root-level for SEO)
│
├── assets/
│   ├── css/
│   │   ├── style.css               # Custom styles
│   │   ├── responsive.css          # Responsive breakpoints
│   │   └── vendor/                 # 11 third-party CSS libs
│   ├── js/
│   │   ├── theme.js                # Custom theme logic
│   │   ├── map-helper.js           # Google Maps integration
│   │   └── vendor/                 # 13 third-party JS libs
│   ├── images/                     # Organized by category
│   │   ├── brand-logo/             # Partner brand logos (12 brands)
│   │   ├── services/               # Service showcase images
│   │   ├── slider/                 # Hero banner images
│   │   ├── favicon/                # Multi-platform favicons
│   │   ├── logo/                   # Company logos
│   │   └── ...                     # Resources, team, backgrounds
│   ├── fonts/                      # Font Awesome icon fonts
│   └── plugins/                    # Cameron icon pack
│
├── api/
│   └── contact.php                 # Contact form email handler
│
├── server-config/                  # Server-specific configs
├── data/                           # Application data
└── .gitignore
```

---

## Performance Optimizations

- **Vendor/Custom Separation** — Third-party libraries isolated in `vendor/` for cache optimization and easier upgrades
- **Static-First Architecture** — All assets served directly, zero build step, instant Vercel deployment
- **Optimized Images** — WebP format used where possible for modern browsers
- **Async Script Loading** — Non-blocking JavaScript execution
- **Vanilla JS** — No heavy framework overhead, lightweight and fast

---

## Deployment (Vercel)

### One-Click Deploy

[![Deploy to Vercel](https://vercel.com/button)](https://vercel.com/new/git/external?repository-url=https://github.com/Adarsh261206/Hitech-Shoppy-Enterprise)

### Manual Deploy

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy from project root
vercel --prod
```

No build configuration needed — Vercel auto-detects static HTML.

> **Note:** The contact form (`api/contact.php`) requires PHP runtime. For Vercel, use Vercel Serverless Functions or an external form service like Formspree.

---

## Local Development

```bash
# Clone the repo
git clone https://github.com/Adarsh261206/Hitech-Shoppy-Enterprise.git

# Serve with any static server (PHP for form handling)
php -S localhost:8000

# Or use Python
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser.

---

## Roadmap

- [x] Digital storefront with full service catalog
- [x] Contact form with email notification
- [x] Google Analytics integration
- [x] Google Maps integration
- [x] Multi-page service details with breadcrumbs
- [x] Responsive design (mobile/tablet/desktop)
- [ ] Security hardening (XSS, CSP headers)
- [ ] SSL certificate enforcement
- [ ] Backend authentication for admin panel
- [ ] Product inventory management
- [ ] Online ordering / checkout flow
- [ ] Customer portal for service requests

---

## Contact

**Hi-Tech Computer Services**  
Surya Enclave, Opposite Tulsidham Bus Stop, Thane  
📞 +91 98333 61853  
✉️ dhnanjay@hitechshoppy.com

---

<div align="center">
  <p>Built with ❤️ for Hi-Tech Computer Services — <em>Customer First, Quality Always</em></p>
  <p>
    <a href="https://www.facebook.com/hitechshoppythane/">Facebook</a> •
    <a href="https://www.instagram.com/hitechshoppy_/">Instagram</a> •
    <a href="https://www.vcogs.net/">Designed by Vcogs Digital Media</a>
  </p>
</div>