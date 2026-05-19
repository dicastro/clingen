# Phase 2 – Variant Input and Gene Selection

## Goals

Build the entry point of the classification workflow: variant input, gene selection, HGVS parsing, and the infrastructure to resolve which specification version will be applied.

## Deliverables

### Variant Entry Form
- HGVS text input with real-time format validation feedback
- Gene selector dropdown (BRCA1, BRCA2)
- Specification version label displayed alongside gene selector
- "Analyse" button (disabled until input is valid and gene is selected)
- `?specVersion=x.y` URL parameter support to override the active version (developer use)

### HGVS Parsing (`src/lib/hgvs/`)
- Parse and validate coding DNA `c.` notation HGVS strings
- Identify variant type: substitution, deletion, insertion, duplication, delins
- Extract: transcript accession, coding position, reference allele, alternate allele
- Return structured `ParsedVariant` or a validation error with user-friendly message

### Spec Registry Population
- `registry.ts` populated with BRCA1 v1.2 and BRCA2 v1.2 entries
- Registry exposes: active version per gene, all available versions per gene
- URL parameter overrides active version if the requested version exists in the registry

### Analysis Trigger
- On "Analyse": parse variant → update `variantSlice` → emit `variant:submitted`
- Clears all previous results from store before starting
- Scrolls to results area

### Results Area Shell
- Placeholder section below the form
- Shows gene, spec version, and variant being analysed
- Ready to receive criteria cards in Phase 3

## Acceptance Criteria

- [ ] Valid HGVS strings accepted and parsed correctly for common variant types
- [ ] Invalid strings show a clear validation message
- [ ] Gene selector updates the displayed spec version label
- [ ] `?specVersion=x.y` overrides the version label and registry lookup
- [ ] Analysis trigger updates the store and emits the event
- [ ] Previous results are cleared on new analysis
- [ ] Build and deploy succeed