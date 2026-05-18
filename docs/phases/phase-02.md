# Phase 2 – Variant Input and Gene Selection

## Goals

Build the entry point of the classification workflow: variant input, gene selection, HGVS parsing, and the infrastructure to resolve which specification will be applied.

## Deliverables

### Variant Entry Form
- HGVS text input with real-time format validation feedback
- Gene selector dropdown (initially: BRCA1, BRCA2)
- Specification version displayed alongside gene selector
- "Analyse" button (disabled until input is valid)
- URL parameter `?specVersion=x.y` support to override active version

### HGVS Parsing (`src/lib/hgvs/`)
- Parse and validate `c.` notation HGVS strings
- Identify variant type: substitution, deletion, insertion, duplication, delins, indel
- Extract: transcript, coding position, reference allele, alternate allele
- Return structured `ParsedVariant` object or validation error with user-friendly message

### Spec Registry
- `src/spec/registry.ts` populated with BRCA1 v1.2 and BRCA2 v1.2 entries
- Registry provides: active version per gene, list of available versions per gene
- `src/config.ts` with `ACTIVE_SPEC_VERSIONS` map

### Analysis Trigger
- On "Analyse" click: parse variant, update `variantSlice`, emit `variant:submitted`
- Clear previous results from store
- Navigate to results section (same page, scroll)

### Results Layout (shell)
- Placeholder cards for annotation section and criteria section
- Loading states wired to store

## Acceptance Criteria

- [ ] Valid HGVS strings are accepted and parsed correctly
- [ ] Invalid strings show a helpful validation message
- [ ] Gene selection updates the displayed spec version
- [ ] `?specVersion=x.y` overrides the displayed version
- [ ] Analysis trigger updates the store and emits the event
- [ ] Build and deploy succeed