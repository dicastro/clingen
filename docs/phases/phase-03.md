# Phase 3 – Criteria Engine Core

## Goals

Implement the criteria engine infrastructure and all BRCA1/2 criteria using only static data (no external API calls yet). This phase proves the Strategy pattern works end-to-end and produces a partial classification result.

## Deliverables

### Criteria Engine Infrastructure
- `CriteriaOrchestrator`: loads strategies from registry, runs them, streams results
- Criterion dependency resolution
- Individual criterion retry support
- `criterion:result` events updating `criteriaSlice`
- Classification recomputed after each new result

### All BRCA1/2 v1.2 Criteria Implemented
- Active criteria: implemented with full logic using static data (Table 4, Table 9, BayesDel JSON)
- Inactive criteria: implemented as documented stubs returning `not_applicable`
- Criteria requiring external data (gnomAD, VEP, SpliceAI): return `data_unavailable` with manual entry fallback

### Criteria UI
- One card per criterion (active + inactive)
- Status badge: Applied / Not applied / Not applicable / Awaiting data / Error
- Weight badge when applied
- Expandable detail panel
- Retry button

### Classification Engine
- ACMG/AMP combination rules (Table 3)
- Points-based fallback (Tavtigian 2020)
- Conflicting evidence detection
- Result displayed with all contributing criteria listed

### Manual Data Entry
- For any criterion showing `data_unavailable`, a form allows manual entry of the required value
- Manual entry is clearly marked as such in results and logs

## Acceptance Criteria

- [ ] All criteria appear in UI for BRCA1 and BRCA2
- [ ] Inactive criteria show with correct inactive reason
- [ ] Active criteria using static data produce correct results for test variants
- [ ] Classification result computed from static-data criteria
- [ ] Manual entry works for all external-data criteria
- [ ] Build and deploy succeed