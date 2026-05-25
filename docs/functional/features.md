# Application Features

## Core Workflow

### Variant Entry

- Single text field accepting variants in either of the two standard HGVS notations:
  - **Coding DNA notation** (`c.`): e.g. `NM_007294.4:c.181T>G` or `c.181T>G`
  - **Genomic notation** (`g.`): e.g. `NC_000017.11:g.43094692T>G`
- The application detects the notation automatically and converts internally to coding DNA
  notation, which is the reference used by the ENIGMA specification and all integrated APIs
- Gene selector dropdown; drives which VCEP specification is applied
- Specification version displayed alongside gene selection (e.g. "ENIGMA v1.2")
- Optional: query parameter `?specVersion=x.y` to override the active specification version
  (intended for development and testing; end users should not need this)
- Analysis triggered by a single button; disabled until both a valid variant and a gene are selected
- Results appear progressively below the form as each criterion is evaluated

### Progressive Criteria Evaluation

Each evidence criterion is evaluated as an independent step. Results appear as soon as each
step completes. The overall analysis does not block on any single step.

Each criterion card displays:
- **Identifier and name**: e.g. "PM2_Supporting – Absent from population databases"
- **Status badge**: reflects the current state of this criterion (see Criterion States below)
- **Weight badge** (only when status is Applied): e.g. "Supporting", "Moderate", "Strong"
- **One-line summary**: brief plain-language explanation of the result or situation
- **▼ Details panel** (expandable): full reasoning, all input values, data sources, timestamps
- **Retry button**: shown only when retry is meaningful (see Criterion States)
- **ℹ Info button**: opens an explanatory panel describing the criterion and its rationale

### Criterion States

| State | Meaning | Retry | Manual entry form |
|-------|---------|-------|------------------|
| Applied | Criterion met; contributes to classification | No | No |
| Not Applied | Evaluated; conditions not met | No | No |
| Not Applicable | Disabled for this gene/version per the specification | No | No |
| Awaiting Data | External source not responding; retry is available | Yes | Yes — the value the API would return |
| Not Found in Sources | External source was reached but has no data for this variant | No | Yes — clinical data |
| Manual Entry Required | No automated source exists for this data type | No | Yes — clinical data |
| Error | Unexpected failure in evaluation logic | Yes | No |
| Not Implemented | Development placeholder | No | No |

The three states without data (Awaiting Data, Not Found in Sources, Manual Entry Required)
are treated identically for the purposes of classification and scenario simulation.
If the user provides data via the manual entry form, the criterion is evaluated normally.

### Classification Result

The classification result is displayed and updated progressively throughout the analysis.

**Completeness indicator**: the result is always shown, with a clear visual indicator of
whether it is complete or incomplete:

- **Complete**: all active criteria for this gene and specification version have a definitive
  result (Applied or Not Applied). The result can be considered final.
- **Incomplete**: one or more active criteria are in a without-data state. The result is based
  on available evidence only and may change if further data is obtained.

The final ACMG/AMP class (1–5) is shown with its full label and the combination rule applied.
The points-based score (Tavtigian 2020) is shown alongside the rule-based result.
Conflicting evidence is flagged with a warning if both pathogenic and benign criteria are present.

**PDF export** is available at all times, for both complete and incomplete classifications.
Incomplete reports are clearly marked as such within the exported document.

## Scenario Simulation

When one or more criteria are in a without-data state, a scenario simulation section is shown
below the classification result. This section is always visible when applicable, so users do
not need to seek it out.

The simulation evaluates all possible outcomes for each without-data criterion (not applicable,
or applied at each possible weight) and combines them with the current partial result to determine
whether any combination would produce a different final classification.

### If no combination would change the result

A reassuring message is shown:

> "All possible outcomes have been evaluated for criteria X, Y, and Z, for which data is not
> currently available. In no scenario would the classification change from [current class].
> This result can be considered definitive."

### If some combinations would change the result

The scenarios that would produce a different classification are shown, grouped by alternative
outcome:

> "The classification could change in the following scenarios:"
>
> → **Would become Pathogenic** if: PP1 applies at Very Strong weight (LR ≥ 350)
>
> → **Would become VUS** if: BS4 applies at Strong weight, or BP5 applies at Strong or
> Very Strong weight
>
> "In all other scenarios, the classification remains [current class]."

Scenarios that would not change the result are not listed.

## Manual Data Entry

### When an external source is unavailable (Awaiting Data)

The criterion shows a retry button and a manual entry form. The form requests the specific
value that the external API would normally return. The user can obtain this value from the
original data source (e.g. gnomAD website) and enter it directly.

### When a source was consulted but has no data (Not Found in Sources)

The criterion shows a manual entry form for clinical data, with a note indicating that the
external source (e.g. LOVD) was consulted and does not have data for this variant.

### When no automated source exists (Manual Entry Required)

The criterion shows a manual entry form for clinical data, with an explanation of why there
is no automated source and where the required data can be obtained. Links to relevant tools
are provided where applicable.

| Criterion | Required data | Source / tool |
|-----------|--------------|---------------|
| PP1 | Co-segregation likelihood ratio | COOL calculator (bjfenglab.org) or clinical records |
| BS4 | Co-segregation likelihood ratio (against pathogenicity) | COOL calculator or clinical records |
| PP4 | Combined multifactorial likelihood ratio | ENIGMA published datasets; clinical data |
| BP5 | Combined multifactorial likelihood ratio (against) | ENIGMA published datasets; clinical data |
| PM3 | Points from FA-affected probands with co-occurring variants | Clinical records |
| BS2 | Points from cancer-unaffected probands with co-occurring variants | Clinical records |

For each of these criteria, the application also indicates that integration with an automated
data source will be added if a suitable public API becomes available.

## Information Buttons (ℹ)

Every criterion card has an ℹ button that opens a panel explaining:
- What this criterion measures, in plain language
- Why it is active or inactive for this gene/version
- The biological rationale for this type of evidence
- The specification section that defines this criterion
- Where to find the required data, for manual-entry criteria

## Diagnostics and Support

### Session Logging

All events during an analysis session are captured in a structured log:
- Variant input and how it was parsed and normalised
- Specification version and gene resolved
- Each external source consulted: URL, response or error, cache hit/miss
- Each criterion: evaluation start, all inputs used, decision path, final state
- Classification computed: criteria contributing, rule applied, class
- Scenario simulation: criteria evaluated, combinations tested, outcomes found
- Any unexpected errors

### Diagnostic Export

A "Download Diagnostic Report" button is visible at all times.

The export is a single JSON file containing everything needed to reproduce the session:
the variant, gene, spec version, all annotation data, all criterion results with full detail,
the classification, the scenario simulation results, and the complete session log.

This file contains no patient-identifiable information and is the primary support mechanism
for reporting unexpected behaviour to the developer.

### Diagnostic Viewer

A dedicated page (`#/diagnostics`) allows the developer to load a diagnostic file and see
exactly what the user saw, with the complete structured log alongside. It can be opened in
a separate browser tab from the main application.

## Internationalisation

- Full UI available in English and Spanish; additional languages can be added
- Language selector in the application header; preference persists across sessions
- All content is translated: criterion names, descriptions, info panels, status messages,
  scenario simulation text
- PDF reports are generated in the active language at the time of export
- Original specification documents remain in English as published

## Caching

- External API results are cached in browser `localStorage` with no expiry
- Cache key includes: API name + gene + specification version + variant canonical identifier
- Cached results show a timestamp in the criterion detail view
- Criteria in Awaiting Data state show a retry button that bypasses the cache
- A global cache-clearing option is available in application settings

## Multi-Gene and Multi-Version Support

- Gene selector shows all genes with an implemented specification
- Adding a new gene requires no changes to the UI layer
- Specification version is shown for the selected gene
- Developer override via `?specVersion=x.y` URL parameter
- All data, cache, and logs are version-aware