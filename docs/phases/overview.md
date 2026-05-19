# Development Phase Overview

## Guiding Principles

- Each phase produces a **fully deployable, functional application**
- The Cloudflare Pages deployment must succeed at the end of each phase
- No shortcuts or patches — refactor existing code if needed for new features
- Future phases are considered when designing current phase architecture
- The application degrades gracefully when external services are unavailable
- All criteria (active and inactive) are represented in code from the start
- Observability comes first: diagnostic tooling is built before criteria logic

## Testing Strategy

Automated tests are deliberately excluded from the initial development phases. The specification logic is complex, the UI is evolving rapidly, and early tests would be expensive to maintain through the inevitable refactors. Tests will be introduced in a dedicated stabilisation phase once the application has been validated by end users and the implementation is considered stable.

## Phase Summary

| Phase | Name | Key Deliverables | Status |
|-------|------|-----------------|--------|
| 1 | Project Foundation | Repo, CI/CD, base architecture, routing, shell, i18n wiring | Planned |
| 2 | Variant Input & Gene Selection | HGVS entry, gene selector, spec registry, version handling | Planned |
| 3 | Criteria Shell & Observability | All criteria as stubs, full criteria UI, info buttons, diagnostic export/import, log viewer | Planned |
| 4 | Criteria Logic – Static Data | Real criterion logic using Table 4, Table 9, BayesDel JSON | Planned |
| 5 | External Data Integration | gnomAD, VEP, SpliceAI, ClinVar APIs with persistent cache | Planned |
| 6 | Classification & Reporting | Combination rules display, final class UI, PDF export | Planned |
| 7 | Polish & Stabilisation | Full i18n, accessibility, performance, tests | Planned |

## Architectural Decisions Applicable to All Phases

- **Framework**: React 18 + TypeScript + Vite
- **State**: Zustand with slice pattern
- **Events**: mitt
- **Styling**: Tailwind CSS
- **Routing**: React Router v6 with HashRouter
- **i18n**: i18next + react-i18next
- **Deployment**: Cloudflare Pages (GitHub integration, preview per branch)
- **No backend**: all logic runs client-side
- **Pattern**: Strategy per criterion per gene per spec version
- **Discovery**: automatic registry — new criteria appear in UI without UI code changes