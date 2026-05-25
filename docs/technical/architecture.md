# Architecture Overview

## Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Language | TypeScript 5.x | Type safety, better tooling |
| UI Framework | React 18 | Ecosystem, hooks, concurrent features |
| Build Tool | Vite 5.x | Fast HMR, optimised builds, native ESM |
| State Management | Zustand (slice pattern) | Lightweight, no boilerplate, composable |
| Event Bus | mitt | Typed, minimal, decouples sibling features |
| Routing | React Router v6 | Standard; HashRouter for static hosting |
| Styling | Tailwind CSS | Utility-first, no runtime CSS overhead |
| Charts | Apache ECharts | If needed for score/odds visualisation |
| Testing | Vitest + React Testing Library | Vite-native, Jest-compatible API |
| i18n | i18next + react-i18next | Mature, well-maintained, lazy-loads locales |
| PDF Export | react-pdf / @react-pdf/renderer | Client-side PDF generation |
| Deployment | Cloudflare Pages | CDN, preview deployments per branch, Workers-ready |

## Project Structure

```
src/
├── assets/
│   └── spec-docs/           # Original specification PDFs (downloadable)
├── components/
│   ├── ui/                  # Generic primitives: Button, Badge, Card, InfoButton…
│   └── layout/              # Header, Page, Sidebar, LanguageSelector…
├── data/                    # Static JSON assets (versioned by spec)
│   ├── brca1/
│   │   └── v1.2/
│   │       ├── table4-pvs1-codes.json
│   │       ├── table9-functional-assays.json
│   │       └── bayesdel-scores.json
│   └── brca2/
│       └── v1.2/
│           ├── table4-pvs1-codes.json
│           ├── table9-functional-assays.json
│           └── bayesdel-scores.json
├── features/
│   ├── variant-input/       # Variant entry form, HGVS parsing, gene selection
│   ├── annotation/          # External data fetching (gnomAD, ClinVar, VEP…)
│   ├── criteria/            # Criteria engine: strategies, orchestration, results
│   ├── classification/      # Combination rules engine, final class computation
│   ├── report/              # Report rendering and PDF/JSON export
│   └── diagnostics/         # Diagnostic file load/render, log viewer
├── hooks/                   # Shared custom React hooks
├── lib/
│   ├── api/                 # Typed API client wrappers (one file per API)
│   ├── cache/               # localStorage cache utilities
│   ├── logger/              # Structured session logger
│   └── hgvs/                # HGVS parsing and validation utilities
├── pages/                   # Route-level components
│   ├── HomePage.tsx
│   ├── ClassifyPage.tsx
│   ├── DiagnosticsPage.tsx
│   └── AboutPage.tsx
├── spec/                    # VCEP specification implementations
│   ├── registry.ts          # Discovers and registers all implemented specs
│   ├── types.ts             # Shared interfaces: Gene, SpecVersion, CriterionStrategy…
│   ├── base/                # Abstract base classes and shared utilities
│   └── genes/
│       ├── brca1/
│       │   └── v1.2/
│       │       ├── index.ts           # Spec entry point; registers criteria
│       │       ├── criteria/          # One file per criterion
│       │       │   ├── PVS1.ts
│       │       │   ├── PS1.ts
│       │       │   ├── PS3.ts
│       │       │   ├── PM2Supporting.ts
│       │       │   ├── PM3.ts
│       │       │   ├── PM5PTC.ts
│       │       │   ├── PP1.ts
│       │       │   ├── PP3.ts
│       │       │   ├── PP4.ts
│       │       │   ├── BA1.ts
│       │       │   ├── BS1.ts
│       │       │   ├── BS2.ts
│       │       │   ├── BS3.ts
│       │       │   ├── BS4.ts
│       │       │   ├── BP1Strong.ts
│       │       │   ├── BP4.ts
│       │       │   ├── BP5.ts
│       │       │   ├── BP7.ts
│       │       │   └── BP7StrongRNA.ts
│       │       └── inactive/          # Inactive criteria (documented, not executed)
│       │           ├── PS2.ts         # "Do not use" — with rationale
│       │           ├── PM1.ts
│       │           ├── PM4.ts
│       │           ├── PM5.ts
│       │           ├── PM6.ts
│       │           ├── PP2.ts
│       │           ├── PP5.ts
│       │           ├── BP2.ts
│       │           ├── BP3.ts
│       │           └── BP6.ts
│       └── brca2/
│           └── v1.2/                  # Same structure as brca1/v1.2
├── store/
│   ├── index.ts
│   ├── variantSlice.ts
│   ├── annotationSlice.ts
│   ├── criteriaSlice.ts
│   ├── classificationSlice.ts
│   ├── sessionLogSlice.ts
│   └── uiSlice.ts
├── types/                   # Shared TypeScript interfaces and enums
│   ├── variant.ts
│   ├── annotation.ts
│   ├── criteria.ts
│   ├── classification.ts
│   └── spec.ts
├── i18n/
│   ├── index.ts
│   └── locales/
│       ├── en/
│       │   ├── common.json
│       │   ├── criteria.json
│       │   └── spec.json
│       └── es/
│           ├── common.json
│           ├── criteria.json
│           └── spec.json
└── main.tsx
```

## The Strategy Pattern for Specifications

The central design decision of this application is treating each gene's specification as a collection of Strategy implementations.

### Registry

`src/spec/registry.ts` maintains a map of all available specifications:

```
{ gene: 'BRCA1', version: '1.2' } → SpecImplementation
```

The registry is populated automatically by importing all `index.ts` files under `src/spec/genes/`. A new gene is supported simply by creating its directory structure and registering it.

### CriterionStrategy Interface

Every criterion — active or inactive — implements `CriterionStrategy`:

```typescript
interface CriterionStrategy {
  readonly id: string;               // e.g. "PVS1", "PM2_Supporting"
  readonly specVersion: string;
  readonly gene: string;
  readonly active: boolean;          // false = "Do not use"
  readonly inactiveReason?: string;  // Shown in UI when active === false

  evaluate(context: EvaluationContext): Promise<CriterionResult>;
  getDisplayInfo(locale: string): CriterionDisplayInfo;
}
```

### EvaluationContext

All data available to a criterion at evaluation time:

```typescript
interface EvaluationContext {
  variant: ParsedVariant;
  annotation: AnnotationData;      // gnomAD, VEP, ClinVar, SpliceAI…
  staticData: GeneStaticData;      // Table 4, Table 9, BayesDel…
  logger: SessionLogger;
  specVersion: string;
}
```

### Dynamic Discovery

The UI renders one card per registered criterion (active + inactive). As new criteria are implemented, they appear automatically without UI changes. During development, partially implemented criteria return `{ status: 'not_implemented' }` and are shown with appropriate styling.

## State Management (Zustand Slices)

```
variantSlice      → parsed variant, gene, spec version
annotationSlice   → all external data fetched for current variant
criteriaSlice     → map of criterionId → CriterionResult
classificationSlice → final class, combination rules applied
sessionLogSlice   → all log entries for current session
uiSlice           → loading states, active step, error states
```

## Event Bus (mitt)

Key events:
- `variant:submitted` → triggers annotation fetch
- `annotation:complete` → triggers criteria evaluation
- `criterion:result` → updates criteriaSlice, triggers classification recompute
- `criterion:retry-requested` → re-evaluates single criterion
- `session:export-requested` → triggers diagnostic file generation

## Routing

`HashRouter` is used (required for Cloudflare Pages / static hosting).

| Route | Component | Purpose |
|-------|-----------|---------|
| `#/` | HomePage | Landing, entry point |
| `#/classify` | ClassifyPage | Main workflow |
| `#/diagnostics` | DiagnosticsPage | Load and inspect diagnostic file |
| `#/about` | AboutPage | About, disclaimer, spec docs download |

## Data Flow

```
User enters variant + gene
        ↓
HGVS parsing and normalisation
  (detects c. or g. notation; converts g. to c. if needed; validates format)
        ↓
variantSlice updated with parsed and normalised variant
        ↓
Annotation fetch — parallel API calls, results cached in localStorage
        ↓
Criteria evaluation — parallel where no dependencies; Strategy per criterion
        ↓  [results stream in as each criterion completes]
criteriaSlice updated per result → partial classification recomputed
        ↓
All criteria complete → final classification
        ↓
Report view (display + export options)
```

## Specification Version Handling

- Default version read from `src/config.ts` (`ACTIVE_SPEC_VERSIONS` map per gene)
- Override via `?specVersion=x.y` query parameter
- All cache keys, static data paths, and log entries include the spec version
- The registry validates that the requested version is implemented