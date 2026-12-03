# BesTea ☕

> A coffee shop website with a polished, animated UI, built with Next.js as a capstone project.

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![Next.js](https://img.shields.io/badge/Next.js-App_Router-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Status: in development](https://img.shields.io/badge/status-in_development-orange)

## About

**BesTea** is the website of a coffee shop. Visitors can browse the menu, read the shop's story, and find out where and when to visit. The site uses motion to make the shop feel warm and inviting: scroll-driven reveals, smooth page transitions and small hover effects.

This capstone project aims to show:

- A modern **Next.js App Router** architecture that uses Server Components by default
- **Production-quality animation** with Motion and GSAP, kept accessible and fast
- Clean, consistent engineering: TypeScript, small components and Conventional Commits

## Demo

🚧 **Live demo:** coming soon (planned deployment on Vercel)

Screenshots and an animation preview will be added once the first pages are built.

## Features (planned)

- **Animated hero:** a GSAP scroll-triggered intro for the BesTea brand
- **Menu:** coffee and drinks grouped by category, with animated filtering
- **Our story:** the shop's background, revealed section by section as you scroll
- **Visit us:** location, opening hours and contact details
- **Responsive design:** works well on mobile, tablet and desktop
- **Accessible motion:** every animation respects `prefers-reduced-motion`

## Tech Stack

| Tool | Purpose |
| --- | --- |
| [Next.js](https://nextjs.org/) | React framework (App Router, Server Components, routing) |
| [TypeScript](https://www.typescriptlang.org/) | Static typing across the codebase |
| [Tailwind CSS](https://tailwindcss.com/) | Utility-first styling |
| [Motion](https://motion.dev/) | Component animations: enter/exit, hover, layout transitions |
| [GSAP](https://gsap.com/) + [ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/) | Complex timelines and scroll-driven effects (via `@gsap/react`) |
| [Lucide](https://lucide.dev/) | Icon set |

## Getting Started

> **Note:** The Next.js app has not been scaffolded yet (see [Roadmap](#roadmap)). The steps below will work once the project setup milestone is done.

### Prerequisites

- [Node.js](https://nodejs.org/) 20.9 or later (current LTS recommended)
- npm (comes with Node.js)
- Git

### Installation

```bash
git clone https://github.com/earlkian8/flyrank-capstone.git
cd flyrank-capstone
npm install
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000) in your browser.

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server at `http://localhost:3000` |
| `npm run build` | Create a production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Lint the project |

## Project Structure

```
app/              # Routes, layouts and pages (Next.js App Router)
components/
  ui/             # Small primitives: buttons, cards, badges
  sections/       # Page sections: hero, menu, story, visit, footer
lib/              # Helpers and utilities
public/           # Static assets: images, fonts, icons
```

## Development Conventions

- **Server Components by default.** `"use client"` is added only to components that need Motion, GSAP, hooks or browser APIs. Animation logic lives in small client components.
- **One animation library per element.** Motion handles component-level animation and GSAP handles timelines and scroll effects. They never animate the same element.
- **Performance:** animate `transform` and `opacity` only. GSAP animations use `useGSAP()` with a scoped ref so they clean up automatically.
- **Accessibility:** semantic HTML, meaningful `alt` text via `next/image`, keyboard-accessible controls, labeled icon-only buttons, and reduced-motion support.
- **Commits** follow [Conventional Commits](https://www.conventionalcommits.org/), e.g. `feat(hero): add GSAP scroll-triggered intro`.

See [CLAUDE.md](CLAUDE.md) for the full coding guidelines.

## Roadmap

- [x] Repository setup: README, license, `.gitignore`, coding conventions
- [ ] Scaffold the Next.js app with TypeScript, Tailwind CSS and ESLint
- [ ] Install and configure Motion, GSAP (`@gsap/react`, ScrollTrigger) and Lucide
- [ ] Shared layout: header with navigation, and footer
- [ ] Hero section with GSAP scroll-triggered intro
- [ ] Menu section with category filtering and Motion layout transitions
- [ ] "Our story" section with scroll-driven reveals
- [ ] "Visit us" section: location, hours, contact
- [ ] Responsive and reduced-motion pass
- [ ] Deploy to Vercel and add live demo link and screenshots

## Author

**Earl Kian Bancayrin** · [GitHub @earlkian8](https://github.com/earlkian8)

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
