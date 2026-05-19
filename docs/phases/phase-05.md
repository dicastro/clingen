# Phase 5 – External Data Integration

## Goals

Connect external APIs so that population frequency, variant annotation, and splicing criteria are fully automated. Implement the persistent cache.

## Deliverables

### API Clients (`src/lib/api/`)
- gnomAD GraphQL client
- Ensembl VEP REST client
- SpliceAI precomputed lookup client
- ClinVar E-utilities client
- PubMed E-utilities client

### Persistent Cache (`src/lib/cache/`)
- `localStorage`-backed cache with key format: `{api}:{gene}:{specVersion}:{variantId}`
- Schema version field for invalidation
- Cache hit/miss logged via `SessionLogger`
- Per-entry refresh via "Retry" button
- Global clear in a settings/cache management UI

### Criteria Updated

| Criterion | API |
|-----------|-----|
| PM2_Supporting, BA1, BS1, BS1_Supporting | gnomAD |
| PP3, BP4 (splicing component) | SpliceAI |
| PVS1 (consequence/variant type) | Ensembl VEP |

### Annotation Summary Panel
- Shows status of each external data source (cached / fetched / unavailable)
- Timestamp for cached entries
- "Refresh" option per source

### ClinVar Display
- ClinVar classification shown in the UI as context
- Not used in ENIGMA classification logic; clearly labelled as reference only

## Acceptance Criteria

- [ ] gnomAD frequency applied to all relevant criteria
- [ ] VEP consequence used for variant type determination
- [ ] SpliceAI score applied to PP3 and BP4
- [ ] ClinVar data shown (informational)
- [ ] All API responses cached in localStorage with correct key format
- [ ] Cache hits displayed with timestamp in criterion detail
- [ ] Retry refreshes cache and re-evaluates criterion
- [ ] Graceful degradation when API is unavailable (manual entry fallback)
- [ ] Build and deploy succeed