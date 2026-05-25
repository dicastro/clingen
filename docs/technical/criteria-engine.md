# Criteria Engine Design

## Overview

The criteria engine evaluates all evidence criteria for a given variant, gene, and specification
version. It is built on the Strategy pattern: each criterion is an independent, self-contained
class encapsulating its own evaluation logic, its data requirements, and the definition of
its manual entry form.

## Criterion States

A criterion evaluation always produces a result; it never throws. The possible states are:

| State | Meaning | Contributes to classification |
|-------|---------|------------------------------|
| `applied` | Criterion met; evidence at specified weight | Yes |
| `not_applied` | Evaluated; conditions not met | No |
| `not_applicable` | Disabled per specification ("Do not use") | No |
| `data_unavailable` | External source not responding; retry possible | No — enters simulation |
| `data_not_found` | External source reached; no data for this variant | No — enters simulation |
| `manual_entry_required` | No automated source exists for this data type | No — enters simulation |
| `error` | Unexpected exception in evaluation logic | No — retryable |
| `not_implemented` | Development placeholder | No |

The three without-data states (`data_unavailable`, `data_not_found`, `manual_entry_required`)
are functionally equivalent for classification and scenario simulation purposes.
They differ only in the UI treatment: whether a retry button is shown, and what the
manual entry form requests.

## CriterionStrategy Interface

Every criterion implements a common interface with the following responsibilities:

- **Identity**: criterion ID, gene, spec version, whether active, inactive reason if not active
- **evaluate()**: runs the criterion logic given the full evaluation context; always returns
  a result, never throws
- **getDisplayInfo()**: returns translated text for all UI display purposes
- **getManualInputSchema()**: returns the definition of the manual entry form for this criterion,
  or null if this criterion never requires manual entry

This interface is stable across all genes and specification versions.

## Manual Input Schema

Each criterion that can accept manual input defines a schema describing its form fields.
The UI renders this schema generically — criterion card components have no criterion-specific
display logic; they only know how to render a schema.

Each field in the schema specifies its input type, label and help text as i18n keys,
validation constraints, and placeholder text.

## EvaluationContext

The full set of data available to a criterion at evaluation time:

- The parsed and normalised variant
- All annotation data retrieved from external sources (gnomAD, VEP, SpliceAI, ClinVar, LOVD)
- Static data loaded for this gene and version (Table 4, Table 9, BayesDel)
- Any values the user has entered via manual entry forms, keyed by criterion ID
- The session logger
- The gene and specification version

## Inactive Criteria

Criteria disabled for a given gene/version still appear in the UI with state `not_applicable`
and the rationale from the specification. This ensures the UI always shows the complete
ACMG/AMP framework, making visible which criteria apply and which do not.

## Evaluation Orchestration

`CriteriaOrchestrator` coordinates the full evaluation:

1. Loads all registered strategies for the current gene and spec version
2. Evaluates inactive criteria immediately (synchronous; no data required)
3. Builds a dependency graph for active criteria based on their declared dependencies
4. Runs independent active criteria in parallel
5. Emits a result event for each completed criterion, allowing progressive UI updates
6. Handles errors per criterion without blocking others
7. Supports single-criterion retry: re-evaluates one strategy and updates only its result
8. When all criteria have a result, signals the classification engine and scenario simulator

## Criterion Dependencies

Some criteria must run after others — for example, BP7 applies only when BP4 is met.
Each criterion can declare which other criteria must complete before it is evaluated.
The orchestrator respects these dependencies when scheduling parallel evaluation.

## Scenario Simulation

`ScenarioSimulator` runs after the orchestrator completes its initial pass:

1. Identifies all criteria in a without-data state
2. For each such criterion, determines its possible outcomes according to the specification:
   not applicable, or applied at each weight the specification allows for that criterion
3. Generates all combinations of possible outcomes across all without-data criteria
4. For each combination, invokes the `ClassificationEngine` with the partial results
   plus the combination, and records the resulting class
5. Groups combinations by the classification they produce
6. Filters to retain only those that differ from the current partial classification
7. Returns the grouped results to the UI

The number of combinations is bounded by the number of without-data criteria and the number
of possible weights per criterion. For BRCA1/2 this is always computationally trivial.

The `ClassificationEngine` is designed to be called with any set of criterion results,
making it suitable for both normal classification and simulation without modification.

## Adding a New Gene

1. Create `src/spec/genes/{gene}/v{version}/` with an index file that registers the gene
2. Implement one file per criterion in `criteria/` (active) and `inactive/` (inactive)
3. Add static data files under `src/data/{gene}/v{version}/`
4. Add the gene to `src/config.ts`
5. Add translation keys for all criteria

No changes to routing, state management, the UI, the orchestrator, or the simulator are needed.

## Adding a New Specification Version

1. Create `src/spec/genes/{gene}/v{newVersion}/`
2. Implement only the criteria that changed; unchanged criteria can reuse the previous version
3. Add updated static data files
4. The previous version remains accessible via `?specVersion={previous}`
5. Update `ACTIVE_SPEC_VERSIONS` in `src/config.ts` when ready to make the new version default

## Static Data Loading

Table 4, Table 9, and BayesDel scores are loaded lazily — only when first needed — to avoid
impacting initial load time. Once loaded for a given gene and version, they are kept in memory
for the duration of the session. Each dataset is versioned and loaded from a path that includes
the gene and version, ensuring that switching specification versions loads the correct data.