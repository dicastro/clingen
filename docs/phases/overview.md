# Development Phase Overview

## Guiding Principles

- Each phase produces a **fully deployable, functional application**
- The Cloudflare Pages deployment must succeed at the end of each phase
- No shortcuts or patches — refactor existing code if needed for new features
- Future phases are considered when designing current phase architecture
- The application degrades gracefully when external services are unavailable
- All criteria (active and inactive) are represented in code from the start

## Phase Summary

| Phase | Name | Key Deliverables | Status |
|-------|------|-----------------|--------|
| 1 | Project Foundation | Repo, CI/CD, base architecture, routing, shell, i18n wiring | Planned |
| 2 | Variant Input & Gene Selection | HGVS entry, gene selector, spec registry, annotation fetch | Planned |
| 3 | Criteria Engine Core | Strategy infrastructure, BRCA1/2 criteria (static/offline only) | Planned |
| 4 | External Data Integration | gnomAD, VEP, SpliceAI, ClinVar APIs with caching | Planned |
| 5 | Classification & Reporting | Combination rules, classification result, PDF/JSON export | Planned |
| 6 | Diagnostics & Polish | Log viewer, diagnostic export/load, UI refinement, full i18n | Planned |
| 7 | Additional Genes | Second gene specification (TBD) | Planned |

## Architectural Decisions Applicable to All Phases

- **Framework**: React 18 + TypeScript + Vite
- **State**: Zustand with slice pattern
- **Events**: mitt
- **Styling**: Tailwind CSS
- **Routing**: React Router v6 with HashRouter
- **i18n**: i18next + react-i18next
- **Testing**: Vitest + React Testing Library
- **Deployment**: Cloudflare Pages (GitHub integration, preview per branch)
- **No backend**: all logic runs client-side
- **Pattern**: Strategy per criterion per gene per spec version
- **Discovery**: automatic registry — new criteria appear in UI without UI code changes