# Flay documentation

Flay is an IoT dashboard for black soldier fly (BSF) maggot farms that puts biopod sensors, product stock, cash flow, warehouse and live notifications in one place. Each biopod shows its latest temperature, humidity, ammonia with an alert, and biomass against capacity, with sensor history and colony age in the detail view. It tracks storage capacity, feed composition and water reserve, keeps a product catalogue with stock updates and CSV export, and reports income, expenses and net balance with month-over-month change.

## Contents

- [Try it](#try-it)
- [Features](#features)
- [Platforms and technology](#platforms-and-technology)
- [Source code](#source-code)

## Try it

- Open the [live demo](https://flay-smoky.vercel.app) in a browser.
- Watch the [promo video](https://drive.google.com/file/d/12ZMVWtqVQv1NXqtMH5OW2IcEaw5V_Ffc/view).
- See the screenshots in the [README](../README.md).

## Features

- Biopod monitoring: latest temperature, humidity, ammonia (NH₃ alert) and biomass vs. capacity per biopod
- Biopod settings (phase, capacity) and detail view with sensor history and colony age/population
- Storage capacity, feed composition with low-stock badge, and water reserve overview
- Product catalogue with type filter, validated stock update form and CSV export
- Business cash flow: income, expense, net balance and month-over-month income change
- Warehouse IoT assets, latest stock movements and 24-hour logistics throughput (kg/h)
- Real-time notifications with unread badge and derived system health status
- Supabase email/password sign-in, responsive layout with mobile bottom navigation

## Platforms and technology

| | |
|---|---|
| Version | 1.2.0 |
| Category | IoT & Hardware |
| Platforms | Web |
| Built with | React, Supabase, Tailwind CSS, JavaScript |

## Source code

This repository is the public showcase. The source code is kept in a private repository and is available on request for hiring and client reviews.

Changes are listed in the [changelog](../CHANGELOG.md).
