# External APIs and Integrations

## Selection Criteria

1. Free and open — no registration required
2. CORS-compliant — supports browser-based requests
3. Stable and widely used in the bioinformatics community
4. Reasonable rate limits for individual use

## APIs Used

### gnomAD (Population Frequency)
- **Criteria**: PM2_Supporting, BA1, BS1, BS1_Supporting
- **Endpoint**: `https://gnomad.broadinstitute.org/api` (GraphQL)
- **CORS**: ✅
- **Auth**: None
- **Fallback**: Manual frequency entry

### Ensembl VEP (Variant Effect Predictor)
- **Criteria**: Variant consequence, transcript location, protein domain
- **Endpoint**: `https://rest.ensembl.org/vep/human/hgvs/{variant}`
- **CORS**: ✅
- **Auth**: None (15 req/s rate limit)
- **Fallback**: Manual variant type and position entry

### ClinVar (Reference Classifications)
- **Purpose**: Informational display only (not used in classification logic)
- **Endpoint**: NCBI E-utilities `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/`
- **CORS**: ✅
- **Auth**: None (API key optional for higher rate limits; not required)

### SpliceAI Precomputed Lookup
- **Criteria**: PP3, BP4 (splicing component)
- **Endpoint**: `https://spliceailookup-api.broadinstitute.org/`
- **CORS**: ✅
- **Coverage**: SNVs only
- **Fallback**: Manual score entry

### PubMed
- **Purpose**: Fetch publication details for PMIDs referenced in criteria justifications
- **Endpoint**: NCBI E-utilities
- **CORS**: ✅
- **Auth**: None

## Static Data (Bundled — No API)

### BayesDel Scores
- No CORS-compliant public API available
- Precomputed scores for BRCA1/BRCA2 bundled as static JSON
- Path: `src/data/{gene}/v{version}/bayesdel-scores.json`
- **Criteria**: PP3, BP4 (missense component)
- **Fallback**: Manual score entry

### PVS1 Lookup Table (Table 4)
- Source: ENIGMA specification Table 4 xlsx, pre-converted to JSON
- Path: `src/data/{gene}/v{version}/table4-pvs1-codes.json`
- **Criteria**: PVS1, PM5_PTC

### Functional Assay Table (Table 9)
- Source: ENIGMA specification Table 9 xlsx, pre-converted to JSON
- Path: `src/data/{gene}/v{version}/table9-functional-assays.json`
- **Criteria**: PS3, BS3

## API Client Architecture

All API calls live in `src/lib/api/`. Each module:
- Exports a typed async function returning a discriminated union
- Checks session cache before making a network request
- Logs the request, response (or error) via the session logger
- Returns one of: `{ status: 'success', data }` | `{ status: 'error', error }` | `{ status: 'unavailable' }`

A React hook wraps each client for use in components:
- `useGnomadQuery(variant, gene, specVersion)`
- `useVepAnnotation(variant)`
- `useSpliceAILookup(variant)`
- etc.

## Rejected APIs

| API | Reason |
|-----|--------|
| Franklin (Genoox) | Requires registration |
| Alamut Visual | Commercial licence required |
| UMD Predictor | No CORS support, no public API |
| LOVD | No stable programmatic API for variant-level queries |