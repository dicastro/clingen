# State Management Design

## Library: Zustand with Slice Pattern

Each domain area is a separate slice, combined into a single store. This keeps related state together, avoids a monolithic store, and makes it easy to locate state logic when a bug is reported in a specific criterion.

## Slices

### `variantSlice`
```typescript
{
  rawInput: string;               // As typed by user
  gene: string | null;            // Selected gene
  specVersion: string | null;     // Resolved spec version (config or URL param)
  parsed: ParsedVariant | null;   // Validated HGVS result
  parseError: string | null;
}
```

### `annotationSlice`
```typescript
{
  status: 'idle' | 'loading' | 'complete' | 'partial';
  gnomad: GnomadResult | null;
  clinvar: ClinvarResult | null;
  vep: VepResult | null;
  spliceai: SpliceAIResult | null;
  errors: Record<string, string>;  // keyed by API name
}
```

### `criteriaSlice`
```typescript
{
  results: Record<string, CriterionResult>;  // keyed by criterion ID
  status: 'idle' | 'running' | 'complete';
}
```

### `classificationSlice`
```typescript
{
  finalClass: 1 | 2 | 3 | 4 | 5 | null;
  label: string | null;
  appliedCriteria: AppliedCriterion[];
  combinationRuleUsed: 'acmg_amp' | 'points_based' | 'conflicting';
  pointsScore: number | null;
  conflictingEvidence: boolean;
  computedAt: string | null;       // ISO timestamp
}
```

### `sessionLogSlice`
```typescript
{
  entries: LogEntry[];
}

interface LogEntry {
  timestamp: string;
  level: 'debug' | 'info' | 'warn' | 'error';
  criterionId?: string;
  message: string;
  data?: unknown;
}
```

### `uiSlice`
```typescript
{
  activeStep: string | null;
  expandedCriterion: string | null;
  language: string;
  isExporting: boolean;
}
```

## Store Composition

```typescript
// src/store/index.ts
export const useStore = create<RootState>()((...args) => ({
  ...createVariantSlice(...args),
  ...createAnnotationSlice(...args),
  ...createCriteriaSlice(...args),
  ...createClassificationSlice(...args),
  ...createSessionLogSlice(...args),
  ...createUiSlice(...args),
}));
```

## Accessing State in Components

```typescript
// Prefer fine-grained selectors to avoid unnecessary re-renders
const gene = useStore(state => state.gene);
const pm2Result = useStore(state => state.results['PM2_Supporting']);
```