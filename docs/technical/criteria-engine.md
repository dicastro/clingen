# Criteria Engine Design

## Overview

The criteria engine is the core of the application. It is responsible for:
1. Determining which criteria are applicable for a given gene and specification version
2. Evaluating each criterion against variant annotation data
3. Streaming results to the UI as they become available
4. Supporting individual criterion retry

## Adding a New Gene

To add support for a new gene (e.g. PALB2):

1. Create `src/spec/genes/palb2/v1.0/` directory
2. Create `index.ts` that exports a `SpecImplementation` and registers it with the registry
3. Implement each active criterion in `criteria/`
4. Implement each inactive criterion in `inactive/` (as documented stubs)
5. Add static data under `src/data/palb2/v1.0/`
6. Add gene metadata to `src/config.ts`
7. Add translations under `src/i18n/locales/*/criteria.json`

No changes to routing, state management, or the UI orchestration layer are needed.

## Adding a New Specification Version

To add a new version of an existing specification (e.g. BRCA1 v1.3):

1. Create `src/spec/genes/brca1/v1.3/` with the updated criteria implementations
2. Copy and modify only the criteria that changed from v1.2
3. Add updated static data under `src/data/brca1/v1.3/`
4. Update `ACTIVE_SPEC_VERSIONS` in `src/config.ts` when ready to make it default
5. The old version (v1.2) remains available via `?specVersion=1.2`

## Criterion Implementation Pattern

Each criterion file exports a class implementing `CriterionStrategy`.

### Active criterion example structure (abbreviated):

```typescript
// src/spec/genes/brca1/v1.2/criteria/PM2Supporting.ts

export class PM2SupportingStrategy implements CriterionStrategy {
  readonly id = 'PM2_Supporting';
  readonly specVersion = '1.2';
  readonly gene = 'BRCA1';
  readonly active = true;

  async evaluate(ctx: EvaluationContext): Promise<CriterionResult> {
    ctx.logger.info(this.id, 'Evaluating PM2_Supporting');

    const gnomad = ctx.annotation.gnomad;
    if (!gnomad) {
      return { status: 'data_unavailable', criterion: this.id };
    }

    // Specification rule: absent from gnomAD exome AND genome
    // Do not apply for indels
    // Do not apply if read depth < 25
    // Single observation is not informative
    const result = applyPM2SupportingRules(gnomad, ctx.variant);

    ctx.logger.info(this.id, 'Result', result);
    return result;
  }

  getDisplayInfo(locale: string): CriterionDisplayInfo {
    return i18n.t(`criteria.PM2_Supporting`, { lng: locale });
  }
}
```

### Inactive criterion example structure:

```typescript
// src/spec/genes/brca1/v1.2/inactive/PM1.ts

export class PM1InactiveStrategy implements CriterionStrategy {
  readonly id = 'PM1';
  readonly specVersion = '1.2';
  readonly gene = 'BRCA1';
  readonly active = false;
  readonly inactiveReason = 'criteria.PM1.inactive_reason'; // i18n key

  async evaluate(_ctx: EvaluationContext): Promise<CriterionResult> {
    return { status: 'not_applicable', criterion: this.id, active: false };
  }

  getDisplayInfo(locale: string): CriterionDisplayInfo {
    return i18n.t(`criteria.PM1`, { lng: locale });
  }
}
```

## Evaluation Orchestration

`src/features/criteria/CriteriaOrchestrator.ts` is responsible for:
- Loading all strategies for the selected gene + spec version from the registry
- Running active criteria (in parallel where no dependency exists)
- Emitting `criterion:result` events as each completes
- Handling errors per criterion without failing the whole analysis
- Supporting single-criterion retry without full re-evaluation

## Criterion Dependencies

Some criteria depend on the result of others (e.g. BP7 requires BP4 to be met first). Dependencies are declared explicitly in each strategy:

```typescript
readonly dependsOn?: string[];  // criterion IDs that must complete first
```

The orchestrator respects these dependencies when scheduling evaluation.

## Result Types

```typescript
type CriterionStatus =
  | 'applied'          // Criterion met; contributes to classification
  | 'not_applied'      // Criterion evaluated; does not apply
  | 'not_applicable'   // Criterion inactive for this gene/version
  | 'data_unavailable' // Required external data could not be retrieved
  | 'error'            // Unexpected error during evaluation
  | 'not_implemented'; // Criterion stub, not yet coded (development only)
```