# Phase 6 – Classification and Reporting

## Goals

Complete the classification display and add the PDF export. At this point the application is feature-complete for the initial set of criteria.

## Deliverables

### Classification Display
- Final class prominently displayed with colour coding (1–5)
- Combination rule shown explicitly: "1 Very Strong + 1 Moderate → Likely Pathogenic"
- Points-based score (Tavtigian 2020) shown alongside rule-based result
- Conflicting evidence banner listing conflicting criteria

### PDF Export (`@react-pdf/renderer`)
- Full classification report as downloadable PDF
- Content: variant, gene, spec version, date, all criteria results, combination rule, final class
- Generated in the active UI language
- Specification reference cited

### JSON Export (Structured Result)
- Separate from the diagnostic export
- Machine-readable result intended for LIMS import or further processing
- Contains: variant, gene, spec version, final class, all applied criteria with weights

### Spec Document Download
- Original specification PDFs available from the About page

## Acceptance Criteria

- [ ] Full classification (not partial) displayed when all criteria evaluated
- [ ] Combination rule clearly shown
- [ ] Points score shown alongside
- [ ] Conflicting evidence flagged
- [ ] PDF generates correctly in EN and ES
- [ ] Structured JSON export is valid and complete
- [ ] Spec PDFs downloadable from About page
- [ ] Build and deploy succeed