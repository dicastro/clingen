# Phase 5 – Classification and Reporting

## Goals

Complete the reporting layer: polished classification display, PDF export, and JSON export.

## Deliverables

### Classification Display
- Final class prominently displayed with colour coding
- Combination rule shown explicitly ("1 Very Strong + 1 Moderate = Likely Pathogenic")
- Points-based score shown alongside
- Conflicting evidence banner with list of conflicting criteria

### PDF Export (`@react-pdf/renderer`)
- Full classification report as PDF
- Includes: variant, gene, spec version, analysis date, all criteria results, combination rule, final class
- Generated in the active UI language
- Spec reference cited

### JSON Export
- Machine-readable structured JSON of all results
- Suitable for import into laboratory LIMS or further processing

### Spec Document Download
- Original specification PDFs available for download from the About page

## Acceptance Criteria

- [ ] PDF generates correctly in EN and ES
- [ ] JSON export is well-structured and valid
- [ ] Classification display is clear and accurate
- [ ] Build and deploy succeed