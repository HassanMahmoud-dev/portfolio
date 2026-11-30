<div align="center">

# Hassan Mahmoud — Developer Portfolio

**Software Engineer · Full Stack Developer**

*A modern, data-driven developer portfolio showcasing production ERP systems, real-time healthcare applications, and full-stack e-commerce platforms.*

[![Vue.js](https://img.shields.io/badge/Vue.js-3.5-42b883?style=for-the-badge&logo=vuedotjs&logoColor=white)](https://vuejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178c6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8.0-646cff?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.2-38b2ac?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D20.19-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)

</div>

---

## Overview

This repository contains the source code for **Hassan Mahmoud's** personal engineering portfolio. Designed with an editorial architectural-grid aesthetic, it highlights full-stack engineering experience across **Vue.js**, **React.js**, **Node.js**, and **Laravel**, featuring production case studies, technical skills, work history, and instant CV access.

## Key Features

- **Editorial Light & Dark Theme**: Seamless theme switching with system `prefers-color-scheme` detection and persistent `localStorage` state.
- **Data-Driven Architecture**: Portfolio content, projects, skills, and experience are cleanly decoupled and managed through `src/data/fullstack.json`.
- **Interactive Project Gallery**: Full-screen `ImageGalleryModal` lightbox with thumbnail previews, smooth directional transitions, and full keyboard navigation (`←`, `→`, `Esc`).
- **Instant CV Preloading**: Prefetches `public/cv/Hassan-Mahmoud-Software-Engineer-CV.pdf` via `<link rel="prefetch">` and background `requestIdleCallback` for instant viewing and downloading.
- **Responsive & Animated UI**: Scroll-aware sticky header, active section tracking, mobile navigation drawer, and `IntersectionObserver`-powered scroll-reveal animations.

## Featured Projects

The portfolio highlights five production case studies defined in `src/data/fullstack.json`:

| Project | Category | Highlights | Live Demo |
| --- | --- | --- | --- |
| **Shamoukh Perfumes** | Freelance · E-Commerce | Laravel 13 + React 19 storefront with passwordless WhatsApp OTP auth, automated order confirmations, and dynamic shipping calculation. | [shamoukh-perfumes.com](https://shamoukh-perfumes.com/) |
| **Data Tech** | N SEVEN · Cloud ERP | Bilingual (Arabic/English) corporate & service e-commerce platform built with Laravel 12, PHP 8.2, MySQL, Blade, and Tailwind CSS on cPanel. | [web.datatech.click](https://web.datatech.click/) |
| **ETA Integration System** | ITEX · Enterprise ERP | Full-stack Egyptian Tax Authority (ETA) e-invoicing platform using Node.js, Vue.js, OracleDB, and Digital Signature authentication. | — |
| **Hospital Queue Management System** | ITEX · Real-Time Healthcare | Real-time queue orchestration and voice announcements using Vue.js, Node.js, Socket.IO, OracleDB, and Sequelize ORM. | — |
| **Hospital Management System (HMS)** | ITEX · Healthcare ERP | Multi-department healthcare ERP covering outpatient clinics, pharmacy, cafeteria, and HR with centralized real-time sync. | — |

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Core Framework** | Vue 3 (`<script setup>`), TypeScript, Vue Router, Pinia |
| **Styling & UI** | Tailwind CSS v4 (`@tailwindcss/vite`), Plus Jakarta Sans, Instrument Serif, JetBrains Mono, Material Symbols, Font Awesome |
| **Tooling & Quality** | Vite 8, `vue-tsc`, ESLint (`eslint-plugin-vue`, `@vue/eslint-config-typescript`), Prettier |

## Project Structure

```text
portfolio/
├── public/
│   ├── cv/
│   │   └── Hassan-Mahmoud-Software-Engineer-CV.pdf
│   ├── images/
│   │   └── Mypicture.jpg
│   ├── projects/
│   │   ├── Frontend/
│   │   │   └── mokhtarsk/
│   │   └── FullStack/
│   │       ├── DataTech/
│   │       ├── ETA/
│   │       ├── Queue/
│   │       ├── Shamoukh/
│   │       └── hospital/
│   └── favicon.svg
├── src/
│   ├── assets/
│   │   └── main.css
│   ├── components/
│   │   ├── FullStackSection.vue
│   │   └── ImageGalleryModal.vue
│   ├── data/
│   │   ├── fullstack.json
│   │   └── portfolio.json
│   ├── router/
│   │   └── index.ts
│   ├── stores/
│   │   └── counter.ts
│   ├── views/
│   │   └── portfolioView.vue
│   ├── App.vue
│   └── main.ts
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## Getting Started

### Prerequisites

- **Node.js**: `^20.19.0` or `>=22.12.0`
- **npm**: Included with Node.js

### Installation & Local Development

1. **Clone the repository:**

   ```bash
   git clone https://github.com/HassanMahmoud-dev/portfolio.git
   cd portfolio
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Start the development server:**

   ```bash
   npm run dev
   ```

   The app runs on `http://localhost:5173` (configured with `host: true` for local network testing).

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Vite development server with hot module replacement (HMR). |
| `npm run build` | Run `vue-tsc` type-checking and Vite production build in parallel. |
| `npm run build-only` | Run the Vite production build without type-checking. |
| `npm run preview` | Preview the production `dist/` bundle locally. |
| `npm run type-check` | Run `vue-tsc --build` to validate TypeScript types across `.ts` and `.vue` files. |
| `npm run lint` | Lint and auto-fix files using ESLint with cache enabled. |
| `npm run format` | Format files inside `src/` using Prettier. |

## Customization Guide

- **Update Portfolio Content**: Edit `src/data/fullstack.json` to update personal details, bio, featured projects, work experience, skills, languages, and education.
- **Replace Project Screenshots**: Add or update screenshots under `public/projects/FullStack/<ProjectName>/` and reference their paths in `src/data/fullstack.json`.
- **Update Resume / CV**: Replace `public/cv/Hassan-Mahmoud-Software-Engineer-CV.pdf` (keep the same filename or update `cvUrl` in `src/data/fullstack.json` and the prefetch link in `index.html`).

## Contact

- **GitHub**: [github.com/HassanMahmoud-dev](https://github.com/HassanMahmoud-dev)
- **LinkedIn**: [linkedin.com/in/hassan-mahmoud00](https://www.linkedin.com/in/hassan-mahmoud00/)
- **Email**: [hmido2622@gmail.com](mailto:hmido2622@gmail.com)
