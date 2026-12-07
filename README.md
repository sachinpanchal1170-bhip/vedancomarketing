# Vedanco Marketing — Pricing Page

A responsive pricing and plan-comparison page for **Vedanco Marketing**, a social media marketing agency. Visitors can compare four monthly packages feature by feature. On mobile, each plan card has a one-tap WhatsApp enquiry button.

**Live demo:** [vedancomarketing.vercel.app](https://vedancomarketing.vercel.app)

![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

![Vedanco Marketing pricing page](docs/screenshot.png)

## Features

- **Four packages** (Starter, Growth, Premium, Elite) with monthly prices.
- **Desktop comparison table** grouped into categories: platforms covered, content deliverables, lead and sales system, reporting and support.
- **Mobile plan cards**: below the `md` breakpoint the table is replaced with one stacked card per plan, so nothing scrolls sideways.
- **WhatsApp enquiry (mobile view)**: each card's "Choose Plan" button opens WhatsApp with a pre-filled message naming the plan and price.
- **Data-driven content**: every plan, feature row and term lives in `src/data.ts`. Changing a price or adding a feature means editing that one file, not the markup.
- Fixed navbar that gains a blurred background on scroll, and a Framer Motion fade-in on the page header.

## Tech stack

| Layer | Tools |
|---|---|
| UI | React 19, TypeScript |
| Styling | Tailwind CSS v4 (`@tailwindcss/vite`), custom theme tokens in `src/index.css` |
| Animation / icons | Framer Motion, Lucide React |
| Utilities | `clsx` + `tailwind-merge` (a `cn()` helper) |
| Build | Vite 6 |
| Hosting | Vercel |

## Project structure

```
vedancomarketing/
├── public/logo.png
├── src/
│   ├── App.tsx      # Navbar, Header, MobilePricing, ComparisonTable, CommonSection
│   ├── data.ts      # PLANS, FEATURE_BLOCKS, COMMON_FEATURES (typed content)
│   ├── index.css    # Tailwind import and brand theme
│   └── main.tsx
├── index.html
└── vite.config.ts
```

## Getting started

**Prerequisites:** Node.js 18 or later.

```bash
git clone https://github.com/sachinpanchal1170-bhip/vedancomarketing.git
cd vedancomarketing
npm install
npm run dev       # http://localhost:3000
```

| Script | What it does |
|---|---|
| `npm run dev` | Start the dev server on port 3000 |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Type-check with `tsc --noEmit` |

No environment variables are needed.

## Updating content

- **Prices / plans:** edit `PLANS` in `src/data.ts`.
- **Feature rows:** edit `FEATURE_BLOCKS`. A value can be `true` / `false` (shown as ✓ / ✕) or a string such as `"12"`.
- **Terms shown under the table:** edit `COMMON_FEATURES`.
- **WhatsApp number:** search for `wa.me` in `src/App.tsx`.

## Possible improvements

- Make the mobile menu button open a menu (it is currently visual only).
- Add the "Choose Plan" WhatsApp button to the desktop comparison table, which currently has no call to action.
- Move the WhatsApp number and message template into `src/data.ts`.
- Add a monthly / quarterly toggle if the agency offers term pricing.

## Author

**Sachin Panchal**, Frontend Developer · [GitHub](https://github.com/sachinpanchal1170-bhip) · [LinkedIn](https://www.linkedin.com/in/sachin-panchal-a371802a8/)
