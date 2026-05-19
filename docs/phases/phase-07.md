# Phase 7 – Polish and Stabilisation

## Goals

Harden the application: complete internationalisation, accessibility, performance optimisation, and introduce automated tests now that the implementation is stable and validated.

## Deliverables

### i18n Completion
- All translation keys filled in for EN and ES
- PDF export verified in both languages
- Language selector persists preference across sessions

### Accessibility
- Keyboard navigation throughout
- Screen reader labels on all interactive elements
- Sufficient colour contrast on all status badges
- Lighthouse accessibility score ≥ 90

### Performance
- Lazy loading for large static JSON assets (Table 4, Table 9, BayesDel)
- Bundle size analysis and splitting where beneficial
- Lighthouse performance score ≥ 80

### Automated Tests
- Unit tests for HGVS parsing edge cases
- Unit tests for each active criterion strategy (using known variants with expected results)
- Unit tests for classification combination rules
- Integration tests for the full analysis flow (with mocked APIs)
- Test framework: Vitest + React Testing Library

### Additional Polish
- Consistent empty states and error states throughout
- Loading skeletons on all async operations
- Any usability issues identified during user testing resolved

## Acceptance Criteria

- [ ] All i18n keys translated in EN and ES
- [ ] No console errors or warnings in production build
- [ ] Lighthouse accessibility ≥ 90
- [ ] Lighthouse performance ≥ 80
- [ ] Test suite passes with meaningful coverage of criterion logic
- [ ] Build and deploy succeed