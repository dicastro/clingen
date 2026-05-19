# Phase 4 – Criteria Logic (Static Data)

## Goals

Implement real criterion logic for all criteria that can be evaluated using only bundled static data. No external API calls in this phase. By the end, partial but real classifications are produced for many variants.

## Criteria Implemented in This Phase

These criteria use only Table 4, Table 9, BayesDel JSON, or information derivable from the parsed variant itself:

| Criterion | Data source |
|-----------|------------|
| PVS1 / PM5_PTC | Table 4 (by exon and variant type) |
| PS3 / BS3 | Table 9 (functional assay lookup) |
| PP3 / BP4 (missense component) | BayesDel bundled scores |
| BP1_Strong | Variant type + domain location (from parsed variant) |
| BP7 | Variant type (silent) + BP4 result |

Criteria depending on external data (gnomAD, VEP, SpliceAI) continue to return `data_unavailable` and show the manual entry form introduced in this phase.

## Deliverables

### Criterion Implementations
- Each criterion listed above implemented as a full `CriterionStrategy`
- Decision logic matches the specification exactly, with inline comments referencing the relevant specification section
- All inputs and intermediate values logged via `SessionLogger`

### Manual Data Entry
- For criteria showing `data_unavailable`, a structured form allows manual input of the required value (e.g. gnomAD allele frequency, SpliceAI score)
- Manual entries are flagged as such in results, logs, and diagnostic export
- Manual entry does not persist across sessions (by design)

### Partial Classification
- `ClassificationEngine` implemented in `src/features/classification/`
- Computes a partial classification from whichever criteria have results
- Clearly marked as partial when not all criteria have been evaluated
- Shows which criteria contributed and which are still pending

## Acceptance Criteria

- [ ] PVS1 returns correct code for test variants (verified against Table 4)
- [ ] PS3/BS3 returns correct code for variants in Table 9
- [ ] PP3/BP4 returns correct code based on BayesDel thresholds
- [ ] BP1_Strong and BP7 evaluated correctly from variant type
- [ ] Manual entry works and is flagged in results and logs
- [ ] Partial classification displayed when some criteria are still unavailable
- [ ] Diagnostic export includes new criterion results
- [ ] Build and deploy succeed