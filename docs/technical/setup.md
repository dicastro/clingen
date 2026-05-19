# Local Development Setup

## Prerequisites

- Node.js 20.x or later
- npm 10.x or later
- Git

## Initial Setup

```bash
git clone https://github.com/{username}/{repo-name}.git
cd {repo-name}
npm install
```

## Development Server

```bash
npm run dev
```

Application available at `http://localhost:5173`

## Available Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Start Vite dev server with HMR |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint |
| `npm run lint:fix` | Run ESLint with auto-fix |
| `npm run format` | Run Prettier |
| `npm run type-check` | Run TypeScript compiler (no emit) |

Note: automated tests are not part of the development workflow until Phase 7. See [Phase Overview](../phases/overview.md) for the testing strategy.

## Environment Variables

Create `.env.local` for local overrides (not committed):

```
VITE_DEV_MODE=true
```

All environment variables must be prefixed with `VITE_` to be accessible in the browser.

## Project Configuration Files

| File | Purpose |
|------|---------|
| `vite.config.ts` | Vite build configuration, path aliases |
| `tsconfig.json` | TypeScript configuration |
| `tailwind.config.ts` | Tailwind CSS configuration |
| `.eslintrc.cjs` | ESLint rules |
| `.prettierrc` | Prettier formatting rules |

## Path Aliases

The `@/` alias maps to `src/`:

```typescript
import { useStore } from '@/store';
import { Button } from '@/components/ui/Button';
```

## Development Mode Features

When `VITE_DEV_MODE=true`:
- `debug` log level enabled in browser console
- Floating log panel available in classify page
- `not_implemented` criteria shown with distinct styling