# Phase 1 – Project Foundation

## Goals

Establish the complete technical foundation so that all subsequent phases can focus on domain logic rather than infrastructure. The application must be deployable and accessible at the end of this phase.

## Deliverables

### Repository and CI/CD
- GitHub repository with `.gitignore`, `LICENSE`, `README.md`
- GitHub Actions workflow: `lint → type-check → build`
- Cloudflare Pages connected to GitHub repository
- Automatic production deploy on push to `main`
- Automatic preview deploy on push to any other branch

### Project Scaffold
- Vite 5 + React 18 + TypeScript 5 initialised
- `@/` path alias configured in `vite.config.ts` and `tsconfig.json`
- ESLint + Prettier configured and enforced in CI
- No test framework in this phase

### Core Dependencies
```
react, react-dom
react-router-dom (v6)
zustand
mitt
i18next, react-i18next
tailwindcss, postcss, autoprefixer
```

```
Dev: eslint, prettier, typescript
```

### Application Shell
- `HashRouter` with routes:
  - `#/` — Home (purpose, quick-start, disclaimer)
  - `#/classify` — Classification workflow (empty shell with placeholder)
  - `#/diagnostics` — Diagnostic viewer (empty shell)
  - `#/about` — About, disclaimer, spec document download links
- 404 / catch-all route
- Responsive layout: Header with navigation, main content area, footer
- Language selector wired to i18next (EN/ES, English as default)
- Initial translation files in place (keys can have placeholder values)

### Store Foundation
- All Zustand slices defined with their full TypeScript types
- Slices contain initial state only — no logic yet
- Store exported and accessible throughout the app

### Spec Registry Foundation
- `src/spec/types.ts` with all shared interfaces:
  `CriterionStrategy`, `EvaluationContext`, `CriterionResult`, `SpecImplementation`, etc.
- `src/spec/registry.ts` with empty registry map and typed lookup functions
- Directory structure for `src/spec/genes/brca1/v1.2/` and `brca2/v1.2/` created (index files only, no criteria yet)
- `src/config.ts` with `ACTIVE_SPEC_VERSIONS` map

### Static Data Assets (Prepared, Not Yet Used)
- `src/data/brca1/v1.2/` and `src/data/brca2/v1.2/` directories created
- Table 4 and Table 9 xlsx files converted to JSON and placed here
- BayesDel static data file prepared and placed here

### Documentation
- All `docs/` files committed

## Acceptance Criteria

- [ ] `npm run build` succeeds with zero errors and zero warnings
- [ ] `npm run lint` passes with zero errors
- [ ] `npm run type-check` passes with zero errors
- [ ] Cloudflare Pages production deploy succeeds
- [ ] Application is accessible at Cloudflare Pages URL
- [ ] Branch preview deployments work
- [ ] Language switch EN ↔ ES works (even with placeholder text)
- [ ] Navigation between all routes works
- [ ] No console errors in browser

## Out of Scope for Phase 1

- Any classification logic
- Any external API calls
- Any real content beyond structural placeholders
- Automated tests