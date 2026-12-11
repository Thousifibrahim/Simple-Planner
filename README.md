# Simple Planner

A browser-based AI-assisted and voice-controlled task planner with a clean, responsive interface.

## Stack

- React 19 and TypeScript
- Vite
- Tailwind CSS
- Vitest and ESLint

## Infrastructure

- **Cloudflare Pages** hosts the static frontend.
- Build command: `npm run build`
- Output directory: `dist`
- No server-side credentials are required in the browser bundle.

Current deployment: [https://askto-do.pages.dev/](https://askto-do.pages.dev/)

The Cloudflare project and custom hostname will be aligned with the repository name during the account migration.

## Local development

```bash
npm install
npm run dev
```

Use `npm run build` for a production build and `npm run type-check` for TypeScript validation.