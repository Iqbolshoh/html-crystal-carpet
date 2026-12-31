# 🧶 Crystal Carpet — Carpet Factory Landing Page

A one-page website for a premium carpet manufacturer: 🪡 handwoven and machine-made collections, 🏢 commercial solutions, 🏭 the manufacturing process, 🖼 a work gallery and 📩 a project contact form.

Plain **HTML, CSS and JavaScript**. No build step, no framework, no backend. ⚡

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Bootstrap%20Icons-7952B3.svg?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap Icons">
  <img src="https://img.shields.io/badge/Dark%20mode-supported-222.svg?style=for-the-badge" alt="Dark mode">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

## 📚 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🧭 Page Sections](#-page-sections)
- [🚀 Getting Started](#-getting-started)
- [🎨 Customizing](#-customizing)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- ⏳ **Loading screen** with a spinning ring and the brand name.
- 🖼 **Hero slider:** three full-screen photos that change every 5 seconds, with clickable dots and a light parallax effect on scroll.
- 🌙 **Light and dark theme** with one click, remembered in `localStorage`.
- 🧭 **Sticky navigation** that turns solid on scroll and highlights the section you are reading.
- 📱 **Mobile menu:** a hamburger button opens a full-screen menu that closes after a tap.
- 🛍 **Product cards** for three collections, each with a badge, specs and a starting price.
- 🔢 **Animated counter** ("14 years of excellence") that counts up when the About section comes into view.
- 🖼 **Work gallery** with hover captions and a click-to-open lightbox.
- 🏭 **Four-step process timeline:** material selection, dyeing, weaving, quality control.
- 📩 **Contact form** with client-side checks and toast notifications for success and errors.
- 📰 **Newsletter field** in the footer.
- ✨ **Scroll reveal** animations, a back-to-top button and smooth scrolling between sections.
- 📐 **Responsive** layout at 1024, 768 and 480 px breakpoints.

## 📸 Screenshots

### 🏠 Hero

| Light theme | Dark theme |
| :---: | :---: |
| ![Hero, light theme](./screenshots/hero.png) | ![Hero, dark theme](./screenshots/hero-dark.png) |

| Second slide |
| :---: |
| ![Hero, second slide](./screenshots/hero-slide-2.png) |

### 🛍 Products

| Collection | Card on hover | Dark theme |
| :---: | :---: | :---: |
| ![Products](./screenshots/products.png) | ![Product card on hover](./screenshots/products-hover.png) | ![Products, dark theme](./screenshots/products-dark.png) |

### 🏭 About and Process

| About | About, dark theme | Process timeline |
| :---: | :---: | :---: |
| ![About](./screenshots/about.png) | ![About, dark theme](./screenshots/about-dark.png) | ![Process](./screenshots/process.png) |

### 🖼 Gallery

| Gallery grid | Lightbox |
| :---: | :---: |
| ![Gallery](./screenshots/gallery.png) | ![Gallery lightbox](./screenshots/gallery-lightbox.png) |

### 📩 Contact form

| Contact section | Filled in | Dark theme |
| :---: | :---: | :---: |
| ![Contact](./screenshots/contact.png) | ![Contact form filled in](./screenshots/contact-filled.png) | ![Contact, dark theme](./screenshots/contact-dark.png) |

| ❌ Validation error | ✅ Message sent |
| :---: | :---: |
| ![Contact form error](./screenshots/contact-error.png) | ![Contact form success](./screenshots/contact-success.png) |

### 📰 Footer

| Footer | Newsletter subscribed |
| :---: | :---: |
| ![Footer](./screenshots/footer.png) | ![Newsletter success](./screenshots/newsletter-success.png) |

### 📱 Mobile (390 px)

| Hero | Menu | Products | About |
| :---: | :---: | :---: | :---: |
| <img src="./screenshots/mobile-hero.png" alt="Mobile hero" width="200"> | <img src="./screenshots/mobile-menu.png" alt="Mobile menu" width="200"> | <img src="./screenshots/mobile-products.png" alt="Mobile products" width="200"> | <img src="./screenshots/mobile-about.png" alt="Mobile about" width="200"> |

| Process | Contact | Hero, dark | Gallery, dark |
| :---: | :---: | :---: | :---: |
| <img src="./screenshots/mobile-process.png" alt="Mobile process" width="200"> | <img src="./screenshots/mobile-contact.png" alt="Mobile contact" width="200"> | <img src="./screenshots/mobile-hero-dark.png" alt="Mobile hero, dark theme" width="200"> | <img src="./screenshots/mobile-gallery-dark.png" alt="Mobile gallery, dark theme" width="200"> |

### 🗺 Whole page

<details>
<summary>Show the full-page screenshot</summary>

![Full page](./screenshots/full-page.png)

</details>

## 🧭 Page Sections

| Anchor | Section | What it shows |
| --- | --- | --- |
| `#home` | 🏠 Hero | slider, headline, two call-to-action buttons, key numbers |
| `#products` | 🛍 Products | handwoven, machine-made and commercial collections |
| `#about` | 🏭 About | company story, animated years counter, certifications |
| `#gallery` | 🖼 Gallery | six installations with a lightbox |
| `#process` | ⚙️ Process | four manufacturing steps on a timeline |
| `#contact` | 📩 Contact | address, phones, emails and the message form |

## 🚀 Getting Started

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Iqbolshoh/html-crystal-carpet.git
cd html-crystal-carpet
```

### 2️⃣ Run it

Open `index.html` in a browser. It works straight from disk.

Or serve the folder with any static web server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

It runs as is on GitHub Pages or any static host. Photos come from Unsplash and icons from the Bootstrap Icons CDN, so an internet connection is needed for them.

> ℹ️ The contact and newsletter forms are front-end only: they validate the input and show a notification, but send nothing. Connect them to your own backend or a form service to receive messages.

## 🎨 Customizing

- 🎨 **Colors:** edit the CSS variables at the top of `assets/style.css` (`:root` for light, `[data-theme="dark"]` for dark).
- 🖼 **Photos:** replace the Unsplash URLs in `index.html` (hero slides use inline `background-image`).
- ⏱ **Slider speed:** change `setInterval(nextSlide, 5000)` in `assets/script.js`.
- 🛍 **Products, gallery, steps:** copy a `.product-card`, `.gallery-item` or `.step` block in `index.html`.

## 🗂 Structure

```
html-crystal-carpet/
├── index.html          # The whole page: navigation, hero, products, about, gallery, process, contact, footer
├── assets/
│   ├── style.css       # Design tokens (light/dark), layout, animations, responsive breakpoints
│   └── script.js       # Loader, theme, slider, navigation, scroll reveal, counter, forms, lightbox
├── screenshots/        # Pictures used in this README
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

- 🧱 **HTML5:** semantic sections, one page, no templates.
- 🎨 **CSS3:** custom properties for theming, Grid and Flexbox, keyframe animations, no framework.
- ⚙️ **Vanilla JavaScript:** `IntersectionObserver`, `localStorage`, no packages and no build.
- 🔣 **[Bootstrap Icons](https://icons.getbootstrap.com)** from CDN.
- 📷 **[Unsplash](https://unsplash.com)** photos.

## 🤝 Contributing

Contributions are welcome! 💡 A few ideas:

- 📨 connect the contact form to a real backend or form service;
- 🔍 a product details modal for the "View Details" and "Learn More" buttons;
- 🌍 Uzbek and Russian versions of the page;
- 🖼 local, optimized images instead of remote ones.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/my-idea`.
3. Commit, push and open a pull request.

## 📄 License

[MIT](LICENSE) © 2026 Iqbolshoh Ilhomjonov. Photos: [Unsplash](https://unsplash.com/license).

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
