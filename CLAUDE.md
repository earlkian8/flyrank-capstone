# CLAUDE.md

Guidance for Claude (and other AI assistants) working in this repository.

## Project

**BesTea**: a coffee shop website built with Next.js as a capstone project, focused on a polished, animated UI. Planned sections: hero, menu, our story, visit us (location/hours/contact), footer.

## Stack

- **Framework:** Next.js (App Router) with TypeScript
- **Styling:** Tailwind CSS
- **Animation (UI):** Motion — import from `motion/react`
- **Animation (timelines / scroll):** GSAP with `@gsap/react` (`useGSAP` hook) and ScrollTrigger
- **Icons:** Lucide — import from `lucide-react`
- **Runtime:** Node.js LTS, npm

## Commands

```bash
npm run dev     # start dev server at http://localhost:3000
npm run build   # production build
npm run start   # run production build
npm run lint    # lint the project
```

## Project Structure

```
app/          # routes, layouts, pages (App Router)
components/   # reusable UI components
  ui/         # small primitives (buttons, cards)
  sections/   # page sections (hero, menu, story, visit, footer)
lib/          # helpers and utilities
public/       # static assets
```

## Conventions

### General
- Use TypeScript for all new files (`.ts` / `.tsx`); avoid `any`.
- Use functional components and named exports for components.
- File names: `PascalCase.tsx` for components, `camelCase.ts` for utilities.
- Keep components small; extract a section into `components/sections/` once it grows past ~150 lines.

### Server vs. client components
- Components are Server Components by default.
- Add `"use client"` only to components that use Motion, GSAP, hooks, or browser APIs.
- Keep animation logic in small client components and render them from server components.

### Animation
- **Motion** for component-level animation: enter/exit, hover, tap, layout transitions (`motion.div`, `AnimatePresence`).
- **GSAP** for complex timelines and scroll-driven effects.
- Always use `useGSAP()` with a `scope` ref instead of raw `useEffect` so animations are cleaned up automatically.
- Register plugins once: `gsap.registerPlugin(useGSAP, ScrollTrigger)`.
- Don't animate the same element with both Motion and GSAP.
- Respect `prefers-reduced-motion` (Motion's `useReducedMotion`, or `gsap.matchMedia()`).
- Prefer animating `transform` and `opacity` for performance.

### Icons
- Import individual icons: `import { ArrowRight } from "lucide-react"`.
- Size icons with the `size` prop or Tailwind classes; add `aria-hidden="true"` to decorative icons and an `aria-label` to icon-only buttons.

### Accessibility
- Use semantic HTML (`<header>`, `<main>`, `<nav>`, `<section>`).
- Every image needs meaningful `alt` text (use `next/image`).
- Interactive elements must be keyboard accessible.

## Git

- Follow **Conventional Commits**: `type(scope): description`
  - Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `chore`
  - Lowercase, imperative mood, no trailing period
  - Example: `feat(hero): add GSAP scroll-triggered intro`
- Keep commits small and focused on one change.

## When Making Changes

- Run `npm run lint` and `npm run build` before suggesting a commit.
- Don't add new dependencies without explaining why.
- Ask before deleting files or making large refactors.