# External APIs and Integrations

## Selection Criteria

1. Free and open — no registration required
2. CORS-compliant — supports browser-based requests from any origin
3. Stable and widely used in the bioinformatics community
4. Reasonable rate limits for individual use

## APIs Used

### gnomAD (Population Frequency)
- **Criteria served**: PM2_Supporting, BA1, BS1, BS1_Supporting
- **Endpoint**: `https://gnomad.broadinstitute.org/api` (GraphQL)
- **CORS**: ✅ Supported
- **Auth**: None required
- **Data retrieved**: Filter allele frequency per population, read depth, QC filter status
- **Fallback**: Manual entry form (exome AF, genome AF, read depth)

### Ensembl VEP (Variant Effect Predictor)
- **Criteria served**: Variant consequence classification used by PVS1, BP1_Strong, PP3, BP4
- **Endpoint**: `https://rest.ensembl.org/vep/human/hgvs/`
- **CORS**: ✅ Supported
- **Auth**: None required (rate limit: 15 requests/second)
- **Data retrieved**: Consequence terms, affected exon, protein position, domain annotations
- **Fallback**: Manual entry of variant type and affected exon number

### SpliceAI Precomputed Lookup
- **Criteria served**: PP3 (splicing component), BP4 (splicing component)
- **Endpoint**: `https://spliceailookup-api.broadinstitute.org/`
- **CORS**: ✅ Supported
- **Auth**: None required
- **Coverage**: SNVs only; indels require manual entry
- **Data retrieved**: Maximum delta score across the four splice site categories
- **Fallback**: Manual entry of the max delta score

### ClinVar
- **Purpose**: Informational context only — not used in ENIGMA classification logic
- **Endpoint**: NCBI E-utilities
- **CORS**: ✅ Supported
- **Auth**: None required
- **Data retrieved**: Existing ClinVar classifications, number of submitters, review status
- **Displayed as**: Reference information alongside the ENIGMA result; clearly labelled

### PubMed
- **Purpose**: Fetch publication details for references cited in criterion info panels
- **Endpoint**: NCBI E-utilities
- **CORS**: ✅ Supported
- **Auth**: None required

## Static Data (Bundled)

These datasets have no suitable public API. They are pre-processed from the published
specification documents and bundled with the application, versioned alongside the specification.

### BayesDel Scores
- **Criteria served**: PP3 (missense component), BP4 (missense component)
- **Source**: Published precomputed BayesDel noAF scores for BRCA1/BRCA2 coding variants
- **Path**: `src/data/{gene}/v{version}/bayesdel-scores.json`
- **Fallback**: Manual entry of the BayesDel noAF score
- **Note**: No public API with CORS support exists for BayesDel. A Cloudflare Worker proxy
  could be used if a suitable server-side endpoint becomes available in future.

### PVS1 / PM5_PTC Lookup Table (Table 4)
- **Criteria served**: PVS1, PM5_PTC
- **Source**: ENIGMA specification Table 4 (xlsx converted to JSON)
- **Path**: `src/data/{gene}/v{version}/table4-pvs1-codes.json`
- **Content**: PVS1 and PM5_PTC code strengths per gene, exon, and variant type

### Functional Assay Results (Table 9)
- **Criteria served**: PS3, BS3
- **Source**: ENIGMA specification Table 9 (xlsx converted to JSON)
- **Path**: `src/data/{gene}/v{version}/table9-functional-assays.json`
- **Content**: Published functional assay results with their applicable code and rationale

## Criteria With No Guaranteed Automated Source

The following criteria attempt to retrieve data from LOVD. If the variant is not found,
or if LOVD is unavailable, the criterion falls back to manual entry of clinical data.

| Criterion | Automated source attempted | Fallback |
|-----------|--------------------------|---------|
| PP1 | LOVD co-segregation data | Clinical records; COOL calculator |
| BS4 | LOVD co-segregation data | Clinical records; COOL calculator |
| PP4 | LOVD / ENIGMA published LR data | Clinical records |
| BP5 | LOVD / ENIGMA published LR data | Clinical records |
| PM3 | LOVD co-occurrence data | Clinical records |
| BS2 | LOVD co-occurrence data | Clinical records |

The distinction between "automated source unavailable" and "automated source has no data"
is preserved in the criterion state and communicated clearly to the user.

## HGVS Notation Handling

The application accepts variants in two HGVS notations:
- **Coding DNA** (`c.`): `NM_007294.4:c.181T>G` — preferred; used by the specification and all APIs
- **Genomic** (`g.`): `NC_000017.11:g.43094692T>G` — accepted; converted automatically

When genomic notation is entered, the application converts it to coding DNA notation
using the reference transcript for the selected gene. This conversion happens before any
API calls are made. All APIs, cache keys, and log entries use the canonical coding DNA notation.

## Cloudflare Worker

A Cloudflare Worker is not currently used. The application makes all API calls directly
from the browser. Workers are available on the Cloudflare account for future use if:
- A useful API without CORS support is identified (Worker acts as proxy)
- Usage monitoring or rate limiting becomes necessary
- Server-side caching for shared results becomes worthwhile

## API Client Architecture

All API clients are implemented in `src/lib/api/` as typed async functions.
Each client follows this pattern:

- Check the localStorage cache before making any network request
- Log the request and whether it was served from cache
- On success: write to cache, log the response, return the data
- On failure: log the error, return an error result (never throw)
- Return a typed discriminated union: success, error, or unavailable

React hooks in `src/hooks/` wrap each client for use in components,
exposing loading, success, error, and unavailable states.

### LOVD (Leiden Open Variation Database)
- **Criteria served**: PP1, BS4, PP4, BP5, PM3, BS2 — when variant data is published
- **Endpoint**: LOVD v3 REST API — `https://databases.lovd.nl/shared/variants/{gene}`
- **CORS**: To be confirmed during Phase 5 implementation
- **Auth**: None required for public data
- **Data retrieved**: Co-occurrence data, segregation observations, functional classifications
  published by submitting laboratories
- **Behaviour when variant not found**: criterion moves to Not Found in Sources state;
  manual entry form is shown
- **Note**: LOVD coverage is not exhaustive. Many variants, particularly novel VUS,
  will not be found. This is the expected and normal case, not an error.