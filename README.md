<p align="center">
  <img src="assets/icon.png" width="96" alt="Flay logo" />
</p>

<h1 align="center">Flay — Smart Maggot Farming</h1>

<p align="center"><b>An IoT dashboard for black soldier fly (BSF) maggot farms: biopod sensors, product stock, cash flow, warehouse and live notifications in one place.</b></p>

<p align="center">
  <img alt="Platform: Web" src="https://img.shields.io/badge/platform-Web%20(desktop%20%2B%20mobile)-374BFF" />
  <img alt="React 18" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black" />
  <img alt="Tailwind CSS 3" src="https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?logo=tailwindcss&logoColor=white" />
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-Auth%20%2B%20Postgres%20%2B%20Realtime-3FCF8E?logo=supabase&logoColor=white" />
  <img alt="Vercel" src="https://img.shields.io/badge/Hosted%20on-Vercel-000000?logo=vercel&logoColor=white" />
</p>

> 🇮🇩 **Ringkasan:** Flay adalah dashboard web untuk budidaya maggot BSF: monitoring sensor tiap biopod (suhu, kelembapan, amonia, biomassa), katalog produk dan stok, arus kas, gudang dan aset IoT, serta notifikasi real-time. Repositori ini adalah *showcase* publik; kode sumber bersifat privat.

<p align="center">
  <img src="assets/promo.gif" width="800" alt="Flay walkthrough: monitoring, biopod detail, catalogue, cash flow, stock update, storage and notifications" />
</p>

## Preview

| | | |
|:---:|:---:|:---:|
| <img src="assets/preview-1.png" width="280" alt="Smart monitoring" /><br/>Smart monitoring | <img src="assets/preview-2.png" width="280" alt="Biopods" /><br/>Biopods | <img src="assets/preview-3.png" width="280" alt="Biopod detail" /><br/>Biopod detail |
| <img src="assets/preview-4.png" width="280" alt="Product catalogue" /><br/>Product catalogue | <img src="assets/preview-5.png" width="280" alt="Business cash flow" /><br/>Cash flow | <img src="assets/preview-6.png" width="280" alt="Warehouse" /><br/>Warehouse |

## About

Flay gives the operators of a BSF maggot farm one screen for the whole operation. Each growth unit
(biopod) reports temperature, humidity, ammonia and biomass; the dashboard shows the latest readings,
flags unsafe values and lets the operator adjust a biopod's phase and capacity. The same app tracks the
finished products that come out of the farm, their stock and the money they bring in, plus the warehouse
that stores them.

It is a responsive web app: a floating sidebar on desktop and a bottom navigation bar on phones and
tablets, so it can be used next to the biopods as well as in the office.

## Features

- **Secure sign-in**: email and password through Supabase Auth, with the session kept in the browser.
- **Smart monitoring**: per-biopod temperature, humidity, ammonia (NH₃, highlighted when it goes above
  the safe level) and biomass against capacity; colony details (population, age, hatch date, strain);
  grid or column view; storage capacity, feed composition with low-stock badges and water reserves.
- **Biopod settings and detail**: change a biopod's phase and capacity with validation, and see its
  latest sensor history.
- **Product catalogue**: stock per product with its source colony and biopod, filters by product type,
  a validated **stock update** form, the best-stocked product highlighted, and CSV export.
- **Cash flow**: net balance and month-over-month income change, with a detailed cash-flow view.
- **Warehouse**: IoT asset list, the latest stock movements in and out, and logistics throughput
  (average kg per hour and kg in/out over the last 24 hours).
- **Notifications**: live unread badge through Supabase Realtime, delete one or all, automatic
  mark-as-read, and a system health status (critical / attention / normal) derived from recent alerts.
- **Responsive and accessible**: desktop and mobile layouts, and animations that turn off when the
  user prefers reduced motion.

## Tech stack

| Area | Technology |
| --- | --- |
| Front end | React 18, Tailwind CSS 3, MUI 6 (tooltips and theme) |
| Backend | Supabase: Auth, Postgres with Row Level Security, Realtime |
| Motion and icons | GSAP, Feather icons, self-hosted Poppins font |
| Quality | ESLint with zero warnings, Jest + React Testing Library unit tests |
| Hosting | Vercel static build with security headers (CSP, HSTS) |

## Architecture

```
React single-page app (desktop + mobile layouts)
 ├─ Monitor   – biopods, sensors, feed, water, storage capacity
 ├─ Product   – catalogue, stock updates, cash flow, CSV export
 ├─ Storage   – IoT assets, stock movements, throughput
 └─ Notifications – live feed and system health
        │  Supabase JS (Auth, PostgREST, Realtime)
        ▼
Supabase: Auth · Postgres + Row Level Security · Realtime
        ▲
Sensor readings for each biopod are stored in the same database
```

All data comes from Supabase; there is no separate custom server. Access to every table is meant to be
limited to signed-in operators through Row Level Security.

## Screenshots

Desktop (1440×900) and mobile (390×844) captures of every screen:

| Desktop | Mobile |
|:---:|:---:|
| <img src="assets/screenshots/desktop-01-login.png" width="480" alt="Sign in" /> | <img src="assets/screenshots/mobile-02-monitoring.png" width="200" alt="Monitoring on mobile" /> |
| <img src="assets/screenshots/desktop-05-biopod-settings.png" width="480" alt="Biopod settings" /> | <img src="assets/screenshots/mobile-06-catalogue.png" width="200" alt="Catalogue on mobile" /> |
| <img src="assets/screenshots/desktop-09-update-stock.png" width="480" alt="Stock update" /> | <img src="assets/screenshots/mobile-12-storage.png" width="200" alt="Storage on mobile" /> |
| <img src="assets/screenshots/desktop-14-notifications.png" width="480" alt="Notifications" /> | <img src="assets/screenshots/mobile-14-notifications.png" width="200" alt="Notifications on mobile" /> |

The full set is in [`assets/screenshots`](assets/screenshots). All screenshots and the walkthrough come
from the production build with clearly **fictional sample data**; no real farm or customer data is shown.
Full-resolution files and the walkthrough video are also in the
[Google Drive showcase folder](https://drive.google.com/drive/folders/1hdalPOsRbkDC29ZozZjzUz5H_R8MNiAx).

## Demo

- **Live app:** [flay-lpd4.vercel.app](https://flay-lpd4.vercel.app/) (sign-in requires an operator account)
- **Walkthrough video (MP4):** [Google Drive](https://drive.google.com/file/d/12ZMVWtqVQv1NXqtMH5OW2IcEaw5V_Ffc/view)

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source code

The source code is kept in a **private repository**. It is available on request for hiring and
technical review; please get in touch through GitHub.

<p align="center">
  <img src="assets/source/private-repo.png" width="800" alt="The private Flay source repository on GitHub" />
</p>

## Contact

GitHub: [@qalvinahmad](https://github.com/qalvinahmad)

## License

The text and images in this showcase repository are © 2026 Alvin Ahmad, shared for portfolio
viewing. The application source code is private and is not licensed through this repository.
