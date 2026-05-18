# Phase 4 – External Data Integration

## Goals

Connect real external APIs so that criteria that depend on population frequency, variant annotation, and splicing scores are fully automated.

## Deliverables

### API Clients (`src/lib/api/`)
- gnomAD GraphQL client
- Ensembl VEP REST client
- SpliceAI lookup client
- ClinVar E-utilities client
- PubMed E-utilities client

### Caching Layer
- `src/lib/cache/` implementing localStorage cache with the key format defined in the caching strategy
- Cache hit/miss logged per request
- Cache management UI in settings (view, clear entries)

### Criteria Updated to Use APIs
- PM2_Supporting, BA1, BS1, BS1_Supporting → gnomAD
- PP3, BP4 (splicing component) → SpliceAI
- PP3, BP4 (missense component) → BayesDel (static, already done)
- PVS1 (variant type/consequence) → VEP
- ClinVar data shown in UI (informational)

### Annotation Section UI
- Summary of all retrieved external data
- Per-source status (loaded from cache / fetched / unavailable)
- Timestamp for cached data, with "refresh" option

## Acceptance Criteria

- [ ] gnomAD frequency retrieved and applied to relevant criteria
- [ ] VEP consequence used to determine variant type
- [ ] SpliceAI score retrieved and applied
- [ ] ClinVar data displayed (informational)
- [ ] All API calls cached in localStorage
- [ ] Cache hit shown in UI with timestamp
- [ ] Retry works per criterion and per API call
- [ ] Build and deploy succeed